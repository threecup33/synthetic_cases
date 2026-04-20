# 备库磁盘性能退化引发复制延迟连锁反应致查询超时

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `E1-RC-02_EP-QRY_L4` |
| 生成模式 | direct |
| 根因 | E1-RC-02 — 备库I/O能力不足（apply lag） |
| 表象入口 | OB-004 — 查询响应时间异常升高 |
| 入口组 | EP-QRY |
| 复杂度等级 | L3 (score=11) |
| 链路深度 | 5 |
| 涉及 OB 数 | 7 |
| 误导假设数 | 2 |
| 根因汇聚数 | 2 |

## 环境信息

- 集群类型: 主备
- 节点数: 2
- 数据库版本: openGauss 5.0.0
- 关键配置:
  - `wal_keep_segments` = `1024`
  - `max_connections` = `1000`
  - `shared_buffers` = `16GB`
  - `lock_timeout` = `30s`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| E1-RC-02 | RC | 备库I/O能力不足（apply lag） | root_cause |
| C4-RC-05 | RC | 存储硬件性能退化 | root_cause |
| OB-034 | OB | 主备复制延迟持续升高 | intermediate |
| OB-038 | OB | 逻辑复制槽积压 | intermediate |
| OB-025 | OB | WAL目录大小异常增长 | intermediate |
| OB-023 | OB | 共享内存使用率接近上限 | intermediate |
| OB-010 | OB | 锁等待出现 | intermediate |
| OB-012 | OB | 锁等待时间超过lock_timeout | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | surface |

### 因果边

- **C4-RC-05** → **E1-RC-02**: 备库存储硬件（磁盘）性能退化，导致其I/O吞吐和响应时间变差，无法及时回放主库发送的WAL日志，从而造成备库I/O能力不足，apply lag持续增加。
- **E1-RC-02** → **OB-034**: 备库I/O能力不足，无法及时消费和回放主库发送的WAL日志流，导致备库的replay_lsn持续落后于主库的sent_lsn，复制延迟持续升高。
- **OB-034** → **OB-038**: 主备复制延迟升高，意味着备库消费WAL的速度慢于主库生产WAL的速度。对于启用了逻辑复制的场景，逻辑解码进程产生的逻辑日志无法被下游及时消费，导致逻辑复制槽中的WAL段文件积压，无法被主库回收。
- **OB-038** → **OB-025**: 逻辑复制槽积压，导致其关联的WAL段文件无法被pg_wal目录清理，WAL段文件持续累积，使得pg_wal目录大小异常增长。
- **OB-025** → **OB-023**: WAL目录异常增长，占用了大量文件系统空间和内核缓存。同时，为了管理积压的WAL段文件，数据库需要更多的共享内存来维护WAL相关的元数据和缓冲区，导致共享内存使用率接近配置上限。
- **OB-023** → **OB-010**: 共享内存资源紧张，加剧了进程间对共享内存锁（如LWLock）的争抢。当多个后台进程（如WAL writer、checkpointer）或用户进程需要频繁访问共享内存时，更容易发生锁等待。
- **OB-010** → **OB-012**: 锁等待的进程数量增多或单个锁被长时间持有，导致其他等待该锁的进程等待时间变长，最终超过了数据库配置的lock_timeout参数值，触发语句超时错误。
- **OB-012** → **OB-004**: 大量查询因等待锁超时而失败或长时间等待，从应用视角看，表现为查询响应时间异常升高，甚至出现超时错误，引发用户投诉。

## 误导假设

### 假设 1: E1-RC-01 — 网络带宽不足致同步延迟

- 支持该假设的 OB: OB-034
- 排除证据: 使用 `gsql -d postgres -c "SELECT sender_sent_location, receiver_replay_location, sync_percent FROM pg_stat_get_wal_senders();"` 查看WAL发送状态，发现sent_lsn与replay_lsn的差距在持续拉大，但使用 `sar -n DEV 1 5` 和 `ifstat` 监控主备间网络流量，发现网络带宽利用率仅为30%，且无丢包。同时，`ping` 测试主备间网络延迟稳定在1ms以内，排除了网络带宽或延迟问题。

### 假设 2: E1-RC-03 — 大事务致WAL日志量突增

- 支持该假设的 OB: OB-025, OB-034
- 排除证据: 使用 `gsql -d postgres -c "SELECT pid, xact_start, state, query FROM dbe_perf.session_history WHERE state = 'active' AND xact_start IS NOT NULL ORDER BY xact_start;"` 检查长时间运行的事务，未发现运行时间超过1小时的大事务。同时，查询 `SELECT pg_current_wal_lsn(), pg_wal_lsn_diff(pg_current_wal_lsn(), '0/0')/1024/1024 as wal_size_mb;` 并结合 `pg_wal` 目录文件列表，发现WAL生成速率平稳，并未出现短时间内WAL日志量激增的情况，排除了大事务导致WAL洪峰的可能性。

## 诊断过程

### 告警触发 [T+0m]

DBA收到应用团队告警，多个业务查询出现超时，响应时间从平时的毫秒级飙升到数十秒甚至超时失败。监控大盘显示数据库主节点负载正常，但应用连接池报错增多。

**观察到的现象**: OB-004

### 排查过程 [T+10m]

DBA首先登录主库，检查当前活动会话和锁信息。发现大量会话处于‘active’状态，但实际执行时间很短，更多时间在等待。进一步检查锁等待情况。

**观察到的现象**: OB-010, OB-012

**执行的命令**:

```sql
gsql -d postgres -c "SELECT pid, wait_event_type, wait_event, state, query FROM dbe_perf.session_history WHERE state NOT LIKE 'idle' ORDER BY query_start;"
```

```sql
gsql -d postgres -c "SELECT locktype, database, relation::regclass, pid, mode, granted FROM pg_locks WHERE NOT granted ORDER BY pid;"
```

```sql
gsql -d postgres -c "SHOW lock_timeout;"
```

**关键发现**: 发现大量会话的wait_event_type为‘Lock’，等待的是‘transactionid’或‘relation’锁。部分会话已持续等待超过30秒，触发了lock_timeout。初步判断是锁竞争导致查询堆积。

**考虑的假设**: B3-RC-01, B3-RC-03
**排除的假设**: B3-RC-01: 检查pg_stat_activity和pg_locks，未发现持有锁超过数分钟的长事务。, B3-RC-03: 分析被阻塞的查询和持有锁的查询，未发现明显的循环等待（死锁）模式，且未在日志中发现死锁记录。

### 排查过程 [T+25m]

锁等待可能由资源紧张引发。DBA检查主库资源使用情况，发现共享内存使用率异常高。同时注意到WAL目录大小远超预期。怀疑WAL相关活动影响了系统稳定性。

**观察到的现象**: OB-023, OB-025, OB-038

**执行的命令**:

```sql
gsql -d postgres -c "SELECT * FROM dbe_perf.shared_memory_detail;"
```

```sql
du -sh /gaussdb/data/db1/pg_wal/
```

```sql
ls -lh /gaussdb/data/db1/pg_wal/ | tail -20
```

```sql
gsql -d postgres -c "SELECT slot_name, active, restart_lsn, confirmed_flush_lsn FROM pg_replication_slots;"
```

**关键发现**: 共享内存使用率已达95%。pg_wal目录占用超过200GB，远超wal_keep_segments配置应保留的大小。发现一个逻辑复制槽的restart_lsn远落后于当前WAL LSN，导致大量WAL文件无法被清理。

**考虑的假设**: E1-RC-04, E1-RC-05
**排除的假设**: E1-RC-04: 检查归档日志命令和归档状态（`gsql -d postgres -c \"SELECT * FROM pg_stat_archiver;\"`），归档成功，无失败记录。, E1-RC-05: 检查逻辑复制槽状态和下游消费者，确认下游应用正常，无报错日志，排除了逻辑复制冲突阻塞回放。

### 排查过程 [T+40m]

逻辑复制槽积压通常由于下游消费慢或主备延迟导致。DBA检查主备复制状态，发现备库复制延迟非常高且持续增长。开始排查延迟原因。

**观察到的现象**: OB-034

**执行的命令**:

```sql
gsql -h primary_ip -d postgres -c "SELECT sender_sent_location, receiver_replay_location, sync_state FROM pg_stat_get_wal_senders();"
```

```sql
gsql -h standby_ip -d postgres -c "SELECT pg_last_wal_receive_lsn(), pg_last_wal_replay_lsn(), pg_last_xact_replay_timestamp();"
```

```sql
ssh standby_ip "iostat -x 1 5"
```

**关键发现**: 主库sent_lsn与备库replay_lsn差距达数百GB，且每秒拉大的速度很快。登录备库执行iostat，发现备库数据盘（`/dev/sdb`）的`%util`持续接近100%，`await`（平均I/O等待时间）高达数百毫秒，远高于正常值（<20ms）。

**考虑的假设**: E1-RC-01, E1-RC-03
**排除的假设**: E1-RC-01: 网络监控显示带宽充足，延迟低。, E1-RC-03: 主库未发现产生大量WAL的大事务。

### 根因确认 [T+55m]

综合以上证据，锁等待和WAL积压的源头指向了备库的复制延迟，而延迟的根本原因是备库磁盘I/O性能急剧下降。DBA进一步对备库磁盘进行深度检查。

**确认根因**: E1-RC-02, C4-RC-05
**证据**: 1. 备库磁盘I/O性能指标异常：`iostat`显示`await`>500ms，`%util`=100%，`svctm`（平均服务时间）异常高。2. 使用`fio`进行磁盘基准测试，发现随机写IOPS和顺序写带宽均低于该磁盘型号标称值的20%。3. 检查磁盘SMART信息（`smartctl -a /dev/sdb`），发现多项错误计数增加，`Reallocated_Sector_Ct`（重映射扇区计数）非零且持续增长，表明磁盘存在物理坏道，硬件性能已严重退化。此硬件问题直接导致备库I/O能力不足，无法及时回放WAL，引发连锁反应。

### 修复措施

修复措施

**修复操作**:

- 1. 紧急预案：在运维窗口期，使用`gs_basebackup`从当前主库为备库重建数据目录到新的、健康的磁盘上。
- 2. 硬件更换：协调硬件团队更换备库故障磁盘。
- 3. 临时缓解：在重建期间，临时调整主库参数`wal_keep_segments`为一个更大的值，并监控主库磁盘空间，防止WAL目录撑满。同时，与应用团队沟通，对非关键查询临时调高`lock_timeout`或增加重试机制。
- 4. 预防措施：将磁盘SMART监控纳入日常巡检，并设置磁盘性能基线告警（如`await`、`%util`）。
