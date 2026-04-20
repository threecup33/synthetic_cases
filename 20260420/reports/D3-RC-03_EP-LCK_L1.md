# 隐式类型转换引发全表扫描加锁，最终导致死锁

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `D3-RC-03_EP-LCK_L1` |
| 生成模式 | direct |
| 根因 | D3-RC-03 — 数据类型不匹配 |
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

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| D3-RC-03 | RC | 数据类型不匹配 | root_cause |
| OB-010 | OB | 锁等待出现 | intermediate |
| OB-011 | OB | 死锁日志出现 | surface |

### 因果边

- **D3-RC-03** → **OB-010**: 应用层因数据类型不匹配，在UPDATE语句的WHERE子句中错误地将字符串与数值列比较，触发了隐式类型转换。该转换导致GaussDB优化器无法使用索引，转而执行全表扫描，对大量行加锁，阻塞了其他并发事务对相同表的更新操作。
- **OB-010** → **OB-011**: 两个被阻塞的并发事务，在等待对方持有的行锁时，由于锁获取顺序不一致（事务A锁定了行R1，等待行R2；事务B锁定了行R2，等待行R1），形成了循环等待，最终被GaussDB的死锁检测器侦测到并记录死锁日志。

## 诊断过程

### 告警触发 [T+0m]

应用日志中频繁出现数据库死锁错误，错误信息为“ERROR: deadlock detected”。应用监控显示，涉及特定业务模块的多个接口响应时间显著变慢或超时。

**观察到的现象**: OB-011

### 排查过程 [T+5m]

DBA登录主库，首先检查当前锁等待情况，发现大量会话在等待`AccessShareLock`和`RowExclusiveLock`。通过查询`dbe_perf.wait_events`和`pg_stat_activity`视图，定位到阻塞源头是几个长时间运行的UPDATE语句。

**观察到的现象**: OB-010, OB-005

**执行的命令**:

```sql
gsql -d postgres -c "SELECT pid, wait_event_type, wait_event, query FROM dbe_perf.wait_events WHERE wait_event_type = 'Lock';"
```

```sql
gsql -d postgres -c "SELECT pid, state, query, xact_start, now()-xact_start AS duration FROM pg_stat_activity WHERE state = 'active' AND query LIKE '%UPDATE%target_table%' ORDER BY xact_start;"
```

```sql
gsql -d postgres -c "SELECT locktype, relation::regclass, mode, granted, pid, fastpath FROM pg_locks WHERE relation = 'target_table'::regclass;"
```

**关键发现**: 发现多个会话的UPDATE语句执行时间超过1分钟，状态为`active`，且持有大量行锁。这些UPDATE语句的WHERE子句条件均为`WHERE user_id = '12345'`，而`user_id`列的数据类型为`integer`。

**考虑的假设**: B3-RC-01, B3-RC-04
**排除的假设**: B3-RC-01（长事务持锁）和B3-RC-04（大批量更新）被初步考虑，但进一步分析发现，这些UPDATE语句理论上只应更新单行（user_id是主键），不应持有大量行锁，因此怀疑执行计划异常。

### 根因确认 [T+15m]

DBA对其中一个阻塞会话的UPDATE语句执行`EXPLAIN`分析，发现执行计划为`Seq Scan`（全表扫描），而非预期的`Index Scan`。检查表结构确认`user_id`列上存在主键索引。进一步分析WHERE条件，发现应用传入的参数为字符串`'12345'`，而列类型为整型`integer`。GaussDB/PostgreSQL优化器在进行`integer = text`比较时，会进行隐式类型转换，这可能导致索引失效。

**确认根因**: D3-RC-03
**证据**: 1. 执行计划显示Seq Scan：`gsql -d postgres -c "EXPLAIN (VERBOSE, COSTS) UPDATE target_table SET status = 'new' WHERE user_id = '12345';"` 输出显示`Seq Scan on public.target_table`。
2. 显式使用正确类型后计划改变：`gsql -d postgres -c "EXPLAIN (VERBOSE, COSTS) UPDATE target_table SET status = 'new' WHERE user_id = 12345;"` 输出显示`Index Scan using target_table_pkey on public.target_table`。
3. 应用代码审查确认，Java应用使用PreparedStatement时，传入的`user_id`参数被错误地设置为String类型。

### 修复措施

修复应用层数据类型不匹配的问题，并优化数据库配置。

**修复操作**:

- 紧急措施：通过`SELECT pg_terminate_backend(pid);`终止几个持有锁的源头会话，解除死锁链，恢复业务。
- 根本解决：修复应用代码，确保传递给`user_id`（integer类型）参数的数据类型为整型（如Java中的Integer/Long）。
- 预防措施：在数据库层面，考虑对关键表启用`enable_seqscan = off`（需谨慎评估），或在应用层增加SQL审核，避免隐式类型转换。
