# 大事务导致WAL日志激增、归档失败并触发磁盘空间告警

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `E1-RC-03_EP-DSK_L3` |
| 生成模式 | direct |
| 根因 | E1-RC-03 — 大事务致WAL日志量突增 |
| 表象入口 | OB-024 — 磁盘使用率超过阈值 |
| 入口组 | EP-DSK |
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
  - `wal_keep_segments` = `1024`
  - `archive_mode` = `on`
  - `archive_command` = `cp %p /archive/%f`
  - `max_standby_streaming_delay` = `300s`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| E1-RC-03 | RC | 大事务致WAL日志量突增 | root_cause |
| OB-025 | OB | WAL目录大小异常增长 | intermediate |
| OB-034 | OB | 主备复制延迟持续升高 | intermediate |
| OB-037 | OB | 归档命令执行失败 | intermediate |
| OB-027 | OB | pg_database_size突增 | intermediate |
| OB-024 | OB | 磁盘使用率超过阈值 | surface |

### 因果边

- **E1-RC-03** → **OB-025**: 一个长时间运行、未提交的大事务（例如批量更新数千万行）会持续产生大量WAL日志，这些日志在事务提交前无法被清理或回收，导致pg_xlog/pg_wal目录大小急剧膨胀。
- **OB-025** → **OB-034**: 主库WAL日志量激增，导致备库需要通过网络接收和回放的WAL数据量远超其处理能力，即使网络带宽充足，备库的WAL replay进程也无法跟上主库的生成速度，复制延迟持续升高。
- **OB-025** → **OB-037**: WAL日志文件快速生成，归档进程（archive_command）需要频繁调用外部命令（如cp/scp）来归档这些文件。如果归档目标存储I/O性能不足或网络短暂拥塞，归档命令可能因超时而执行失败。
- **OB-037** → **OB-024**: 归档命令失败导致已切换的WAL段文件无法被移除，它们会继续保留在pg_xlog/pg_wal目录中。同时，主库仍在持续生成新的WAL日志，双重因素导致WAL目录所在分区的磁盘使用率迅速达到告警阈值。
- **OB-034** → **OB-024**: 主备复制延迟升高，导致主库上`max_standby_streaming_delay`或`wal_keep_segments`参数触发的WAL保留机制生效，主库需要保留更多的WAL日志以供备库追赶，进一步加剧了WAL目录的磁盘空间消耗。
- **E1-RC-03** → **OB-027**: 大事务所做的数据修改（如UPDATE）会产生新的元组版本，旧版本成为死元组，但事务未提交前无法被清理，导致表文件物理大小（pg_database_size反映）临时性突增。

## 误导假设

### 假设 1: E1-RC-01 — 网络带宽不足致同步延迟

- 支持该假设的 OB: OB-034
- 排除证据: DBA使用`gsql`连接主库，查询`dbe_perf.gs_wal_sender`视图，发现`sent_location`与`write_location`、`flush_location`、`replay_location`之间的差距在持续拉大，但`sent_queue`和`write_queue`长度并不高。同时，使用`ifstat`或`sar -n DEV`监控主备节点间网卡流量，发现带宽利用率远未达到上限（例如，千兆网卡仅使用30%）。这表明WAL数据能够被及时发送到备库，延迟主要来自备库的回放处理能力，而非网络传输瓶颈。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发磁盘使用率告警，显示主库数据库实例所在数据盘（挂载点 /gaussdb/data）使用率超过90%阈值。告警信息显示空间在过去2小时内快速增长了约200GB。

**观察到的现象**: OB-024

### 排查过程 [T+15m]

DBA登录主库节点，首先使用`df -h`确认磁盘使用情况。然后进入数据库数据目录，使用`du -sh *`发现`pg_xlog`目录异常巨大，超过150GB。同时，检查备库状态时发现复制延迟告警。初步怀疑是WAL日志积压导致。

**观察到的现象**: OB-025, OB-034

**执行的命令**:

```sql
df -h /gaussdb/data
```

```sql
cd /gaussdb/data/pg_xlog && du -sh *
```

```sql
gsql -p 26000 -d postgres -c "SELECT * FROM dbe_perf.gs_wal_receiver;"
```

```sql
gsql -p 26000 -d postgres -c "SELECT pid, state, sent_location, write_location, flush_location, replay_location FROM dbe_perf.gs_wal_sender;"
```

**关键发现**: 1. `/gaussdb/data` 使用率92%。2. `pg_xlog` 目录占用158GB。3. 备库`replay_location`落后主库`sent_location`约50GB WAL日志，延迟持续增加。4. 归档日志目录`/archive`中最新文件时间戳滞后。

**考虑的假设**: E1-RC-01, E1-RC-03, E1-RC-04
**排除的假设**: E1-RC-01: 通过检查网络流量和WAL sender队列，排除了网络带宽不足是主因。

### 根因确认 [T+45m]

DBA深入检查WAL日志产生源头和当前活动事务。首先检查归档状态，发现大量归档失败记录。然后查询当前长事务和WAL生成速率，最终定位到一个运行了数小时未提交的批量更新事务。

**确认根因**: E1-RC-03
**证据**: 1. 查询`pg_catalog.pg_stat_archiver`显示`last_failed_wal`和`last_failed_time`频繁出现，`failed_count`很高，确认OB-037。2. 执行`gsql -p 26000 -d postgres -c \"SELECT pid, xact_start, query_start, state, query FROM dbe_perf.session_statistics WHERE state = 'active' AND xact_start < now() - interval '1 hour' ORDER BY xact_start;\"`，发现一个PID为12345的会话，其事务开始于3小时前，正在执行`UPDATE large_table SET status = 'processed' WHERE batch_id = 100;`，该表有数千万行。3. 查询`SELECT pg_current_xlog_location();`并等待1分钟后再次查询，计算出的WAL生成速率异常高（>100 MB/s），远超平时水平。结合长事务的存在，确认为该大事务持续产生海量WAL日志。

### 修复措施

与业务方沟通后，决定中断该大事务以释放WAL压力。随后清理积压的WAL日志并修复归档。

**修复操作**:

- 1. 使用`SELECT pg_terminate_backend(12345);`终止导致问题的大事务会话。
- 2. 事务终止后，观察`pg_xlog`目录大小开始下降，归档进程恢复正常。
- 3. 手动执行`pg_switch_xlog()`（或`pg_switch_wal()`）几次，促使旧WAL段文件被归档和清理。
- 4. 建议业务方将大批量操作拆分为小批次事务执行，并设置合理的`statement_timeout`。
- 5. 检查并优化归档命令的可靠性和性能，例如增加重试机制或使用更高效的传输工具。
