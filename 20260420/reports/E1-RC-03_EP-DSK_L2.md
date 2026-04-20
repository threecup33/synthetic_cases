# 大事务导致WAL积压与主备延迟，进而引发磁盘空间告警

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `E1-RC-03_EP-DSK_L2` |
| 生成模式 | direct |
| 根因 | E1-RC-03 — 大事务致WAL日志量突增 |
| 表象入口 | OB-024 — 磁盘使用率超过阈值 |
| 入口组 | EP-DSK |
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
  - `wal_keep_segments` = `1024`
  - `max_size_for_xlog_prune` = `64GB`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| E1-RC-03 | RC | 大事务致WAL日志量突增 | root_cause |
| OB-025 | OB | WAL目录大小异常增长 | intermediate |
| OB-034 | OB | 主备复制延迟持续升高 | intermediate |
| OB-024 | OB | 磁盘使用率超过阈值 | surface |

### 因果边

- **E1-RC-03** → **OB-025**: 一个长时间运行、涉及大量数据修改的大事务（如批量更新/删除）会产生海量的WAL日志记录。由于事务在提交前，其产生的WAL日志不能被回收或归档，导致pg_xlog（或pg_wal）目录下的WAL文件持续累积，占用大量磁盘空间。
- **OB-025** → **OB-034**: WAL日志在主库上大量生成并积压，需要通过网络同步到备库。备库的WAL接收（receiver）和回放（replay）进程处理能力有限，无法跟上主库WAL的生成速度，导致备库的replay_lsn持续落后于主库的sent_lsn，复制延迟不断增大。
- **OB-034** → **OB-024**: 由于主备复制延迟持续升高，主库必须保留更多的WAL日志文件，以确保备库在追平数据时能够获取到所需的日志。根据GaussDB/openGauss的WAL保留机制（max_size_for_xlog_prune），主库无法及时清理已提交事务的旧WAL文件，导致WAL目录占用的磁盘空间持续增长，最终触发磁盘使用率告警。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发告警，显示数据库主节点（Primary）的 `/data` 分区磁盘使用率超过90%阈值。告警信息显示主要增长来自数据库数据目录。

**观察到的现象**: OB-024

### 排查过程 [T+5m]

DBA登录主库，首先检查数据库总体大小和表空间使用情况，未发现异常增长。随后检查WAL目录大小，发现异常。同时检查主备状态，发现复制延迟。

**观察到的现象**: OB-025, OB-034

**执行的命令**:

```sql
df -h /data
```

```sql
du -sh /data/ogdata/pg_xlog
```

```sql
gsql -d postgres -c "SELECT pg_database_size('myapp_db');"
```

```sql
gsql -d postgres -c "SELECT slot_name, pg_wal_lsn_diff(pg_current_wal_lsn(), restart_lsn) AS replication_lag_bytes FROM pg_replication_slots;"
```

```sql
gsql -d postgres -c "SELECT pid, application_name, client_addr, state, sync_state, sent_lsn, write_lsn, flush_lsn, replay_lsn FROM pg_stat_replication;"
```

```sql
gsql -d postgres -c "SELECT pg_size_pretty(pg_wal_lsn_diff(pg_current_wal_lsn(), replay_lsn)) AS replication_lag FROM pg_stat_get_wal_receiver();"  # 在备库执行
```

**关键发现**: 1. `/data/ogdata/pg_xlog` 目录占用超过50GB，远超正常范围（通常几GB）。2. 主备复制延迟高达数百GB（通过sent_lsn与replay_lsn差值计算）。3. `pg_stat_activity` 中发现一个运行时间超过2小时的UPDATE事务，其`backend_xid`不为空，且`backend_xmin`值较老。

**考虑的假设**: C3-RC-05, E1-RC-01
**排除的假设**: C3-RC-05 (日志文件无限增长)：检查`log_directory`大小正常，排除日志文件问题。, E1-RC-01 (网络带宽不足致同步延迟)：检查网络监控，带宽使用率正常，未达瓶颈。

### 根因确认 [T+25m]

进一步分析长事务与WAL生成的关系，确认根因。

**确认根因**: E1-RC-03
**证据**: 1. 通过查询 `SELECT * FROM dbe_perf.transaction_longest_xidrunning;` 确认存在一个运行极长、XID年龄很大的事务。2. 结合 `pg_stat_activity` 中该事务的查询文本，确认是一个对千万级大表的全表更新操作（`UPDATE large_table SET status = 'processed' WHERE create_time < '2024-01-01';`）。3. 执行 `SELECT pg_current_wal_lsn(), pg_wal_lsn_diff(pg_current_wal_lsn(), '0/0') AS total_wal_bytes;` 并与2小时前的记录对比，发现WAL生成速率异常高，且与长事务开始时间吻合。这证实了该大事务是导致WAL暴增、复制延迟和磁盘空间问题的根源。

### 修复措施

与业务方沟通后，终止该大事务，并建议业务方将大批量操作改为分批次执行。同时，临时清理部分WAL文件（需确保备库已应用）以释放空间。

**修复操作**:

- 使用 `SELECT pg_terminate_backend(pid);` 终止运行大事务的会话。
- 事务终止后，观察WAL目录大小开始下降，主备延迟逐渐减少。
- 在备库确认replay_lsn追上后，在主库执行checkpoint (`CHECKPOINT;`)，促进旧WAL文件的清理。
- 建议开发方将大更新改写为循环分批提交，并设置合理的`statement_timeout`。
