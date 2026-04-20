# 大事务导致WAL日志激增引发主备复制延迟

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `E1-RC-03_EP-REP_L2` |
| 生成模式 | direct |
| 根因 | E1-RC-03 — 大事务致WAL日志量突增 |
| 表象入口 | OB-034 — 主备复制延迟持续升高 |
| 入口组 | EP-REP |
| 复杂度等级 | L1 (score=4) |
| 链路深度 | 3 |
| 涉及 OB 数 | 3 |
| 误导假设数 | 0 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 主备
- 节点数: 2
- 数据库版本: openGauss 5.0.0
- 关键配置:
  - `wal_level` = `logical`
  - `max_wal_size` = `64GB`
  - `checkpoint_timeout` = `15min`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| E1-RC-03 | RC | 大事务致WAL日志量突增 | root_cause |
| OB-025 | OB | WAL目录大小异常增长 | intermediate |
| OB-031 | OB | 存储读写延迟突增 | intermediate |
| OB-034 | OB | 主备复制延迟持续升高 | surface |

### 因果边

- **E1-RC-03** → **OB-025**: 一个长时间运行、未提交的大事务（例如批量数据清理或迁移）会持续产生大量WAL日志，这些日志必须被写入pg_xlog目录，导致该目录空间占用迅速增长。
- **OB-025** → **OB-031**: WAL目录所在的存储设备因大量WAL日志的持续写入而达到I/O吞吐上限，导致该设备的平均读写延迟（await）显著升高，影响所有需要访问该设备的I/O操作。
- **OB-031** → **OB-034**: 备库的WAL接收进程（WAL receiver）和回放进程（startup）需要从主库接收并写入、读取WAL日志。主库WAL写入延迟高会减慢发送速度，备库自身存储I/O延迟高会减慢WAL日志的写入和回放速度，两者叠加导致复制延迟（sent_lsn与replay_lsn的差距）持续增大。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发告警，显示主备数据库间的复制延迟（replication lag）持续升高，已超过5分钟阈值。告警显示备库的replay_lsn与主库的sent_lsn差距不断拉大。

**观察到的现象**: OB-034

### 排查过程 [T+10m]

DBA首先登录备库，检查复制状态和备库自身负载。

**观察到的现象**: OB-031

**执行的命令**:

```sql
gsql -d postgres -c "SELECT pid, state, sender_sent_location, receiver_replay_location, sync_state FROM pg_stat_replication;"
```

```sql
gsql -d postgres -c "SELECT * FROM dbe_perf.session_stat WHERE query LIKE '%DELETE%' OR query LIKE '%UPDATE%large_table%';"
```

```sql
iostat -x 1 5 (在备库操作系统执行)
```

**关键发现**: 主备连接正常（WAL sender/receiver进程存在），但replay_location增长缓慢。备库操作系统iostat显示，WAL所在磁盘的await指标持续在100ms以上，util接近100%。备库当前无长查询。

**考虑的假设**: E1-RC-02
**排除的假设**: E1-RC-02：备库I/O能力不足。虽然备库I/O延迟高，但这是现象而非根因，需要排查I/O负载的来源。

### 根因确认 [T+25m]

DBA转向主库排查，检查WAL生成情况和活跃事务。

**执行的命令**:

```sql
du -sh /gaussdb/data/db1/pg_xlog (在主库操作系统执行)
```

```sql
gsql -d postgres -c "SELECT pg_current_xlog_location();"
```

```sql
gsql -d postgres -c "SELECT pid, xact_start, query_start, state, query FROM dbe_perf.session_stat WHERE state='active' ORDER BY xact_start;"
```

```sql
gsql -d postgres -c "SELECT schemaname, relname, n_tup_del, n_tup_upd FROM pg_stat_all_tables WHERE n_tup_del+n_tup_upd > 1000000 ORDER BY n_tup_del+n_tup_upd DESC LIMIT 5;"
```

**确认根因**: E1-RC-03
**证据**: 1. 主库pg_xlog目录大小异常，已达50GB，远超正常范围。2. 发现一个已运行超过2小时的事务，其执行的SQL为`DELETE FROM audit_log WHERE created_at < '2023-12-01';`，该表有数亿条记录。3. 检查该表统计信息，发现自事务开始后，n_tup_del已增长超过8000万。确认正是这个未提交的大删除事务，持续产生巨量WAL日志，写满WAL目录并压垮存储I/O，进而导致主库发送WAL慢、备库应用WAL也慢。

### 修复措施

与开发团队确认后，终止该大事务，并建议后续将大表数据清理改为分批执行。

**修复操作**:

- 使用gsql连接到主库，执行 `SELECT pg_terminate_backend(pid);` 终止运行大DELETE语句的会话。
- 事务回滚后，观察主库pg_xlog目录大小逐渐回落，主备复制延迟开始下降并最终恢复正常。
- 与业务方制定规范，禁止在业务高峰期运行可能产生大量WAL日志的单一事务，需使用分批提交策略。
