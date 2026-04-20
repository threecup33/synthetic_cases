# 长事务阻塞备份致WAL堆积与磁盘空间告警

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `E2-RC-02_EP-DSK_L2` |
| 生成模式 | direct |
| 根因 | E2-RC-02 — 备份期间长事务阻塞备份进程 |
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
  - `archive_mode` = `on`
  - `archive_command` = `cp %p /archive/%f`
  - `lock_timeout` = `5min`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| E2-RC-02 | RC | 备份期间长事务阻塞备份进程 | root_cause |
| OB-050 | OB | 备份进程退出码非0 | intermediate |
| OB-025 | OB | WAL目录大小异常增长 | intermediate |
| OB-024 | OB | 磁盘使用率超过阈值 | surface |

### 因果边

- **E2-RC-02** → **OB-050**: gs_basebackup 备份进程启动后，需要获取 AccessShareLock 锁来确保备份一致性。一个未提交的长事务持有其他锁，导致备份进程在等待 AccessShareLock 时超时（lock_timeout），最终进程异常退出。
- **OB-050** → **OB-025**: 备份进程异常退出后，预定的物理备份失败。由于备份是定期清理旧 WAL 日志的触发条件之一，备份失败导致归档清理逻辑未被触发，WAL 日志文件在 pg_xlog 目录下持续累积，无法被正常删除。
- **OB-025** → **OB-024**: WAL 日志目录（pg_xlog）占用空间持续快速增长，而数据库数据文件本身增长平缓。WAL 目录所在的文件系统（通常与数据目录共享）可用空间被迅速耗尽，触发磁盘使用率告警。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发告警，显示数据库主节点（Primary）的 `/data` 分区磁盘使用率达到 95%，超过 90% 的告警阈值。告警信息显示占用空间增长最快的目录是数据库的数据目录。

**观察到的现象**: OB-024

### 排查过程 [T+10m]

DBA 登录主节点，首先检查磁盘空间分布，发现 pg_xlog 目录异常巨大。随后检查备份状态和数据库活动。

**观察到的现象**: OB-025, OB-050, OB-013

**执行的命令**:

```sql
df -h /data
```

```sql
du -sh /data/gaussdb/data/pg_xlog
```

```sql
gsql -p 26000 -d postgres -c "SELECT pid, usename, application_name, state, query_start, query FROM pg_stat_activity WHERE state <> 'idle' ORDER BY query_start;"
```

```sql
gsql -p 26000 -d postgres -c "SELECT * FROM dbe_perf.global_transaction_longxacts WHERE xact_start < now() - interval '1 hour';"
```

```sql
tail -100 /data/gaussdb/log/pg_log/postgresql-*.log | grep -E '(gs_basebackup|ERROR|FATAL)'
```

```sql
cat /var/spool/cron/root | grep gs_basebackup
```

**关键发现**: 1. `/data/gaussdb/data/pg_xlog` 目录占用 200GB，远超正常范围（通常<10GB）。2. 发现一个来自应用账户的会话，其事务已开启超过 8 小时，正在执行一个复杂的 `UPDATE ... WHERE ...` 操作。3. 日志中显示在告警前 2 小时，`gs_basebackup` 进程因超时失败，错误信息包含 `'canceling statement due to lock timeout'`。4. 定时任务配置显示，每日凌晨 2 点执行 `gs_basebackup` 进行物理全量备份。

**考虑的假设**: E2-RC-01, C3-RC-01, E2-RC-02
**排除的假设**: E2-RC-01：备份目标路径磁盘空间不足。证据：检查备份脚本，目标路径为独立的 `/backup` 分区，其使用率仅为 30%。, C3-RC-01：归档进程长期阻塞致WAL无法释放。证据：检查 `pg_stat_archiver` 视图，`last_archived_time` 为最近时间，`failed_count` 为 0，表明归档命令执行正常，WAL 文件已被成功归档到远程存储。

### 根因确认 [T+45m]

结合日志和会话信息，确认根因是长事务阻塞了备份进程，进而导致 WAL 清理失败。

**确认根因**: E2-RC-02
**证据**: 1. 日志中 `gs_basebackup` 的失败时间点与长事务的开始时间点吻合。2. 在 gsql 中执行 `SELECT pg_blocking_pids(pid) FROM pg_stat_activity WHERE application_name LIKE '%gs_basebackup%';`（模拟历史查询），结合日志可推断备份进程当时在等待该长事务持有的锁。3. 长事务的 SQL 涉及大批量更新，持有大量的行锁和表级锁，阻塞了备份进程获取 AccessShareLock。备份失败后，依赖备份成功信号来清理的旧 WAL 日志策略失效，导致空间堆积。

### 修复措施

解决长事务，手动清理 WAL，并优化备份和监控策略。

**修复操作**:

- 1. 与应用负责人确认后，使用 `SELECT pg_terminate_backend(<长事务PID>);` 终止阻塞的长事务会话。
- 2. 在业务低峰期，手动执行 `gs_basebackup` 成功完成备份。
- 3. 备份成功后，观察系统自动清理了部分旧 WAL 日志，释放了约 180GB 空间。
- 4. 为预防复发：a) 在数据库中设置 `idle_in_transaction_session_timeout`。 b) 在备份脚本中增加前置检查，使用 `dbe_perf.global_transaction_longxacts` 视图判断是否存在运行时间过长的活跃事务。 c) 增强监控，对长时间运行的事务和 WAL 目录大小进行告警。
