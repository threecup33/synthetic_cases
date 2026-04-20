# 长事务阻塞gs_basebackup导致备份失败并引发死锁

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `E2-RC-02_EP-LCK_L4` |
| 生成模式 | direct |
| 根因 | E2-RC-02 — 备份期间长事务阻塞备份进程 |
| 表象入口 | OB-011 — 死锁日志出现 |
| 入口组 | EP-LCK |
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
  - `lock_timeout` = `1min`
  - `max_connections` = `1000`
  - `shared_buffers` = `32GB`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| E2-RC-02 | RC | 备份期间长事务阻塞备份进程 | root_cause |
| B3-RC-01 | RC | 长事务未及时提交持锁 | root_cause |
| OB-052 | OB | 备份进程长时间等待AccessShareLock | intermediate |
| OB-050 | OB | 备份进程退出码非0 | intermediate |
| OB-053 | OB | 备份文件大小异常（过小或为空） | intermediate |
| OB-010 | OB | 锁等待出现 | intermediate |
| OB-013 | OB | 事务平均持续时间异常长 | intermediate |
| OB-005 | OB | 语句长时间running无进展 | intermediate |
| OB-011 | OB | 死锁日志出现 | surface |

### 因果边

- **E2-RC-02** → **OB-052**: gs_basebackup备份进程启动后，需要获取AccessShareLock锁来读取数据库一致性快照，但被长事务持有的锁阻塞，导致备份进程长时间等待。
- **B3-RC-01** → **OB-013**: 应用层存在未提交的长事务，导致事务持续时间远超正常业务逻辑所需时间。
- **OB-013** → **OB-010**: 长事务持有了表级锁（如AccessExclusiveLock），阻塞了其他需要获取冲突锁（如AccessShareLock）的会话，导致锁等待链形成。
- **OB-010** → **OB-005**: 被阻塞的会话（包括备份进程和其他业务查询）在pg_stat_activity中显示为active状态，但长时间无进展，等待锁释放。
- **OB-052** → **OB-050**: 备份进程在等待锁超时（lock_timeout）后，未能成功获取锁，备份任务失败并返回非0退出码。
- **OB-050** → **OB-053**: 备份进程异常退出，导致生成的备份文件不完整，文件大小远小于预期或为空文件。
- **OB-005** → **OB-011**: 在复杂的锁等待场景下，多个会话（包括备份进程、长事务、以及被长事务阻塞的其他DML）以不一致的顺序请求锁资源，最终形成死锁环，被数据库死锁检测器发现并记录日志。

## 误导假设

### 假设 1: E2-RC-01 — 备份目标路径磁盘空间不足

- 支持该假设的 OB: OB-024, OB-053
- 排除证据: DBA使用 `df -h` 命令检查备份目标挂载点，发现剩余空间超过500GB，远大于数据库总大小。同时检查 `pg_database_size('dbname')` 确认数据库大小约200GB，排除了空间不足导致备份文件异常的可能。

### 假设 2: E2-RC-03 — 备份工具配置错误（路径/权限/参数）

- 支持该假设的 OB: OB-050
- 排除证据: DBA检查了gs_basebackup命令的完整路径、参数格式和备份目录权限（`ls -ld /backup`），确认均正确无误。并且使用相同命令和参数在另一个空闲时段手动执行备份成功，排除了配置错误的可能性。

## 诊断过程

### 告警触发 [T+0m]

监控系统告警显示数据库死锁日志激增。同时，夜间定时备份任务失败告警触发。DBA首先查看数据库日志（`/gaussdb/data/pg_log/postgresql-*.log`），发现大量 `deadlock detected` 错误记录。

**观察到的现象**: OB-011

### 排查过程 [T+10m]

DBA登录主库，首先排查备份失败原因。检查备份脚本日志，发现gs_basebackup命令以非0状态码退出。DBA初步怀疑是备份环境问题。

**观察到的现象**: OB-050

**执行的命令**:

```sql
tail -100 /var/log/backup.log
```

```sql
echo $? (检查上次备份命令退出码)
```

**关键发现**: 备份日志显示 `gs_basebackup: could not connect to server: FATAL:  the database system is not accepting connections`，但数据库实际运行正常。这提示备份进程可能在连接后遇到了内部错误。备份退出码为1。

**考虑的假设**: E2-RC-01, E2-RC-03
**排除的假设**: E2-RC-01：备份目标磁盘空间充足。E2-RC-03：备份命令和权限配置经检查无误。

### 排查过程 [T+25m]

DBA检查生成的备份文件，发现其大小异常。同时，为了排查死锁，查询当前锁等待和活动会话情况。

**观察到的现象**: OB-053, OB-010, OB-013, OB-005, OB-027

**执行的命令**:

```sql
ls -lh /backup/base.tar.gz
```

```sql
du -sh /backup/
```

```sql
gsql -d postgres -c "SELECT pid, locktype, relation::regclass, mode, granted, waitstart FROM pg_locks l LEFT JOIN pg_stat_activity a ON l.pid = a.pid WHERE NOT granted OR a.state='active' ORDER BY waitstart;"
```

```sql
gsql -d postgres -c "SELECT pid, usename, application_name, client_addr, state, xact_start, query_start, query FROM dbe_perf.session_stat_activity WHERE state <> 'idle' ORDER BY xact_start;"
```

```sql
gsql -d postgres -c "SELECT pg_database_size('myappdb');"
```

**关键发现**: 备份文件仅50MB，而数据库实际大小为200GB。锁查询显示多个会话在等待 `AccessShareLock`，阻塞者为同一个PID，该PID对应的事务开始时间（xact_start）在8小时前。活动会话查询确认该PID为一个未提交的`UPDATE`事务，且其查询为对大表的全量更新。同时发现gs_basebackup的进程PID也在锁等待列表中，状态为`active`但无进展。

**考虑的假设**: B3-RC-01

### 根因确认 [T+40m]

结合所有发现，DBA确认了根因链条。长事务持有了表锁，阻塞了备份进程获取AccessShareLock，导致备份失败。同时，备份进程和其他被阻塞的会话形成了复杂的锁依赖，最终触发了死锁检测。

**确认根因**: E2-RC-02, B3-RC-01
**证据**: 1. 活动会话查询确认长事务PID（12345）及其未提交的UPDATE语句。2. 锁查询显示备份进程PID（67890）在等待`AccessShareLock`，而阻塞者正是PID 12345。3. 死锁日志中的进程列表包含了PID 12345和67890以及其他被阻塞的DML会话PID，锁等待图形成了环。4. 手动终止长事务（`SELECT pg_terminate_backend(12345);`）后，备份进程立即失败退出（因锁等待超时），但死锁告警停止，其他被阻塞会话恢复正常。

### 修复措施

采取短期和长期措施解决并预防问题。

**修复操作**:

- 1. 紧急操作：使用 `SELECT pg_terminate_backend(pid);` 终止长事务PID 12345，解除锁阻塞。
- 2. 联系应用团队，审查并修复导致长事务的代码逻辑（如未提交的事务、大批量更新未分批次）。
- 3. 调整备份策略：将全量备份时间窗口调整至业务绝对低峰期，并在备份前增加检查点，使用 `gsql -c 'CHECKPOINT;'`。
- 4. 设置监控告警：对 `dbe_perf.session_stat_activity` 中 `xact_start` 超过1小时的事务进行告警。
- 5. 考虑在非关键备份任务中增加 `--no-synchronized-snapshots` 参数（如果版本支持），但这可能影响备份一致性，需评估风险。
