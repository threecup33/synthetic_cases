# 并发更新顺序不当引发死锁，导致线程池队列积压

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `B3-RC-03_EP-THR_L3` |
| 生成模式 | direct |
| 根因 | B3-RC-03 — 锁获取顺序不一致致死锁 |
| 表象入口 | OB-014 — 线程池队列积压 |
| 入口组 | EP-THR |
| 复杂度等级 | L2 (score=7) |
| 链路深度 | 4 |
| 涉及 OB 数 | 5 |
| 误导假设数 | 1 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 主备
- 节点数: 3
- 数据库版本: openGauss 5.0.0
- 关键配置:
  - `max_connections` = `800`
  - `lock_timeout` = `30s`
  - `deadlock_timeout` = `1s`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| B3-RC-03 | RC | 锁获取顺序不一致致死锁 | root_cause |
| OB-011 | OB | 死锁日志出现 | intermediate |
| OB-012 | OB | 锁等待时间超过lock_timeout | intermediate |
| OB-005 | OB | 语句长时间running无进展 | intermediate |
| OB-015 | OB | 活跃线程数达到配置上限 | intermediate |
| OB-014 | OB | 线程池队列积压 | surface |

### 因果边

- **B3-RC-03** → **OB-011**: 应用并发更新两个表时，事务A先锁表T1再锁表T2，事务B先锁表T2再锁表T1，形成循环等待，触发数据库死锁检测并记录死锁日志。
- **OB-011** → **OB-012**: 死锁检测器检测到死锁后，会强制终止其中一个事务以解除死锁。被终止的事务回滚，其持有的锁释放。等待该锁的其他事务在获得锁之前，其等待时间可能已超过配置的lock_timeout参数，导致锁等待超时。
- **OB-012** → **OB-005**: 锁等待超时后，相关查询语句被取消，但新的并发请求仍在持续发起。由于锁竞争和超时回滚，大量查询处于长时间运行但无法完成的状态，在pg_stat_activity中显示为'active'且持续时间长。
- **OB-005** → **OB-015**: 大量长时间运行且无法完成的查询持续占用数据库工作线程（backend process），导致活跃线程数迅速达到max_connections配置的上限，线程池资源被耗尽。
- **OB-015** → **OB-014**: 当活跃线程数达到上限后，新的客户端连接请求无法立即分配到工作线程，只能进入等待队列，导致线程池队列出现积压，应用端出现连接延迟或超时告警。

## 误导假设

### 假设 1: B3-RC-01 — 长事务未及时提交持锁

- 支持该假设的 OB: OB-005, OB-012
- 排除证据: 通过查询`dbe_perf.wait_events`和`pg_stat_activity`，发现大量阻塞的会话并非等待某个固定的、长时间持有锁的事务，而是呈现出多个会话相互等待的网状结构。同时，检查`pg_stat_activity`中`xact_start`时间，未发现存在远超正常业务周期的超长事务。排除了单一长事务持锁导致大规模阻塞的可能性。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发告警，显示数据库连接池队列积压，大量应用请求超时，报错“连接被拒绝”或“获取连接超时”。登录数据库主节点，使用`gsql`连接后，发现执行简单查询也响应缓慢。

**观察到的现象**: OB-014

### 排查过程 [T+5m]

首先检查数据库负载和连接状态。
1. 使用`gsql`连接后，查询`pg_stat_activity`，发现大量会话状态为'active'，但`state_change`时间很久没有更新。
2. 检查系统资源，发现CPU使用率正常，但活跃连接数接近上限。
3. 初步怀疑是锁竞争导致。

**观察到的现象**: OB-005, OB-015

**执行的命令**:

```sql
gsql -d postgres -c "SELECT count(*), state FROM pg_stat_activity GROUP BY state;"
```

```sql
gsql -d postgres -c "SELECT count(*) FROM pg_stat_activity WHERE state = 'active';"
```

```sql
top -n 1 -b | grep -E '(gaussdb|postgres)'
```

**关键发现**: 发现超过600个会话状态为'active'，且很多会话的`query_start`时间在几分钟前，但查询并未完成。活跃会话数接近max_connections(800)。CPU使用率约70%，未饱和。

**考虑的假设**: B3-RC-01

### 排查过程 [T+12m]

深入排查锁等待情况。
1. 查询当前锁等待链，试图找出阻塞源头。
2. 检查是否有长事务。
3. 检查数据库日志，寻找相关错误信息。

**观察到的现象**: OB-011, OB-012

**执行的命令**:

```sql
gsql -d postgres -c "SELECT pid, locktype, relation::regclass, mode, granted, fastpath FROM pg_locks WHERE NOT granted ORDER BY pid;"
```

```sql
gsql -d postgres -c "SELECT pid, query, xact_start, now() - xact_start AS xact_duration FROM pg_stat_activity WHERE state = 'active' ORDER BY xact_start;"
```

```sql
tail -n 100 /var/log/gaussdb/pg_log/postgresql-*.log | grep -E '(deadlock|timeout|ERROR)'
```

**关键发现**: 1. 锁等待查询显示多个会话在等待`relation`锁（表锁），且涉及的表主要是`orders`和`inventory`。
2. 未发现事务持续时间异常长的会话（最长约2分钟，属于业务正常范围）。
3. 在数据库日志中发现了多条`deadlock detected`错误日志，以及`canceling statement due to lock timeout`的日志。日志指出死锁涉及对`orders`和`inventory`表的更新操作。

**考虑的假设**: B3-RC-01, B3-RC-03
**排除的假设**: B3-RC-01

### 根因确认 [T+25m]

结合日志和代码分析，确认根因。联系应用开发人员，获取了引发问题的业务代码片段。代码中在两个不同的服务接口里，都存在对`orders`和`inventory`表的更新，但更新顺序不一致：接口A先更新`orders`再更新`inventory`，接口B先更新`inventory`再更新`orders`。在高并发场景下，这两个接口同时被调用，极易形成循环等待，触发死锁。

**确认根因**: B3-RC-03
**证据**: 1. 数据库日志中明确的`deadlock detected`记录，详细描述了事务A和事务B互相等待对方持有的表锁。
2. 从应用日志中确认，在告警时间段内，接口A和接口B的调用量并发激增。
3. 复现：在测试环境模拟相同并发调用模式，可稳定复现死锁和线程池队列积压现象。

### 修复措施

修复措施分为临时缓解和根本解决。

**修复操作**:

- 临时措施：在数据库层面，对涉及的两个关键事务，使用`SELECT ... FOR UPDATE`或`LOCK TABLE`语句，强制规定统一的锁获取顺序（例如，总是先锁`orders`再锁`inventory`）。
- 根本解决：推动应用层修改代码，确保所有业务逻辑在更新`orders`和`inventory`表时，遵循相同的顺序（例如，按表名字母顺序或业务主次顺序加锁）。
- 优化：建议应用在重试因死锁失败的事务时，加入随机退避机制，避免同时重试加剧竞争。
