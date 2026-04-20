# 数据类型隐式转换引发高并发死锁

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `D3-RC-03_EP-LCK_L2` |
| 生成模式 | direct |
| 根因 | D3-RC-03 — 数据类型不匹配 |
| 表象入口 | OB-011 — 死锁日志出现 |
| 入口组 | EP-LCK |
| 复杂度等级 | L2 (score=5) |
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
  - `deadlock_timeout` = `1s`
  - `enable_nestloop` = `on`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| D3-RC-03 | RC | 数据类型不匹配 | root_cause |
| OB-010 | OB | 锁等待出现 | intermediate |
| OB-012 | OB | 锁等待时间超过lock_timeout | intermediate |
| OB-011 | OB | 死锁日志出现 | surface |

### 因果边

- **D3-RC-03** → **OB-010**: 应用层代码错误，在一次事务中，对同一张表的同一行数据，先后执行了基于字符串类型主键的UPDATE和基于整数类型主键的UPDATE。由于数据类型不匹配，优化器无法识别这是对同一行的操作，导致事务内部对同一行数据获取了两次行锁（ExclusiveLock）。当高并发场景下，多个事务以相同错误的顺序（先字符串后整数）操作时，每个事务都持有了第一个锁并等待第二个锁，形成循环等待。
- **OB-010** → **OB-012**: 多个事务因循环等待行锁而陷入僵持状态，每个事务都在等待被其他事务持有的锁。由于锁持有者本身也在等待，锁无法被释放，导致所有相关事务的锁等待时间持续累积，最终超过了数据库配置的 `lock_timeout`（例如默认的1分钟）。
- **OB-012** → **OB-011**: 当某个事务的锁等待时间超过 `lock_timeout` 后，GaussDB/openGauss的死锁检测机制会被触发。死锁检测器（deadlock detector）会遍历等待图，发现上述由数据类型不匹配引发的循环等待链，判定为死锁。随后，系统会选择其中一个事务作为牺牲者（victim）进行回滚，以打破死锁，并在 `pg_log` 中记录详细的死锁信息。

## 诊断过程

### 告警触发 [T+0m]

监控系统告警显示数据库主节点出现死锁。应用日志中频繁出现 `SQLSTATE 40P01` (deadlock detected) 错误，导致部分用户交易失败。

**观察到的现象**: OB-011

### 排查过程 [T+5m]

DBA登录主库，首先检查当前锁和等待情况。

**观察到的现象**: OB-010, OB-012, OB-011

**执行的命令**:

```sql
gsql -d postgres -c "SELECT pid, locktype, relation::regclass, mode, granted, fastpath FROM pg_locks WHERE NOT granted;"
```

```sql
gsql -d postgres -c "SELECT pid, state, query, wait_event_type, wait_event FROM pg_stat_activity WHERE wait_event_type = 'Lock';"
```

```sql
gsql -d postgres -c "\! tail -20 /gaussdb/data/db1/pg_log/postgresql-$(date +%Y-%m-%d).log | grep -A 10 -B 5 'deadlock'"
```

**关键发现**: 1. `pg_locks` 视图显示多个会话在等待 `relation` 模式的行锁。2. `pg_stat_activity` 显示多个会话状态为 `active`，等待事件为 `Lock`。3. 日志中死锁报告明确指出，事务T1持有对表 `orders` 中 `tid=123` 的行锁，并等待对 `tid=123` 的另一个行锁；事务T2持有对 `tid=123` 的行锁，并等待对 `tid=123` 的另一个行锁。但令人困惑的是，两个事务的SQL语句看似都是对 `orders` 表的单行更新，条件分别是 `id='123'` 和 `id=123`。

**考虑的假设**: B3-RC-03, B2-RC-01
**排除的假设**: B3-RC-03：死锁报告显示锁顺序是循环等待，但两个SQL的WHERE条件值看起来相同，不符合典型的‘不同顺序访问多行’的死锁模式。B2-RC-01：如果是简单的行锁等待，不会触发死锁检测和回滚，与现象不符。

### 根因确认 [T+25m]

深入分析死锁日志中的SQL语句和表结构。

**执行的命令**:

```sql
gsql -d postgres -c "\d+ orders"
```

```sql
gsql -d postgres -c "SELECT oid, typname FROM pg_type WHERE oid IN (SELECT atttypid FROM pg_attribute WHERE attrelid = 'orders'::regclass AND attname = 'id');"
```

```sql
gsql -d postgres -c "EXPLAIN (VERBOSE) UPDATE orders SET status='processed' WHERE id='123';"
```

```sql
gsql -d postgres -c "EXPLAIN (VERBOSE) UPDATE orders SET status='processed' WHERE id=123;"
```

**确认根因**: D3-RC-03
**证据**: 1. 表 `orders` 的主键 `id` 字段数据类型为 `integer`。2. 死锁涉及的两条SQL，一条使用 `WHERE id='123'`（字符串），另一条使用 `WHERE id=123`（整数）。3. 对两条SQL分别执行 `EXPLAIN`，发现其执行计划中的 `Filter` 条件分别为 `(id = 123)` 和 `(id = '123'::integer)`，说明优化器对字符串 `'123'` 进行了隐式类型转换。关键在于，在同一个事务中，如果先后执行 `UPDATE ... WHERE id='123'` 和 `UPDATE ... WHERE id=123`，由于隐式转换发生在优化阶段，数据库会认为这是对同一行（id=123）的两次独立的锁定操作。在高并发下，事务A锁定了`id='123'`对应的行（即id=123），事务B锁定了`id=123`对应的行（也是id=123），然后它们互相等待对方释放该行的锁，形成死锁。根本原因是应用代码在同一事务中混用了字符串和整数类型作为查询条件，导致数据库无法优化锁行为。

### 修复措施

修复应用层代码，统一查询条件的数据类型，并优化事务逻辑。

**修复操作**:

- 1. 紧急联系开发团队，定位并修改产生死锁的应用程序代码段，确保对 `orders.id` 字段的查询条件统一使用 `integer` 类型。
- 2. 建议在应用层增加参数类型检查，避免隐式类型转换。
- 3. 考虑对相关表在开发测试环境进行并发压力测试，验证修复效果。
- 4. 作为长期预防，在数据库设计评审中强调应用层数据类型与数据库字段类型严格一致的重要性。
