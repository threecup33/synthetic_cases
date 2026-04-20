# gs_basebackup 备份因长事务阻塞触发死锁告警

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `E2-RC-02_EP-LCK_L2` |
| 生成模式 | direct |
| 根因 | E2-RC-02 — 备份期间长事务阻塞备份进程 |
| 表象入口 | OB-011 — 死锁日志出现 |
| 入口组 | EP-LCK |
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
  - `lock_timeout` = `1min`
  - `statement_timeout` = `0`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| E2-RC-02 | RC | 备份期间长事务阻塞备份进程 | root_cause |
| OB-052 | OB | 备份进程长时间等待AccessShareLock | intermediate |
| OB-010 | OB | 锁等待出现 | intermediate |
| OB-011 | OB | 死锁日志出现 | surface |

### 因果边

- **E2-RC-02** → **OB-052**: gs_basebackup 备份进程启动后，需要获取数据库的 AccessShareLock 以确保备份一致性。此时，一个未提交的长事务（例如，一个未提交的批量数据导入）已经持有了其他锁（如 RowExclusiveLock），并正在等待获取 AccessExclusiveLock 以执行 DDL。备份进程的 AccessShareLock 请求被该长事务阻塞，形成锁等待。
- **OB-052** → **OB-010**: 备份进程长时间等待 AccessShareLock 无法获取，在 pg_stat_activity 视图中表现为 `wait_event_type` 为 `Lock` 的等待事件。同时，其他需要访问相同或相关对象的查询也可能被这个锁等待链阻塞，导致系统中出现多个锁等待会话。
- **OB-010** → **OB-011**: 锁等待链形成后，如果应用层有并发事务尝试以不同的顺序获取相同的锁资源（例如，事务A持有表T1的锁并等待表T2的锁，而事务B持有表T2的锁并等待表T1的锁），就会与现有的锁等待链（包含备份进程和长事务）相互作用，触发 GaussDB 的死锁检测机制，从而在 pg_log 中生成死锁日志。

## 诊断过程

### 告警触发 [T+0m]

监控系统告警显示数据库主节点 pg_log 中出现死锁日志（FATAL: deadlock detected）。同时，应用日志反馈部分业务查询超时。

**观察到的现象**: OB-011

### 排查过程 [T+5m]

DBA 登录主节点，首先检查当前活动会话和锁等待情况。

**观察到的现象**: OB-010, OB-052

**执行的命令**:

```sql
gsql -d postgres -c "SELECT pid, usename, application_name, state, query, wait_event_type, wait_event FROM pg_stat_activity WHERE state != 'idle' ORDER BY pid;"
```

```sql
gsql -d postgres -c "SELECT locktype, database, relation::regclass, pid, mode, granted, fastpath FROM pg_locks WHERE pid IN (SELECT pid FROM pg_stat_activity WHERE state != 'idle') ORDER BY pid;"
```

```sql
tail -n 50 /gaussdb/data/db1/pg_log/postgresql-2024-*.log | grep -A 10 -B 5 'deadlock detected'
```

**关键发现**: 1. 发现一个 `gs_basebackup` 进程（pid 3345）状态为 `active`，等待事件为 `Lock`。2. 另一个应用会话（pid 2210）持有一个表的 RowExclusiveLock，并正在等待 AccessExclusiveLock。3. `gs_basebackup` 进程正在等待 AccessShareLock。4. 死锁日志详细显示，死锁涉及四个进程：pid 2210（长事务）、pid 3345（备份进程）、以及另外两个应用进程 pid 4411 和 pid 4412。死锁环的关键是 pid 2210 阻塞了 pid 3345。

**考虑的假设**: B3-RC-01, B2-RC-01, E2-RC-02
**排除的假设**: B3-RC-01 (长事务未及时提交持锁)：虽然存在长事务，但直接根因是备份进程被其阻塞，属于备份失败场景。B2-RC-01 (等待行锁被其他事务阻塞)：锁类型为表级锁，非行锁。

### 根因确认 [T+15m]

进一步分析锁等待链的源头和备份进程的状态。

**确认根因**: E2-RC-02
**证据**: 1. 查询 pid 2210 的会话详情，发现其执行了一个大规模 `INSERT INTO ... SELECT` 语句，已运行超过2小时且未提交。2. 查询备份日志 `/var/log/gaussdb/gs_basebackup-*.log`，发现备份开始时间正好在长事务启动之后。日志显示备份进程在获取全局锁时超时（`lock_timeout` 设置为1分钟），但进程并未退出，而是持续重试，这导致了长时间的锁等待。3. 综合锁等待图分析，确认锁等待链为：长事务(pid 2210, 持有RowExclusiveLock，等待AccessExclusiveLock) -> 阻塞 -> 备份进程(pid 3345, 等待AccessShareLock)。这个持久的锁等待是后续并发应用事务触发死锁的先决条件。

### 修复措施

终止阻塞源头——长事务，并重新安排备份。

**修复操作**:

- 1. 与业务方确认后，使用 `SELECT pg_terminate_backend(2210);` 终止长事务会话。
- 2. 监控确认锁等待链消失，`gs_basebackup` 进程成功获取锁并继续备份。
- 3. 为避免再次发生，制定策略：在发起 `gs_basebackup` 前，先检查 `pg_stat_activity` 中是否存在运行时间过长的未提交事务。
- 4. 建议业务将大批量操作改为分批提交，并设置合理的 `statement_timeout`。
