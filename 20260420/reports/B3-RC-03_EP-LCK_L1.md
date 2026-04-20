# 并发转账业务因锁顺序不一致触发死锁导致应用报错

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `B3-RC-03_EP-LCK_L1` |
| 生成模式 | direct |
| 根因 | B3-RC-03 — 锁获取顺序不一致致死锁 |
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
  - `deadlock_timeout` = `1s`
  - `lock_timeout` = `0`
  - `max_connections` = `1000`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| B3-RC-03 | RC | 锁获取顺序不一致致死锁 | root_cause |
| OB-010 | OB | 锁等待出现 | intermediate |
| OB-011 | OB | 死锁日志出现 | surface |

### 因果边

- **B3-RC-03** → **OB-010**: 应用并发执行两个事务，事务A先锁表T1再锁表T2，事务B先锁表T2再锁表T1。当它们并发执行时，会互相持有对方需要的锁，形成循环等待，导致锁等待出现。
- **OB-010** → **OB-011**: 当数据库检测到多个会话（事务）之间存在循环等待锁资源的情况，且等待时间超过死锁检测间隔（deadlock_timeout）后，会主动选择一个事务作为牺牲品（victim）进行回滚，以打破死锁，并在日志中记录死锁详细信息。

## 诊断过程

### 告警触发 [T+0m]

应用监控告警显示，多个用户在进行转账操作时频繁出现“ERROR: deadlock detected”数据库错误，导致业务失败。同时，DBA在巡检时发现数据库日志（$GAUSSLOG/pg_log/dn_*/postgresql-*.log）中出现大量死锁记录。

**观察到的现象**: OB-011

### 排查过程 [T+5m]

DBA登录主库，首先检查当前锁等待情况，并分析死锁日志的具体内容。

**观察到的现象**: OB-010, OB-011

**执行的命令**:

```sql
gsql -d postgres -c "SELECT pid, locktype, relation::regclass, mode, granted, fastpath FROM pg_locks WHERE NOT granted;"
```

```sql
gsql -d postgres -c "SELECT pid, state, query FROM pg_stat_activity WHERE state = 'active' AND pid IN (SELECT pid FROM pg_locks WHERE NOT granted);"
```

```sql
tail -n 50 $GAUSSLOG/pg_log/dn_6001/postgresql-2024-12-12_10*.log | grep -A 20 -B 5 'deadlock detected'
```

**关键发现**: 1. 查询显示存在多个会话处于锁等待状态（`granted = f`），等待的锁模式为`RowShareLock`和`RowExclusiveLock`。2. 活跃会话的查询均为涉及`accounts`表的UPDATE语句。3. 死锁日志详细显示：进程 12345 在等待事务 6789 在关系 16384 (`accounts`) 上的行锁；同时，进程 23456 在等待事务 7890 在关系 16384 (`accounts`) 上的行锁，而事务 7890 又在等待事务 6789。日志末尾提示“Process 12345 waits for ShareLock on transaction 6789; blocked by process 23456.”，清晰地画出了循环等待的依赖图。

**考虑的假设**: B3-RC-01, B3-RC-03
**排除的假设**: B3-RC-01: 检查`pg_stat_activity`中`xact_start`时间，未发现异常长的未提交事务。锁等待是由几乎同时发生的短事务引起的，而非长事务持锁不释放。

### 根因确认 [T+15m]

结合死锁日志和应用代码分析，确认根因。

**确认根因**: B3-RC-03
**证据**: 1. 分析死锁日志中的等待图，确认是进程12345和进程23456之间形成了`T1->T2`和`T2->T1`的循环等待。2. 与开发人员核对应用逻辑，发现转账业务的一个函数中，为了更新转出账户和转入账户的余额，执行了两条UPDATE语句。该函数被并发调用时，如果两个事务操作的是交叉的账户（A转B，B转A），且应用层没有规定锁获取顺序，那么事务1可能先锁账户A，事务2先锁账户B，随即互相等待对方持有的锁，触发死锁。这正是锁获取顺序不一致的典型场景。

### 修复措施

修复应用逻辑，强制规定锁获取顺序，并考虑业务层重试机制。

**修复操作**:

- 1. 修改应用代码，在更新`accounts`表时，强制按照账户ID（或任何稳定的排序键）的升序/降序来执行UPDATE操作，确保所有并发事务都以相同的顺序请求行锁，破坏循环等待条件。
- 2. 在应用层对因死锁失败的事务添加指数退避重试逻辑。
- 3. 建议开发在后续设计中，对类似需要多行更新的业务，评估使用`SELECT ... FOR UPDATE`预先锁定所有需要的行，或使用更粗粒度的锁（如应用层队列）来避免并发冲突。
