# 主备同步流量激增导致业务查询响应延迟

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `C5-RC-02_EP-QRY_L3` |
| 生成模式 | direct |
| 根因 | C5-RC-02 — 主备同步数据量突增 |
| 表象入口 | OB-004 — 查询响应时间异常升高 |
| 入口组 | EP-QRY |
| 复杂度等级 | L2 (score=7) |
| 链路深度 | 4 |
| 涉及 OB 数 | 5 |
| 误导假设数 | 1 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 主备
- 节点数: 2
- 数据库版本: openGauss 5.0.0
- 关键配置:
  - `synchronous_commit` = `on`
  - `synchronous_standby_names` = `*`
  - `wal_sender_timeout` = `60s`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| C5-RC-02 | RC | 主备同步数据量突增 | root_cause |
| OB-032 | OB | 网络带宽使用率接近上限 | intermediate |
| OB-033 | OB | 网络设备丢包率上升 | intermediate |
| OB-034 | OB | 主备复制延迟持续升高 | intermediate |
| OB-018 | OB | pg_stat_activity显示大量active查询 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | surface |

### 因果边

- **C5-RC-02** → **OB-032**: 主库执行大批量数据更新操作（如UPDATE/DELETE），产生大量WAL日志，主备同步进程（WAL sender）需要将大量WAL数据通过网络发送给备库，导致主备间网络带宽占用率急剧上升。
- **OB-032** → **OB-033**: 网络带宽持续接近饱和，导致网络设备（交换机/网卡）缓冲区溢出，进而引发数据包丢失，表现为丢包率上升。
- **OB-033** → **OB-034**: 网络丢包导致WAL数据传输失败或延迟，备库WAL接收器（WAL receiver）需要等待重传，使得备库回放位置（replay_lsn）持续落后于主库发送位置（sent_lsn），复制延迟不断增大。
- **OB-034** → **OB-018**: 主库上开启了`synchronous_commit = on`或设置了`synchronous_standby_names`，部分关键业务查询需要等待备库同步确认。由于复制延迟，这些查询在`pg_stat_activity`中长时间保持‘active’状态，等待`SyncRep`。
- **OB-018** → **OB-004**: 大量活跃查询因等待备库同步确认而被阻塞，无法快速返回结果，导致应用端感知到的整体查询响应时间异常升高，甚至触发应用超时。

## 误导假设

### 假设 1: C5-RC-01 — 大量数据复制/迁移占用带宽

- 支持该假设的 OB: OB-032
- 排除证据: 通过检查`pg_stat_activity`和系统进程，未发现`gs_dump`、`gs_basebackup`或`COPY TO`等数据复制/迁移任务在运行。同时，查询`dbe_perf.session_stat_activity`，其`application_name`字段未显示备份或迁移工具标识。网络监控也显示高带宽流量主要发生在主备数据库节点之间，而非数据库节点与外部备份服务器之间，因此排除了数据复制/迁移任务导致带宽占用的假设。

## 诊断过程

### 告警触发 [T+0m]

DBA收到应用监控告警，显示核心交易系统的多个查询接口响应时间（P99）从平时的50ms飙升至5秒以上，部分请求超时。用户开始投诉。

**观察到的现象**: OB-004

### 排查过程 [T+5m]

DBA首先登录主库，检查当前活动会话和资源使用情况。

**观察到的现象**: OB-018

**执行的命令**:

```sql
gsql -d postgres -c "SELECT pid, state, query, wait_event_type, wait_event FROM dbe_perf.session_stat_activity WHERE state = 'active' AND pid <> pg_backend_pid() ORDER BY query_start;"
```

```sql
gsql -d postgres -c "SELECT * FROM dbe_perf.global_network_io_status;"
```

```sql
top -n 1 -b | head -20
```

**关键发现**: 发现大量业务查询会话状态为‘active’，等待事件类型为‘SyncRep’。系统CPU和内存使用率正常。初步怀疑是复制延迟导致同步提交被卡住。

**考虑的假设**: C5-RC-01, C5-RC-02, E1-RC-01
**排除的假设**: C5-RC-01 — 检查后未发现备份或数据迁移任务运行。

### 排查过程 [T+15m]

DBA进一步检查主备复制状态和网络状况。

**观察到的现象**: OB-032, OB-033, OB-034

**执行的命令**:

```sql
gsql -d postgres -c "SELECT pid, state, sent_lsn, write_lsn, flush_lsn, replay_lsn FROM pg_stat_get_wal_senders();"
```

```sql
gsql -d postgres -h standby_ip -c "SELECT pid, state, receive_lsn, replay_lsn FROM pg_stat_get_wal_receiver();"
```

```sql
ssh db_primary "sar -n DEV 1 5"
```

```sql
ssh db_standby "sar -n DEV 1 5"
```

**关键发现**: 主库`pg_stat_get_wal_senders`显示`sent_lsn`持续增长，但备库的`replay_lsn`增长缓慢，复制延迟（sent_lsn - replay_lsn）持续增大至GB级别。`sar`命令显示主备间网卡（eth0）的带宽使用率持续在95%以上，且`rxerr/s`和`txerr/s`（丢包/错包）指标显著上升。

**考虑的假设**: C5-RC-02, E1-RC-02
**排除的假设**: E1-RC-02 — 检查备库`iostat`，磁盘I/O使用率和await并不高，排除备库I/O能力不足。

### 根因确认 [T+25m]

DBA追溯WAL日志产生源头，确认带宽占用的根本原因。

**执行的命令**:

```sql
gsql -d postgres -c "SELECT pg_current_wal_lsn(), pg_wal_lsn_diff(pg_current_wal_lsn(), '0/0')/1024/1024 as current_wal_size_mb;"
```

```sql
gsql -d postgres -c "SELECT query, pid FROM dbe_perf.session_stat_activity WHERE query LIKE '%UPDATE%large_table%' OR query LIKE '%DELETE%large_table%';"
```

```sql
gsql -d postgres -c "SELECT schemaname, relname, n_tup_upd, n_tup_del FROM pg_stat_user_tables WHERE n_tup_upd > 1000000 OR n_tup_del > 1000000 ORDER BY n_tup_upd+n_tup_del DESC LIMIT 5;"
```

**确认根因**: C5-RC-02
**证据**: 发现一个后台数据清理任务正在对一张数亿行的大表执行全表更新（`UPDATE large_table SET status='inactive' WHERE create_time < '2023-01-01'`），该操作在短时间内产生了超过100GB的WAL日志。`pg_stat_user_tables`显示该表的`n_tup_upd`在短时间内急剧增加。正是这个操作导致主备同步数据量突增，占满网络带宽，进而引发连锁反应。

### 修复措施

临时缓解并优化数据清理策略。

**修复操作**:

- 1. 与业务方沟通后，临时终止了正在运行的全表更新任务（使用`SELECT pg_terminate_backend(pid)`）。
- 2. 将`synchronous_commit`参数临时改为`local`，让业务查询不再等待备库确认，快速恢复业务。
- 3. 指导开发人员将大批量数据清理任务改造为分批执行（例如使用`LIMIT`和循环），并在业务低峰期运行。
- 4. 考虑调整网络架构，为主备同步流量提供更高带宽或专用网络链路。
