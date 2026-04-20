# 核心业务表膨胀引发磁盘空间告警与主备延迟

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `C3-RC-03_EP-REP_L3` |
| 生成模式 | direct |
| 根因 | C3-RC-03 — 表/索引膨胀致空间持续增长 |
| 表象入口 | OB-034 — 主备复制延迟持续升高 |
| 入口组 | EP-REP |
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
  - `shared_buffers` = `32GB`
  - `work_mem` = `64MB`
  - `maintenance_work_mem` = `2GB`
  - `autovacuum` = `on`
  - `wal_keep_segments` = `1024`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| C3-RC-03 | RC | 表/索引膨胀致空间持续增长 | root_cause |
| OB-027 | OB | pg_database_size突增 | intermediate |
| OB-024 | OB | 磁盘使用率超过阈值 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | intermediate |
| OB-005 | OB | 语句长时间running无进展 | intermediate |
| OB-034 | OB | 主备复制延迟持续升高 | surface |

### 因果边

- **C3-RC-03** → **OB-027**: 由于核心业务表及其索引因高并发UPDATE/DELETE操作产生大量死元组，且autovacuum清理不及时，导致表和索引物理文件持续膨胀，数据库整体占用空间快速增长。
- **OB-027** → **OB-024**: 数据库文件（包括膨胀的表和索引）的持续增长，直接占用了数据盘的大量空间，导致磁盘使用率迅速攀升并超过告警阈值（如90%）。
- **OB-024** → **OB-004**: 磁盘空间接近耗尽，导致操作系统和数据库在进行I/O操作（尤其是写入新数据块或WAL日志）时，需要花费大量时间寻找可用空间或等待I/O队列，整体I/O性能急剧下降，表现为查询响应时间异常升高。
- **OB-004** → **OB-005**: I/O性能恶化导致所有依赖磁盘读写的操作变慢，包括复杂的查询、DDL以及后台的autovacuum进程。这些操作在pg_stat_activity中表现为长时间处于‘active’状态，看似无进展。
- **OB-005** → **OB-034**: 主库上长时间运行的DDL（如因空间紧张尝试进行的清理操作）或大事务会持有AccessExclusiveLock，阻塞备库回放进程（WAL receiver）应用相应的WAL记录。同时，主库I/O性能差也拖慢了WAL日志的生成和发送速度，两者共同导致备库的replay_lsn持续落后于主库的sent_lsn，复制延迟不断升高。

## 误导假设

### 假设 1: C3-RC-01 — 归档进程长期阻塞致WAL无法释放

- 支持该假设的 OB: OB-034, OB-025
- 排除证据: DBA检查了归档日志目录(pg_xlog/archive_status)，发现归档状态文件均为‘.done’状态，无‘.ready’文件积压。查询`pg_stat_archiver`视图显示`last_failed_time`为NULL，`last_archived_time`与当前时间接近，确认归档进程工作正常。同时，检查`pg_xlog`目录大小，其增长在合理范围内，与数据库活动量匹配，并未出现因归档失败导致的WAL日志无限堆积。因此排除了归档阻塞导致WAL无法回收，进而引发空间和复制延迟问题的假设。

## 诊断过程

### 告警触发 [T+0m]

监控系统连续触发‘主备复制延迟超过5分钟’告警。DBA登录备库，使用`gsql`连接后执行`select * from pg_stat_get_wal_senders();`，确认`sent_lsn`与`replay_lsn`差距持续扩大，延迟曲线呈上升趋势。

**观察到的现象**: OB-034

### 排查过程 [T+15m]

初步排查复制链路。首先检查主备网络和进程状态。在备库执行`cm_ctl query -Cv`确认集群状态正常。通过`gsql`在主库查询`pg_stat_replication`，确认WAL sender进程状态为‘streaming’，但`write_lag`和`flush_lag`很高。怀疑主库性能问题导致WAL生成或发送慢。检查主库操作系统，发现数据盘使用率已达95%（触发OB-024）。同时，业务方反馈核心交易查询变慢（OB-004）。DBA首先联想到可能是WAL堆积导致空间和延迟问题，即误导假设C3-RC-01。

**观察到的现象**: OB-034, OB-024, OB-004

**执行的命令**:

```sql
gsql -d postgres -c "select * from pg_stat_get_wal_senders();"
```

```sql
cm_ctl query -Cv
```

```sql
gsql -h primary_host -d postgres -c "select pid, application_name, client_addr, state, sync_state, write_lag, flush_lag from pg_stat_replication;"
```

```sql
df -h /gaussdb/data
```

**关键发现**: 主备连接正常，但复制延迟高。主库数据盘使用率95%。业务查询响应时间变慢。

**考虑的假设**: C3-RC-01
**排除的假设**: C3-RC-01 (通过检查归档状态和pg_xlog目录大小排除)

### 根因确认 [T+45m]

排除归档问题后，聚焦数据库内部空间使用。DBA检查数据库总体大小和表级空间使用情况。发现数据库总大小异常增长（OB-027），且增长主要来源于几个核心业务表。进一步分析这些表的膨胀情况，发现死元组比例和物理文件大小远超预期。同时，`pg_stat_activity`显示多个autovacuum worker因I/O等待而运行缓慢（关联到OB-005），清理速度跟不上元组产生速度。最终确认根因是表/索引膨胀。

**执行的命令**:

```sql
gsql -d postgres -c "select pg_database_size('my_db');"
```

```sql
gsql -d my_db -c "select schemaname, tablename, pg_relation_size(quote_ident(schemaname)||'.'||quote_ident(tablename)) as table_size, pg_total_relation_size(quote_ident(schemaname)||'.'||quote_ident(tablename)) as total_size from pg_tables where schemaname not in ('pg_catalog', 'information_schema') order by total_size desc limit 10;"
```

```sql
gsql -d my_db -c "select relname, n_live_tup, n_dead_tup, round(n_dead_tup::float/(n_live_tup+n_dead_tup+1)*100,2) as dead_ratio from pg_stat_user_tables where n_dead_tup > 10000 order by dead_ratio desc limit 5;"
```

```sql
gsql -d postgres -c "select query, state, wait_event_type, wait_event from dbe_perf.session_stat_activity where query like '%autovacuum%' or query like '%VACUUM%';"
```

```sql
gsql -d my_db -c "\di+ core_transaction_idx_001"
```

**确认根因**: C3-RC-03
**证据**: 1. 数据库`my_db`在过去一周内大小增长超过200GB。2. 核心表`core_transaction`的`n_dead_tup`高达数千万，死元组比例超过40%。3. 该表的索引`core_transaction_idx_001`的物理大小是估算健康大小的3倍以上（索引膨胀）。4. `pg_stat_activity`中有autovacuum进程状态为‘active’，等待事件类型为‘IO’，表明清理进程因磁盘I/O性能差而效率低下，形成恶性循环。

### 修复措施

采取紧急措施释放空间并根治膨胀问题。

**修复操作**:

- 1. 紧急清理：在业务低峰期，对膨胀最严重的`core_transaction`表执行`VACUUM FULL`（需申请维护窗口，因需AccessExclusiveLock）。
- 2. 重建索引：对膨胀的索引`core_transaction_idx_001`执行`REINDEX INDEX concurrently core_transaction_idx_001;`。
- 3. 优化autovacuum配置：针对核心大表，调整`autovacuum_vacuum_scale_factor`和`autovacuum_vacuum_cost_delay`，使其更积极地触发清理。
- 4. 监控加固：将表膨胀率（死元组比例）和索引膨胀率加入日常监控。
- 5. 长期优化：推动业务改造，将历史数据归档或分库分表，减少单表更新压力。
