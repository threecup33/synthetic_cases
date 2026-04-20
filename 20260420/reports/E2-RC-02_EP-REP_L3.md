# 长事务阻塞gs_basebackup导致WAL堆积与主备延迟

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `E2-RC-02_EP-REP_L3` |
| 生成模式 | direct |
| 根因 | E2-RC-02 — 备份期间长事务阻塞备份进程 |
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
  - `archive_mode` = `on`
  - `archive_command` = `cp %p /archive/%f`
  - `wal_keep_segments` = `1024`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| E2-RC-02 | RC | 备份期间长事务阻塞备份进程 | root_cause |
| OB-052 | OB | 备份进程长时间等待AccessShareLock | intermediate |
| OB-037 | OB | 归档命令执行失败 | intermediate |
| OB-025 | OB | WAL目录大小异常增长 | intermediate |
| OB-006 | OB | 统计信息严重滞后 | intermediate |
| OB-034 | OB | 主备复制延迟持续升高 | surface |

### 因果边

- **E2-RC-02** → **OB-052**: gs_basebackup备份进程启动后，需要获取数据库的AccessShareLock以获取一致性快照。此时一个未提交的长事务（例如批量数据清理）持有了AccessExclusiveLock，导致备份进程长时间等待锁，无法继续执行。
- **OB-052** → **OB-037**: 备份进程长时间卡在等待锁阶段，导致其无法正常完成备份流程并退出。备份流程未完成，使得数据库认为备份仍在进行中，因此持续保留WAL日志，阻塞了正常的WAL归档进程，导致归档命令因等待WAL文件释放而执行失败。
- **OB-037** → **OB-025**: 由于归档命令持续失败，WAL日志文件无法被成功归档并从pg_xlog目录中移除。新的WAL日志持续生成，导致pg_xlog目录大小不断累积，出现异常增长。
- **OB-025** → **OB-034**: 主库的WAL目录空间被占满，导致WAL sender进程无法写入新的WAL日志，进而影响向备库发送WAL日志的速率。备库接收WAL日志的速度变慢，导致其回放位置（replay_lsn）与主库发送位置（sent_lsn）之间的差距持续拉大，表现为复制延迟持续升高。

## 误导假设

### 假设 1: E2-RC-01 — 备份目标路径磁盘空间不足

- 支持该假设的 OB: OB-051
- 排除证据: DBA通过`df -h`命令检查了备份目标挂载点，发现剩余空间超过500GB，远大于数据库总大小。同时，检查gs_basebackup日志，未发现任何与磁盘空间不足相关的错误信息。备份文件（.tar.gz）在初始创建后大小便不再增长，说明问题并非目标磁盘写满，而是备份进程本身被阻塞。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发告警，显示主备数据库间的复制延迟（replay_lag）持续升高，已超过10分钟，且延迟曲线无收敛趋势。

**观察到的现象**: OB-034

### 排查过程 [T+15m]

DBA登录主库，首先检查复制状态和WAL相关目录。发现WAL目录（pg_xlog）占用率异常高。同时，检查备份任务状态，发现一个计划内的gs_basebackup任务状态异常。

**观察到的现象**: OB-025, OB-037, OB-052

**执行的命令**:

```sql
gsql -d postgres -c "SELECT pid, usename, application_name, client_addr, state, backend_start, query_start, query FROM pg_stat_activity WHERE query NOT LIKE '%pg_stat_activity%' AND state != 'idle';"
```

```sql
gsql -d postgres -c "SELECT sent_lsn, write_lsn, replay_lsn, write_lag, replay_lag FROM pg_stat_replication;"
```

```sql
du -sh /gaussdb/data/db1/pg_xlog/
```

```sql
ps aux | grep gs_basebackup
```

```sql
tail -100 /gaussdb/log/pg_log/db1/postgresql-*.log | grep -E '(archive|ERROR)'
```

**关键发现**: 1. 主备复制连接正常，但replay_lag持续增长。2. pg_xlog目录大小已超过200GB，远超正常范围。3. 存在一个运行时间超过2小时的gs_basebackup进程。4. 数据库日志中频繁出现“archive command failed with exit code 1”错误。

**考虑的假设**: E2-RC-01, E2-RC-02, E1-RC-01
**排除的假设**: E2-RC-01：检查备份目标磁盘空间充足。E1-RC-01：检查主备网络带宽正常，无丢包。

### 根因确认 [T+45m]

深入分析锁等待和长事务。发现备份进程在等待一个AccessShareLock，而该锁被一个运行时间极长的事务阻塞。该长事务是一个未提交的、用于清理历史数据的DELETE操作。

**执行的命令**:

```sql
gsql -d postgres -c "SELECT locktype, database, relation, pid, mode, granted, fastpath FROM pg_locks WHERE pid IN (SELECT pid FROM pg_stat_activity WHERE query LIKE '%gs_basebackup%' OR query LIKE '%DELETE%');"
```

```sql
gsql -d postgres -c "SELECT pg_blocking_pids(pid), pid, usename, query_start, state, query FROM pg_stat_activity WHERE pid IN (SELECT pid FROM pg_stat_activity WHERE query LIKE '%gs_basebackup%');"
```

```sql
gsql -d postgres -c "SELECT xact_start, query_start, state_change, state, query FROM pg_stat_activity WHERE state = 'active' AND xact_start < now() - interval '3 hours';"
```

**确认根因**: E2-RC-02
**证据**: 查询pg_locks和pg_stat_activity视图确认：1. gs_basebackup进程（pid: 3345）的状态为‘active’，正在等待‘AccessShareLock’。2. 一个来自应用账户的DELETE事务（pid: 2217）已运行超过3小时，持有着‘AccessExclusiveLock’。3. 阻塞关系链清晰显示：pid 2217 -> pid 3345。这正是导致备份进程（gs_basebackup）长时间挂起，进而引发后续一系列问题的根本原因。

### 修复措施

与业务方确认后，终止了阻塞备份的长事务，并优化了大数据量清理作业的执行方式。备份进程随后自动完成，WAL归档恢复，复制延迟逐渐消失。

**修复操作**:

- 1. 使用`SELECT pg_terminate_backend(2217);`终止长时间运行的DELETE事务。
- 2. 监控确认gs_basebackup进程完成，WAL目录大小开始下降，归档日志恢复。
- 3. 建议业务方将大批量数据清理改为分批执行，并在业务低峰期进行。
- 4. 在备份脚本中增加检查，确保备份开始前没有运行时间过长的未提交事务。
