# 存储过程死循环引发应用死锁告警

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `B2-RC-04_EP-LCK_L1` |
| 生成模式 | direct |
| 根因 | B2-RC-04 — 函数/存储过程内部死循环 |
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
| B2-RC-04 | RC | 函数/存储过程内部死循环 | root_cause |
| OB-005 | OB | 语句长时间running无进展 | intermediate |
| OB-011 | OB | 死锁日志出现 | surface |

### 因果边

- **B2-RC-04** → **OB-005**: 一个包含逻辑错误的存储过程在执行时进入死循环，导致其对应的数据库会话（backend）持续占用CPU和内存资源，SQL语句状态长期处于‘active’且无任何进展。
- **OB-005** → **OB-011**: 该陷入死循环的会话持有了某些表或行的锁。其他并发事务尝试更新被其锁定的数据时，会进入锁等待。由于死循环会话永不提交或回滚，锁等待最终超时（lock_timeout），触发死锁检测机制，数据库在日志中记录死锁信息并回滚其中一个等待事务。

## 诊断过程

### 告警触发 [T+0m]

监控系统告警，显示应用日志中出现大量数据库死锁错误（Deadlock detected）。同时，数据库的pg_log目录下死锁日志条目激增。

**观察到的现象**: OB-011

### 排查过程 [T+5m]

DBA登录主库，首先检查当前活动会话和锁等待情况。

**观察到的现象**: OB-005, OB-010

**执行的命令**:

```sql
gsql -d postgres -c "SELECT pid, usename, application_name, state, query, query_start FROM pg_stat_activity WHERE state = 'active' ORDER BY query_start;"
```

```sql
gsql -d postgres -c "SELECT locktype, database, relation::regclass, pid, mode, granted, fastpath FROM pg_locks WHERE NOT granted ORDER BY pid;"
```

```sql
gsql -d postgres -c "SELECT waiting_pid, waiting_query, blocking_pid, blocking_query FROM dbe_perf.waiting_views WHERE waiting_pid IS NOT NULL;"
```

**关键发现**: 发现一个特定的会话（pid=7890）状态为‘active’，其执行的SQL是一个存储过程调用 `CALL proc_batch_calculate()`，开始时间已超过30分钟。多个其他会话（pid=7891, 7892...）正在等待 `AccessExclusiveLock` 或 `RowExclusiveLock`，且阻塞者均为pid=7890。被阻塞的查询都是对同一组业务表的UPDATE操作。

**考虑的假设**: B2-RC-01, B3-RC-01
**排除的假设**: B2-RC-01（等待行锁被其他事务阻塞）：虽然现象是锁等待，但根本阻塞源（pid=7890）并非普通的‘长事务’，而是一个长时间运行无进展的语句，不符合典型的行锁竞争场景。, B3-RC-01（长事务未及时提交持锁）：检查了所有事务的xact_start时间，pid=7890所在事务并非异常早开始，而是其语句执行时间异常长。重点转向分析该语句本身为何‘卡住’。

### 根因确认 [T+25m]

为了分析pid=7890会话卡住的原因，DBA尝试获取其更详细的状态并分析存储过程逻辑。

**确认根因**: B2-RC-04
**证据**: 1. 使用 `top -Hp <gaussdb_pid>` 观察线程级CPU，发现对应7890会话的backend线程CPU使用率持续接近100%，表明它在进行密集计算而非等待I/O或锁。
2. 连接数据库查询该存储过程的定义：`gsql -d mydb -c "\sf proc_batch_calculate"`。
3. 检查发现存储过程中包含一个基于游标的循环处理逻辑，但循环退出条件存在边界错误：`WHILE v_counter > 0 LOOP ... v_counter := v_counter - 1; ... END LOOP;`，而 `v_counter` 的初始值可能为负数，导致循环条件永真，进入死循环。应用日志也证实，在死锁发生前，该存储过程被调用时传入了一个异常的负值参数。

### 修复措施

终止故障会话并修复存储过程逻辑。

**修复操作**:

- 在确认可以中断后，使用 `SELECT pg_terminate_backend(7890);` 终止陷入死循环的会话，立即释放其持有的所有锁。
- 应用层面的死锁告警随即消失。
- 联系开发团队修复存储过程 `proc_batch_calculate` 的边界检查逻辑，确保循环变量初始值为正数，并增加参数校验。
- 建议对类似批处理存储过程增加执行超时控制，例如在过程内部使用 `statement_timeout` 或应用层设置超时。
