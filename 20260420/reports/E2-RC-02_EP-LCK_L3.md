# 长事务阻塞gs_basebackup致备份失败并触发死锁日志

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `E2-RC-02_EP-LCK_L3` |
| 生成模式 | direct |
| 根因 | E2-RC-02 — 备份期间长事务阻塞备份进程 |
| 表象入口 | OB-011 — 死锁日志出现 |
| 入口组 | EP-LCK |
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
  - `lock_timeout` = `5min`
  - `statement_timeout` = `0`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| E2-RC-02 | RC | 备份期间长事务阻塞备份进程 | root_cause |
| OB-013 | OB | 事务平均持续时间异常长 | intermediate |
| OB-010 | OB | 锁等待出现 | intermediate |
| OB-052 | OB | 备份进程长时间等待AccessShareLock | intermediate |
| OB-050 | OB | 备份进程退出码非0 | intermediate |
| OB-011 | OB | 死锁日志出现 | surface |

### 因果边

- **E2-RC-02** → **OB-013**: 应用层一个批量数据处理事务未提交，长时间持有锁并持续写入数据，导致事务持续时间远超正常水平。
- **OB-013** → **OB-010**: 长事务持有的锁（如AccessExclusiveLock）阻塞了其他并发DML操作，导致这些操作在pg_stat_activity中显示为等待状态。
- **OB-010** → **OB-052**: gs_basebackup备份进程启动后，需要获取数据库级的AccessShareLock以获取一致性快照。该锁请求被长事务持有的其他锁（如AccessExclusiveLock）阻塞，导致备份进程长时间等待。
- **OB-052** → **OB-050**: 备份进程在等待锁超时（lock_timeout）后，未能成功获取所需锁，备份任务失败并返回非0的退出码。
- **OB-050** → **OB-011**: 备份进程失败后，运维脚本尝试重试备份。重试的备份进程与仍在运行的长事务（或由长事务阻塞的其他事务）之间，因锁获取顺序问题，触发了数据库死锁检测机制，在pg_log中生成死锁日志。

## 误导假设

### 假设 1: E2-RC-01 — 备份目标路径磁盘空间不足

- 支持该假设的 OB: OB-024, OB-050
- 排除证据: 通过 `df -h` 命令检查备份目标挂载点，发现剩余空间超过500GB，远大于数据库总大小。同时，检查备份日志未发现‘No space left on device’类错误，初步生成的备份文件（如.base）大小正常，非0字节，排除了空间不足导致备份进程异常退出的可能。

## 诊断过程

### 告警触发 [T+0m]

监控系统告警显示数据库主节点pg_log目录下出现死锁日志。同时，夜间定时物理备份任务失败告警触发。

**观察到的现象**: OB-011, OB-050

### 排查过程 [T+10m]

登录主节点，首先检查死锁日志内容，发现涉及一个`gs_basebackup`进程与某个应用事务的锁等待关系。随后检查备份任务日志，确认`gs_basebackup`进程因超时退出，返回码为1。初步怀疑是备份环境问题。

**观察到的现象**: OB-011, OB-050, OB-024

**执行的命令**:

```sql
tail -100 /gaussdb/data/db1/pg_log/postgresql-2024-*.log | grep -A 20 -B 5 'deadlock'
```

```sql
cat /var/log/backup/gs_basebackup.log
```

```sql
df -h /backup
```

**关键发现**: 1. 死锁日志显示`gs_basebackup`进程在等待`AccessShareLock`，被一个事务ID为`12345`的事务阻塞。2. `gs_basebackup.log`显示进程在启动约5分钟后报错退出，错误信息提及超时。3. 备份目标路径`/backup`剩余空间充足。

**考虑的假设**: E2-RC-01, E2-RC-02, E2-RC-03
**排除的假设**: E2-RC-01：备份路径空间充足，见上述`df`命令结果。, E2-RC-03：备份命令参数和路径经检查与以往成功记录一致，权限正常。

### 根因确认 [T+25m]

聚焦于死锁日志中提及的阻塞事务ID(12345)。查询该事务和锁等待情况，发现一个运行时间极长的事务。该事务在备份开始前就已启动，并持有表级锁。

**执行的命令**:

```sql
gsql -d postgres -c "SELECT pid, query_start, state, query FROM dbe_perf.session WHERE xid = 12345;"
```

```sql
gsql -d postgres -c "SELECT relation::regclass, locktype, mode, granted, pid FROM pg_locks WHERE pid IN (SELECT pid FROM pg_stat_activity WHERE xid = 12345) AND mode LIKE '%Exclusive%';"
```

```sql
gsql -d postgres -c "SELECT now() - xact_start AS duration, * FROM pg_stat_activity WHERE state <> 'idle' AND backend_type <> 'parallel worker' ORDER BY duration DESC LIMIT 5;"
```

**确认根因**: E2-RC-02
**证据**: 1. 事务ID 12345对应一个应用发起的`UPDATE`批量作业，已持续运行超过2小时（`OB-013`），且持有`AccessExclusiveLock`。2. `gs_basebackup`启动时需要获取全局的`AccessShareLock`，该锁与长事务持有的`AccessExclusiveLock`冲突，导致备份进程被阻塞（`OB-052`）直至超时失败（`OB-050`）。3. 备份失败后重试，新备份进程与原有锁等待链条形成环状依赖，触发死锁检测（`OB-011`）。

### 修复措施

1. 与应用方确认后，终止了长事务（pid）。2. 优化应用批处理逻辑，将其拆分为小批次并及时提交。3. 在备份窗口开始前，通过监控检查是否有长运行事务，并考虑在备份命令中调整`-T`（lock-timeout）参数（需评估一致性风险）。

**修复操作**:

- SELECT pg_terminate_backend(pid_of_long_transaction);
- 协调应用侧修改批处理程序，增加分批提交逻辑。
- 在备份脚本中增加预检查：`gsql -c \"SELECT count(*) FROM pg_stat_activity WHERE state IN ('active', 'idle in transaction') AND now() - xact_start > interval '10 minutes';\"`
