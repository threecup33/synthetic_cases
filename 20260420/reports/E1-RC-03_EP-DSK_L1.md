# 批量数据清理事务导致WAL目录膨胀触发磁盘空间告警

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `E1-RC-03_EP-DSK_L1` |
| 生成模式 | direct |
| 根因 | E1-RC-03 — 大事务致WAL日志量突增 |
| 表象入口 | OB-024 — 磁盘使用率超过阈值 |
| 入口组 | EP-DSK |
| 复杂度等级 | L2 (score=3) |
| 链路深度 | 2 |
| 涉及 OB 数 | 2 |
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
| OB-024 | OB | 磁盘使用率超过阈值 | surface |

### 因果边

- **E1-RC-03** → **OB-025**: 一个长时间运行、修改大量数据的事务（如批量UPDATE/DELETE）在提交前会持续产生WAL日志。由于GaussDB的WAL机制，这些日志在事务提交前无法被清理或归档，导致pg_xlog目录（或pg_wal目录）占用的磁盘空间急剧增长。
- **OB-025** → **OB-024**: WAL日志目录（pg_xlog/pg_wal）位于数据库数据盘。该目录的异常、快速膨胀直接消耗了数据盘的可用空间，导致磁盘使用率迅速超过预设的告警阈值（如90%）。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发告警，显示数据库主节点（Primary）所在服务器的数据盘使用率在短时间内从75%飙升至92%，超过90%的告警阈值。

**观察到的现象**: OB-024

### 排查过程 [T+5m]

DBA登录主节点服务器，首先使用`df -h`命令确认了数据盘使用率确实超过90%。接着，进入数据库数据目录，使用`du -sh *`命令发现`pg_xlog`目录大小异常，达到了约50GB，远超正常范围（通常为max_wal_size的1-2倍）。

**观察到的现象**: OB-025

**执行的命令**:

```sql
df -h /data
```

```sql
cd /data/gaussdb/data/db1; du -sh * | sort -rh
```

**关键发现**: 数据盘使用率92%，其中pg_xlog目录占用约50GB空间，是主要空间消耗者。

**考虑的假设**: C3-RC-03, C3-RC-05, E1-RC-03
**排除的假设**: C3-RC-03（表/索引膨胀）：通过`gsql`连接数据库，查询`pg_relation_size`，未发现单个表或索引有异常的巨大尺寸。, C3-RC-05（日志文件无限增长）：检查`pg_log`目录，大小正常，且日志轮转配置正确。

### 根因确认 [T+15m]

DBA怀疑是未提交的大事务导致WAL堆积。通过`gsql`查询`pg_stat_activity`和`pg_xact`相关视图，寻找长时间运行的事务。

**确认根因**: E1-RC-03
**证据**: 执行命令 `gsql -d postgres -c "SELECT pid, usename, application_name, state, xact_start, now()-xact_start as duration, query FROM pg_stat_activity WHERE state='active' AND xact_start IS NOT NULL ORDER BY xact_start;"` 发现一个`pid`为`8848`的会话，其事务已运行超过2小时，正在执行的`query`是一个涉及数百万行数据的`DELETE FROM large_table WHERE create_time < '2023-01-01';`语句。同时，查询`pg_current_xlog_location()`与`pg_stat_replication`中备库的`replay_location`，发现主备复制延迟不大，排除了备库回放慢导致WAL堆积的可能。确认是此大事务未提交，导致其产生的所有WAL日志都无法被清理，从而撑满了pg_xlog目录。

### 修复措施

与业务方确认后，该清理任务可以中断。DBA终止了该长事务，并建议后续将大操作拆分为小批次执行。

**修复操作**:

- 使用 `SELECT pg_terminate_backend(8848);` 终止阻塞事务进程。
- 事务终止后，观察到checkpoint进程被触发，pg_xlog目录中的部分旧WAL文件被清理，磁盘空间逐渐释放。
- 建议开发方修改批量清理逻辑，使用`LIMIT`和循环分批提交，并设置合理的`statement_timeout`。
