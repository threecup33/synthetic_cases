# 主备切换后旧主未停服致脑裂，引发集群锁竞争与查询延迟

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `D1-RC-01_EP-QRY_L3` |
| 生成模式 | direct |
| 根因 | D1-RC-01 — 主备切换旧主未完全停止（脑裂） |
| 表象入口 | OB-004 — 查询响应时间异常升高 |
| 入口组 | EP-QRY |
| 复杂度等级 | L2 (score=7) |
| 链路深度 | 4 |
| 涉及 OB 数 | 5 |
| 误导假设数 | 1 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 主备
- 节点数: 3
- 数据库版本: openGauss 5.0.0
- 关键配置:
  - `synchronous_commit` = `on`
  - `max_connections` = `1000`
  - `wal_sender_timeout` = `60s`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| D1-RC-01 | RC | 主备切换旧主未完全停止（脑裂） | root_cause |
| OB-035 | OB | WAL sender进程断开 | intermediate |
| OB-034 | OB | 主备复制延迟持续升高 | intermediate |
| OB-010 | OB | 锁等待出现 | intermediate |
| OB-005 | OB | 语句长时间running无进展 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | surface |

### 因果边

- **D1-RC-01** → **OB-035**: 主备切换过程中，旧主节点因网络抖动或进程hang未完全停止，其WAL sender进程与备库的连接中断，导致备库无法继续接收WAL日志。
- **OB-035** → **OB-034**: WAL sender进程断开后，备库的replay_lsn停滞不前，而新主库的sent_lsn持续增长，导致主备复制延迟（replication lag）持续升高。
- **OB-034** → **OB-010**: 高延迟的备库上，如果存在逻辑复制槽或应用了读写分离，部分只读查询可能被路由到旧主（它认为自己仍是主库）。当新旧主库同时对同一数据行进行更新时，会在行锁上产生竞争，导致锁等待。
- **OB-010** → **OB-005**: 被阻塞的更新事务持有锁不释放，导致后续依赖这些数据行的查询语句（如SELECT ... FOR UPDATE）长时间等待锁资源，在pg_stat_activity中显示为长时间running状态。
- **OB-005** → **OB-004**: 大量查询因锁等待而长时间running，消耗连接池资源并阻塞后续请求，导致应用端感知到的整体查询响应时间（P99 Latency）异常升高，触发应用超时告警。

## 误导假设

### 假设 1: D1-RC-02 — 读写分离路由错误读到高延迟备库

- 支持该假设的 OB: OB-034
- 排除证据: DBA检查了应用连接池配置和中间件日志，确认读写分离策略正确，只读查询均指向新主库和延迟较低的备库。同时，通过在新主库执行 `SELECT pg_current_xlog_location()` 与在备库执行 `SELECT pg_last_xlog_replay_location()` 对比，发现延迟极高的备库IP地址并非应用配置中的任何一个，而是一个未知的旧主库IP。这排除了路由错误的假设，指向了存在一个未被正确下线的旧主节点。

## 诊断过程

### 告警触发 [T+0m]

DBA收到应用监控告警，显示核心交易服务的数据库查询P99响应时间从平时的50ms飙升至5秒以上，大量请求超时。登录数据库监控平台，发现数据库活跃连接数饱和，大量SQL状态为‘active’但执行时间异常长。

**观察到的现象**: OB-004

### 排查过程 [T+10m]

DBA首先登录新主库，使用gsql检查当前活跃会话和锁信息。发现大量会话在等待同一个relation上的RowExclusiveLock。同时检查主备复制状态，发现其中一个备库的延迟异常高且持续增长。初步怀疑是读写分离路由到了高延迟备库。

**观察到的现象**: OB-005, OB-010, OB-034

**执行的命令**:

```sql
gsql -d postgres -c "SELECT pid, query_start, state, query FROM pg_stat_activity WHERE state = 'active' ORDER BY query_start LIMIT 10;"
```

```sql
gsql -d postgres -c "SELECT relation::regclass, mode, granted, pid, wait_event FROM pg_locks l JOIN pg_stat_activity a ON l.pid = a.pid WHERE granted = false;"
```

```sql
gsql -d postgres -c "SELECT client_addr, application_name, sent_location, write_location, flush_location, replay_location FROM pg_stat_replication;"
```

**关键发现**: 1. 发现数十个会话在等待对某核心业务表的行锁。2. pg_stat_replication显示，备库`standby2`的replay_location远落后于sent_location，延迟达数GB。而`standby1`状态正常。

**考虑的假设**: D1-RC-02
**排除的假设**: 初步考虑D1-RC-02（读写分离路由错误），但需要核查应用配置和网络拓扑。

### 根因确认 [T+25m]

为了排除路由问题，DBA核查了应用配置，确认只读流量只指向新主库和`standby1`。随后，DBA尝试直接连接高延迟的`standby2`的IP进行探查，发现该节点竟能以读写模式连接，且自称是‘Primary’！执行`SELECT pg_is_in_recovery()`返回`f`。这说明在之前的主备切换（因原主库硬件维护触发）后，原主库（现`standby2`的IP）并未被cm_ctl成功停止，网络恢复后它重新加入集群，形成了‘脑裂’双主局面。其WAL sender早已断开，导致复制延迟无限增长，且它仍在接受写请求，与新主库产生数据冲突和锁竞争。

**确认根因**: D1-RC-01
**证据**: 1. 通过`cm_ctl query`和`gs_ctl query`对比，发现CM认为当前主库是NodeA，但NodeB（旧主）的gs_ctl状态也显示为‘Primary’。2. 在NodeB上执行`SELECT * FROM pg_stat_get_wal_senders();`返回空，证实其WAL sender进程未运行（OB-035）。3. 比对NodeA和NodeB上同一张表的最新数据，发现部分记录不一致，证实存在双写。

### 修复措施

立即停止旧主库（NodeB）服务，并以备库模式重新启动，从新主库进行全量同步。修复后，锁等待消失，查询响应时间恢复正常。

**修复操作**:

- 在旧主库（NodeB）执行：`gs_ctl stop -D /gaussdb/data -m fast`
- 清理旧主库数据目录：`rm -rf /gaussdb/data/*` (在确认有备份后)
- 使用gs_basebackup从新主库（NodeA）重建备库：`gs_basebackup -D /gaussdb/data -h <NodeA_IP> -p 5432 -U replica -W`
- 修改NodeB的postgresql.conf，设置`recovery.conf`（或openGauss中的对应配置）为备库模式。
- 启动NodeB：`gs_ctl start -D /gaussdb/data`
- 验证复制状态：在新主库执行`SELECT * FROM pg_stat_replication;`确认NodeB同步正常。
