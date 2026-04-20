# 主备切换后旧主未停引发脑裂，导致查询响应飙升

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `D1-RC-01_EP-QRY_L2` |
| 生成模式 | direct |
| 根因 | D1-RC-01 — 主备切换旧主未完全停止（脑裂） |
| 表象入口 | OB-004 — 查询响应时间异常升高 |
| 入口组 | EP-QRY |
| 复杂度等级 | L2 (score=4) |
| 链路深度 | 3 |
| 涉及 OB 数 | 3 |
| 误导假设数 | 0 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 主备
- 节点数: 2
- 数据库版本: openGauss 5.0.0
- 关键配置:
  - `synchronous_commit` = `on`
  - `wal_sender_timeout` = `60s`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| D1-RC-01 | RC | 主备切换旧主未完全停止（脑裂） | root_cause |
| OB-034 | OB | 主备复制延迟持续升高 | intermediate |
| OB-010 | OB | 锁等待出现 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | surface |

### 因果边

- **D1-RC-01** → **OB-034**: 主备切换后，旧主节点因网络或进程问题未完全停止，仍以主节点身份接受写入，导致新旧两个主节点同时生成WAL日志，但彼此无法同步，从新主视角看，备库（旧主）的replay_lsn持续落后于sent_lsn，表现为复制延迟无限增长。
- **OB-034** → **OB-010**: 由于复制延迟极高，新主节点上涉及复制状态（如pg_replication_slots）或需要等待备库确认的某些内部操作（如某些DDL的同步）可能长时间持有锁或等待锁，阻塞了其他并发事务对相关系统目录或用户表的访问，导致锁等待链产生。
- **OB-010** → **OB-004**: 业务查询在访问被锁住的表或行时，需要等待锁释放，这种等待直接增加了查询的响应时间。当锁等待链较长或锁持有时间很长时，大量查询的响应时间会异常升高，甚至触发应用超时。

## 诊断过程

### 告警触发 [T+0m]

应用监控告警显示，核心交易业务的多个SQL查询平均响应时间从正常的毫秒级飙升至数十秒，大量请求超时，用户投诉无法完成交易。通过gsql连接数据库，执行简单查询也感觉明显卡顿。

**观察到的现象**: OB-004

### 排查过程 [T+5m]

首先排查数据库负载和锁情况。使用gsql连接数据库，查询dbe_perf.session_stat视图和锁等待信息。

**观察到的现象**: OB-010, OB-005

**执行的命令**:

```sql
gsql -d postgres -c "SELECT datid, pid, usename, application_name, state, query FROM dbe_perf.session_stat WHERE state='active';"
```

```sql
gsql -d postgres -c "SELECT locktype, relation::regclass, mode, granted, pid, query FROM pg_locks l JOIN dbe_perf.session_stat s ON l.pid = s.pid WHERE NOT granted;"
```

```sql
gsql -d postgres -c "SELECT relation::regclass, mode, count(*) FROM pg_locks WHERE granted GROUP BY relation, mode ORDER BY count DESC LIMIT 5;"
```

**关键发现**: 发现存在多个会话在等待`AccessExclusiveLock`，被阻塞的会话正在执行普通的SELECT和UPDATE操作。锁等待的对象包括用户表和部分系统目录。同时，`pg_stat_activity`中显示有`WAL sender`进程状态异常。

**考虑的假设**: B3-RC-01, B3-RC-02
**排除的假设**: B3-RC-01 (长事务未及时提交持锁)：未发现持有锁的长时间未提交的用户事务。, B3-RC-02 (DDL操作与DML争锁)：排查时间点附近无DDL操作执行计划。

### 根因确认 [T+20m]

怀疑集群状态异常。检查主备复制状态和集群管理器状态。

**确认根因**: D1-RC-01
**证据**: 1. 在主节点执行 `gsql -d postgres -c "SELECT pid, application_name, client_addr, state, sync_state, sent_lsn, write_lsn, flush_lsn, replay_lsn FROM pg_stat_replication;"` 发现，备库连接存在，但`replay_lsn`远远落后于`sent_lsn`，且差值在不断增大，即OB-034。
2. 登录备库所在服务器，尝试用`gs_ctl status -D /gaussdb/data`检查，发现该节点也认为自己是`Primary`状态。
3. 在主节点查看集群管理器状态：`cm_ctl query -Cvid` 显示集群状态为`Normal`，但详细视图显示两个节点都报告为Primary。
4. 核查运维记录发现，约在故障发生前30分钟，曾因原主节点硬件预警执行过手动切换（`cm_ctl switchover -n <nodeid>`），但切换后未严格确认原主节点进程是否完全终止。网络短暂分区导致原主节点未能收到停库指令，继续提供服务，形成脑裂。两个“主节点”都在独立写入，导致数据分叉，复制流完全错位，新主上的某些内部进程因复制异常而持锁，进而阻塞业务。

### 修复措施

立即停止旧主节点（原备库）的数据库服务，以新主节点为基准恢复数据一致性，然后重建备库。

**修复操作**:

- 1. 在已被确认为旧主的节点上，强制停止GaussDB进程：`gs_ctl stop -D /gaussdb/data -m immediate`。
- 2. 在新主节点（当前服务的主库）上，清理无效的复制槽：`gsql -d postgres -c "SELECT pg_drop_replication_slot(slot_name) FROM pg_replication_slots WHERE active = false;"` (谨慎操作，需确认)。
- 3. 由于脑裂期间旧主有写入，评估数据丢失风险后，决定使用新主的数据全量重建备库。
- 4. 在旧主服务器上，清空数据目录，使用`gs_basebackup -h <new_primary_ip> -p <port> -D /gaussdb/data -X stream -P`从新主拉取全量备份。
- 5. 配置`recovery.conf`（或openGauss的`standby.signal`及`postgresql.conf`中的复制参数），启动备库。
- 6. 使用`cm_ctl set --param --agent -D /gaussdb/data -n <nodeid>`重新将节点加入集群管理（具体命令依版本而定）。
- 7. 验证主备复制状态恢复正常，业务查询响应时间恢复。
