# 主备切换网络抖动致脑裂，数据页损坏引发查询大面积超时

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `D1-RC-01_EP-QRY_L4` |
| 生成模式 | direct |
| 根因 | D1-RC-01 — 主备切换旧主未完全停止（脑裂） |
| 表象入口 | OB-004 — 查询响应时间异常升高 |
| 入口组 | EP-QRY |
| 复杂度等级 | L3 (score=11) |
| 链路深度 | 5 |
| 涉及 OB 数 | 7 |
| 误导假设数 | 2 |
| 根因汇聚数 | 2 |

## 环境信息

- 集群类型: 分布式
- 节点数: 6
- 数据库版本: GaussDB 6.0
- 关键配置:
  - `lock_timeout` = `3min`
  - `max_connections` = `2000`
  - `wal_sender_timeout` = `60s`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| D1-RC-01 | RC | 主备切换旧主未完全停止（脑裂） | root_cause |
| A3-RC-01 | RC | 网络抖动致选主超时 | root_cause |
| OB-035 | OB | WAL sender进程断开 | intermediate |
| OB-034 | OB | 主备复制延迟持续升高 | intermediate |
| OB-048 | OB | 数据页checksum校验失败 | intermediate |
| OB-005 | OB | 语句长时间running无进展 | intermediate |
| OB-012 | OB | 锁等待时间超过lock_timeout | intermediate |
| OB-018 | OB | pg_stat_activity显示大量active查询 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | surface |

### 因果边

- **A3-RC-01** → **OB-035**: 网络抖动导致主备间WAL sender连接不稳定，频繁断开重连，影响WAL日志传输。
- **OB-035** → **OB-034**: WAL sender进程频繁断开，导致备库无法持续接收WAL日志，sent_lsn与replay_lsn差距持续拉大，复制延迟升高。
- **D1-RC-01** → **OB-048**: 主备切换过程中，旧主节点未完全停止，仍在处理写入请求，导致新旧主节点同时写入同一数据页，破坏了数据页的一致性，引发checksum校验失败。
- **OB-048** → **OB-005**: 当查询访问到checksum校验失败的数据页时，数据库进程会尝试从磁盘重新读取或等待修复，导致查询长时间处于running状态且无进展。
- **OB-005** → **OB-012**: 长时间运行的查询可能持有锁（如行锁、页锁），后续需要访问相同数据页的其他事务会被阻塞，等待时间超过lock_timeout配置。
- **OB-012** → **OB-018**: 大量事务因锁等待超时或等待损坏数据页的修复，导致pg_stat_activity视图中出现大量状态为'active'但实际被阻塞的会话。
- **OB-034** → **OB-018**: 复制延迟持续升高，可能导致部分依赖备库读的业务查询（如果路由到延迟备库）等待时间变长，同样表现为大量活跃查询。
- **OB-018** → **OB-004**: 大量活跃查询（无论是被锁阻塞还是等待复制延迟）消耗系统资源并形成排队，导致整体查询响应时间异常升高，应用端出现超时。

## 误导假设

### 假设 1: D1-RC-02 — 读写分离路由错误读到高延迟备库

- 支持该假设的 OB: OB-004, OB-034
- 排除证据: DBA通过gsql连接到不同CN节点，并执行`SELECT inet_server_addr(), pg_is_in_recovery();`确认当前连接均为Primary节点，且应用连接串未配置读写分离中间件。同时，检查`dbe_perf.global_replication_stat`发现备库延迟虽高，但应用并未直接连接备库IP，排除了路由错误的可能。

### 假设 2: D1-RC-03 — 逻辑复制冲突未正确处理

- 支持该假设的 OB: OB-005, OB-034
- 排除证据: DBA检查`pg_replication_slots`视图，确认该集群未配置任何逻辑复制槽（logical replication slots）。同时，检查`pg_log`目录下的日志，未发现与‘logical replication’、‘conflict’相关的错误信息，因此排除逻辑复制冲突导致的问题。

## 诊断过程

### 告警触发 [T+0m]

DBA收到监控告警，显示核心业务数据库的查询平均响应时间（P99）从正常的50ms飙升至15秒以上，应用日志中出现大量SQL超时错误。通过gsql连接CN，执行简单查询也感觉卡顿。

**观察到的现象**: OB-004

### 排查过程 [T+5m]

DBA首先检查数据库负载和会话状态。通过gsql连接CN，查询`dbe_perf.session_stat`和`dbe_perf.wait_events`，发现大量会话处于‘active’状态，等待事件多为‘Lock’和‘DataFileRead’。同时，检查集群状态。

**观察到的现象**: OB-018, OB-034, OB-005

**执行的命令**:

```sql
gsql -d postgres -c "SELECT count(*), state FROM dbe_perf.session_stat GROUP BY state;"
```

```sql
gsql -d postgres -c "SELECT node_name, node_type, status FROM pgxc_node;"
```

```sql
cm_ctl query -Cvid
```

**关键发现**: 发现3个DN中，有一个DN（dn_6002）状态为‘Unknown’，其余DN为‘Normal’。`dbe_perf.session_stat`显示有超过300个会话状态为‘active’。初步怀疑是少数派DN故障或网络问题导致。同时，注意到有复制延迟告警（OB-034）。

**考虑的假设**: D1-RC-02, A2-RC-03
**排除的假设**: D1-RC-02 (通过检查连接路由和复制状态排除), A2-RC-03 (通过cm_ctl query和网络检查，发现是旧主DN未完全停止，而非单纯网络中断)

### 排查过程 [T+20m]

聚焦于状态异常的dn_6002。登录该节点主机，检查GaussDB进程和数据目录。发现该节点gaussdb进程仍在运行，但尝试用gsql连接其本地端口失败。检查其pg_log，发现大量‘checksum verification failed’错误和‘WAL sender to standby’连接失败的信息。同时，从当前主DN（dn_6001）的日志中，发现其在约30分钟前因网络抖动触发了一次自动切换，但旧主dn_6002的进程未被成功终止。

**观察到的现象**: OB-048, OB-035, OB-046, OB-012

**执行的命令**:

```sql
ssh dn_host_6002 "ps aux | grep gaussdb"
```

```sql
ssh dn_host_6002 "tail -100 /gaussdb/data/dn_6002/pg_log/postgresql-*.log"
```

```sql
ssh dn_host_6001 "tail -200 /gaussdb/data/dn_6001/pg_log/postgresql-*.log | grep -A5 -B5 'failover'"
```

```sql
gsql -d postgres -c "SELECT pgxc_pool_reload();"
```

**关键发现**: 确认dn_6002进程仍在运行（OB-046），其日志显示数据页checksum失败（OB-048）和WAL发送进程错误（OB-035）。dn_6001日志确认发生了切换。此时，部分查询因访问到损坏数据页而挂起（OB-005），并阻塞了其他事务（OB-012）。

**考虑的假设**: D1-RC-03, D1-RC-01, A3-RC-01
**排除的假设**: D1-RC-03 (通过检查确认无逻辑复制槽排除)

### 根因确认 [T+35m]

综合所有证据，确认根因。网络抖动（A3-RC-01）导致CM误判主DN失联，触发自动切换。但在切换过程中，旧主DN（dn_6002）的gaussdb进程因某种原因（如进程僵死、停止信号未处理）未被完全停止。旧主在不知情的情况下，继续接受并处理了少量来自残留连接的写入请求。而此时新主（dn_6001）也已开始处理写入，导致同一数据页在两端被修改，产生数据不一致和checksum失败（D1-RC-01）。这两个根因共同作用，最终导致查询大面积超时。

**确认根因**: D1-RC-01, A3-RC-01
**证据**: 1. dn_6001日志记录了一次因网络超时触发的failover。2. dn_6002主机上gaussdb进程仍然存在，且其数据目录未清理，日志中有持续的数据页checksum错误。3. 对比dn_6001和dn_6002上同一数据文件的特定页（通过pageinspect扩展读取），内容不一致。4. 网络设备日志显示在故障时间点，DN节点间网络存在短暂但剧烈的丢包。

### 修复措施

立即终止脑裂的旧主DN进程，从当前健康的主DN重建故障DN，恢复集群完整性和数据一致性。

**修复操作**:

- 1. 在dn_6002主机上，使用`kill -9`强制终止残留的gaussdb进程。
- 2. 使用`cm_ctl`工具将dn_6002节点从集群中删除配置。
- 3. 清理dn_6002旧数据目录。
- 4. 使用`gs_ctl build -b full -D /gaussdb/data/dn_6002 -h <primary_dn_host> -p <port>`从当前主DN（dn_6001）执行全量重建。
- 5. 重建完成后，通过`cm_ctl`将dn_6002重新加入集群。
- 6. 联系网络团队排查并加固DN间网络链路，调整CM的故障检测超时参数，避免因短暂抖动触发切换。
