# 备份进程因长事务阻塞触发死锁告警

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `E2-RC-02_EP-LCK_L1` |
| 生成模式 | direct |
| 根因 | E2-RC-02 — 备份期间长事务阻塞备份进程 |
| 表象入口 | OB-011 — 死锁日志出现 |
| 入口组 | EP-LCK |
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
  - `lock_timeout` = `1min`
  - `deadlock_timeout` = `1s`
  - `max_connections` = `1000`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| E2-RC-02 | RC | 备份期间长事务阻塞备份进程 | root_cause |
| OB-052 | OB | 备份进程长时间等待AccessShareLock | intermediate |
| OB-011 | OB | 死锁日志出现 | surface |

### 因果边

- **E2-RC-02** → **OB-052**: gs_basebackup备份进程启动时，需要获取数据库级别的AccessShareLock以确保备份一致性。此时，一个未提交的长事务（例如，一个长时间运行的批量数据处理事务）正持有其他锁（如RowExclusiveLock）。备份进程尝试获取AccessShareLock时，会等待长事务释放其持有的锁，导致备份进程长时间等待。
- **OB-052** → **OB-011**: 备份进程（pid_A）因等待AccessShareLock而被长事务（pid_B）阻塞。与此同时，应用发起的另一个常规DML事务（pid_C）需要更新长事务（pid_B）正在访问的某一行，因此等待pid_B持有的行锁。若pid_B随后也需要访问pid_C已锁定的资源（例如，由于事务内的复杂逻辑或应用代码缺陷），则pid_B与pid_C之间形成死锁。数据库检测到死锁后，选择中止其中一个事务（通常是pid_C），并在日志中记录死锁信息。

## 诊断过程

### 告警触发 [T+0m]

DBA收到监控系统告警，提示数据库主节点日志中出现死锁记录。同时，应用团队反馈部分业务操作偶发性失败，报错信息包含'deadlock detected'。

**观察到的现象**: OB-011

### 排查过程 [T+5m]

DBA登录主节点，首先检查近期的数据库日志，确认死锁发生。随后查询当前锁等待和活动会话信息，以定位相关进程。

**观察到的现象**: OB-052, OB-013

**执行的命令**:

```sql
gsql -d postgres -c "SELECT * FROM dbe_perf.wait_events WHERE wait_event = 'lock' ORDER BY wait_time DESC LIMIT 10;"
```

```sql
gsql -d postgres -c "SELECT pid, state, query, xact_start, now()-xact_start AS duration FROM pg_stat_activity WHERE state NOT LIKE 'idle' ORDER BY duration DESC;"
```

```sql
gsql -d postgres -c "SELECT locktype, database, relation, pid, mode, granted FROM pg_locks WHERE NOT granted ORDER BY pid;"
```

**关键发现**: 1. 日志确认存在死锁，涉及三个进程pid_B, pid_C, pid_A。2. 查询发现一个pid_B的会话，其事务已持续运行超过2小时（xact_start很早）。3. 锁视图显示进程pid_A（经查为gs_basebackup进程）正在等待`AccessShareLock`，且未获授权（granted=false）。进程pid_B持有大量行锁。

**考虑的假设**: B3-RC-01, B2-RC-01
**排除的假设**: B3-RC-01 (长事务未及时提交持锁)：该假设部分正确，长事务pid_B确实是锁争抢的源头，但未能解释为何死锁会涉及备份进程pid_A。, B2-RC-01 (等待行锁被其他事务阻塞)：该假设可以解释pid_C等待pid_B，但同样无法解释pid_A的参与。需要进一步探究pid_A的身份和等待的锁。

### 根因确认 [T+20m]

DBA通过进程信息和备份任务记录，确认pid_A为手动发起的gs_basebackup进程。结合锁等待信息，构建出完整的死锁链条。

**确认根因**: E2-RC-02
**证据**: 1. 执行 `ps aux | grep pid_A` 确认pid_A为 `gs_basebackup -D /backup/... -h localhost -p 15400` 进程。2. 死锁日志详细图显示：pid_A等待`AccessShareLock`，被pid_B阻塞。pid_C等待pid_B持有的行锁。pid_B在后续操作中等待pid_C已持有的锁，形成环。3. 长事务pid_B的查询为一个复杂的批量UPDATE，在备份开始时已运行1.5小时且未提交。根本原因是备份操作（需要AccessShareLock）与这个未规划好的长事务发生冲突，并间接引发了应用事务间的死锁。

### 修复措施

1. 立即与开发人员协调，评估后终止长事务pid_B（使用 `SELECT pg_terminate_backend(pid_B);`）。2. 备份进程pid_A在pid_B终止后成功获取锁并继续完成备份。3. 优化批量处理脚本，将其拆分为小批次事务提交，避免产生长时间持有锁的事务。4. 建立备份窗口规范，要求在备份前检查并确保无长事务运行（可通过查询 `pg_stat_activity` 的 `xact_start`）。

**修复操作**:

- 使用 gsql 执行 pg_terminate_backend 终止阻塞备份的长事务。
- 监控备份进程直至完成。
- 修改应用批处理逻辑，引入分页提交机制。
- 将长事务检查加入备份前置检查脚本。
