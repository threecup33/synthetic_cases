# gs_basebackup物理备份因长事务锁等待超时失败

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `E2-RC-02_EP-BKP_L1` |
| 生成模式 | direct |
| 根因 | E2-RC-02 — 备份期间长事务阻塞备份进程 |
| 表象入口 | OB-050 — 备份进程退出码非0 |
| 入口组 | EP-BKP |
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
  - `lock_timeout` = `0`
  - `statement_timeout` = `0`
  - `max_connections` = `5000`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| E2-RC-02 | RC | 备份期间长事务阻塞备份进程 | root_cause |
| OB-052 | OB | 备份进程长时间等待AccessShareLock | intermediate |
| OB-050 | OB | 备份进程退出码非0 | surface |

### 因果边

- **E2-RC-02** → **OB-052**: gs_basebackup 备份进程启动时，需要获取数据库级的 AccessShareLock 以获取一致性快照。一个未提交的长事务（例如一个长时间运行的批量数据清理脚本）持有了其他锁，阻塞了 AccessShareLock 的获取，导致备份进程在锁等待队列中排队。
- **OB-052** → **OB-050**: 备份进程在等待 AccessShareLock 时，超过了其内部或外部调度器设置的超时时间（例如，备份脚本配置了超时参数）。当超时触发后，备份进程被强制终止，返回非零的退出码，表示备份任务失败。

## 诊断过程

### 告警触发 [T+0m]

夜间自动化物理备份任务失败告警。备份脚本日志显示 gs_basebackup 命令执行失败，退出码为 1。

**观察到的现象**: OB-050

### 排查过程 [T+5m]

登录主库，检查备份失败时的数据库状态。首先检查备份目标路径空间和权限，均正常。然后查询备份期间数据库中的活动会话和锁等待情况。

**观察到的现象**: OB-052, OB-010

**执行的命令**:

```sql
df -h /backup/gaussdb_data
```

```sql
gsql -d postgres -c "SELECT pid, usename, application_name, state, query_start, query FROM pg_stat_activity WHERE state != 'idle' ORDER BY query_start;"
```

```sql
gsql -d postgres -c "SELECT locktype, database, relation::regclass, pid, mode, granted, fastpath FROM pg_locks WHERE NOT granted ORDER BY pid;"
```

```sql
gsql -d postgres -c "SELECT pg_blocking_pids(pid) AS blocking_pids, pid, usename, application_name, state, query FROM pg_stat_activity WHERE pid IN (SELECT unnest(pg_blocking_pids(pid)) FROM pg_stat_activity) OR pid IN (SELECT pid FROM pg_locks WHERE NOT granted);"
```

**关键发现**: 发现一个来自应用服务器的会话（pid 12345）正在执行一个未提交的 DELETE FROM large_audit_table WHERE created_time < now() - interval '90 days' 语句，已运行超过2小时。另一个会话（pid 67890，gs_basebackup进程）的状态为 'active'，但其查询字段显示为空，且它在 pg_locks 视图中显示正在等待 AccessShareLock（granted=false）。阻塞它的正是 pid 12345 的会话。

**考虑的假设**: E2-RC-01, E2-RC-03, E2-RC-02
**排除的假设**: E2-RC-01（备份目标路径磁盘空间不足）：df 命令显示备份路径有充足空间。, E2-RC-03（备份工具配置错误）：使用相同配置的手动备份命令在问题会话结束后能成功执行，排除配置问题。

### 根因确认 [T+25m]

确认根因为长事务阻塞了备份进程获取一致性快照所需的锁。

**确认根因**: E2-RC-02
**证据**: 1. pg_stat_activity 显示长事务 pid 12345 已运行超2小时且未提交。2. pg_locks 视图明确显示备份进程 pid 67890 在等待 AccessShareLock，且被 pid 12345 阻塞。3. 备份脚本日志中，在失败前有长时间的等待无输出，与锁等待现象吻合。4. 在协调应用方终止长事务后，立即重试备份成功。

### 修复措施

解决长事务并优化备份策略。

**修复操作**:

- 1. 联系应用负责人，确认长事务可中断后，使用 `SELECT pg_terminate_backend(12345);` 终止阻塞会话。
- 2. 优化批量清理脚本，将其拆分为小批量事务执行，并设置合理的 statement_timeout。
- 3. 在备份脚本中增加预检查逻辑，使用 `gsql -c \"SELECT count(*) FROM pg_stat_activity WHERE state IN ('active', 'idle in transaction') AND xact_start < now() - interval '10 minutes';\"` 检查是否存在长事务，若存在则告警并延迟备份。
- 4. 考虑在业务低峰期执行备份，并评估使用 `gs_basebackup` 的 `--no-sync` 或调整锁超时参数（需评估一致性风险）。
