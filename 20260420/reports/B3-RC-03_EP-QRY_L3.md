# 订单与库存并发更新死锁导致查询大面积超时

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `B3-RC-03_EP-QRY_L3` |
| 生成模式 | direct |
| 根因 | B3-RC-03 — 锁获取顺序不一致致死锁 |
| 表象入口 | OB-004 — 查询响应时间异常升高 |
| 入口组 | EP-QRY |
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
  - `lock_timeout` = `3s`
  - `max_connections` = `500`
  - `thread_pool_workers` = `64`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| B3-RC-03 | RC | 锁获取顺序不一致致死锁 | root_cause |
| OB-011 | OB | 死锁日志出现 | intermediate |
| OB-012 | OB | 锁等待时间超过lock_timeout | intermediate |
| OB-014 | OB | 线程池队列积压 | intermediate |
| OB-005 | OB | 语句长时间running无进展 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | surface |

### 因果边

- **B3-RC-03** → **OB-011**: 两个并发事务以不同的顺序请求对相同两行（或对象）的排他锁（例如，事务A先锁行1再锁行2，事务B先锁行2再锁行1），形成循环等待，数据库检测到后主动中断其中一个事务并记录死锁日志。
- **OB-011** → **OB-012**: 死锁检测和日志记录本身是瞬间的，但死锁导致的事务回滚和重试，以及其他事务在等待被死锁事务持有的锁时，会经历锁等待。当这种等待时间超过数据库配置的 lock_timeout 参数时，就会触发超时。
- **OB-012** → **OB-014**: 大量查询因锁等待超时而失败或长时间等待，导致处理这些查询的数据库会话（线程）被长时间占用，无法释放回线程池。新的连接请求无法获取到空闲线程，开始在队列中积压。
- **OB-014** → **OB-005**: 线程池队列积压意味着新的查询请求需要排队等待可用线程。即使获得线程开始执行，也可能因为持续的锁竞争环境而再次进入等待状态，从外部看就是语句长时间处于‘running’状态但无实际进展。
- **OB-005** → **OB-004**: 大量语句长时间运行无进展，直接导致应用端感知的查询响应时间（从发送请求到收到结果）异常升高，触发应用超时告警和用户投诉。

## 误导假设

### 假设 1: B3-RC-01 — 长事务未及时提交持锁

- 支持该假设的 OB: OB-012, OB-005
- 排除证据: 通过 gsql 连接数据库，查询 `dbe_perf.wait_events` 和 `pg_stat_activity`，发现存在大量 `lock` 类型的等待事件。进一步查询 `pg_locks` 并与 `pg_stat_activity` 关联，虽然能看到锁等待链，但锁的持有者（blocking_pid）的事务年龄（`age(now(), query_start)`）并不长，大部分在秒级或分钟级，未发现持续数小时未提交的‘长事务’。同时，检查 `pg_stat_activity` 中状态为 ‘idle in transaction’ 的连接数也处于正常水平。这排除了单一长事务长期持有锁阻塞全场的可能性。

## 诊断过程

### 告警触发 [T+0m]

DBA收到监控告警和应用团队通知，核心交易库的查询平均响应时间从平时的50ms飙升至5秒以上，大量前端请求超时，用户投诉无法完成下单和支付。

**观察到的现象**: OB-004

### 排查过程 [T+5m]

DBA首先登录主库，检查系统负载和活动会话。

**观察到的现象**: OB-005, OB-012

**执行的命令**:

```sql
gsql -d postgres -c "SELECT count(*), state FROM pg_stat_activity WHERE pid <> pg_backend_pid() GROUP BY state;"
```

```sql
gsql -d postgres -c "SELECT * FROM dbe_perf.wait_events ORDER BY wait_count DESC LIMIT 5;"
```

```sql
gsql -d postgres -c "SELECT datname, usename, pid, state, query_start, now() - query_start AS duration, query FROM pg_stat_activity WHERE state = 'active' ORDER BY duration DESC LIMIT 10;"
```

**关键发现**: 发现大量活跃会话（state='active'）的执行时间（duration）远超正常值，且等待事件中 `Lock` 类型高居榜首。部分会话的查询显示为 `UPDATE inventory SET stock = stock - ? WHERE item_id = ?` 或 `UPDATE orders SET status = ? WHERE order_id = ?`。同时，通过 `cm_ctl query` 查看集群状态，主备复制正常，无节点异常。

**考虑的假设**: B3-RC-01, B3-RC-03
**排除的假设**: B3-RC-01 (排查过程见 red_herrings 部分)

### 根因确认 [T+15m]

在排除长事务持锁后，DBA怀疑是死锁。检查数据库日志（pg_log）寻找死锁记录。

**执行的命令**:

```sql
tail -n 1000 /gaussdb/data/db1/pg_log/postgresql-*.log | grep -A 10 -B 5 'deadlock detected'
```

```sql
gsql -d postgres -c "SELECT pid, locktype, relation::regclass, mode, granted, fastpath FROM pg_locks WHERE pid IN (SELECT pid FROM pg_stat_activity WHERE state = 'active') ORDER BY pid;"
```

**确认根因**: B3-RC-03
**证据**: 在数据库日志中频繁发现死锁报告。关键日志片段显示：`Process 12345 waits for ShareLock on transaction 67890; blocked by process 23456. Process 23456 waits for ShareLock on transaction 12345; blocked by process 12345.` 结合应用日志分析，发现业务逻辑中存在两个高频并发接口：接口A（创建订单）先更新订单表，再更新库存表；接口B（支付回调）先更新库存表（释放预占库存），再更新订单表状态。当两个事务并发处理同一笔订单涉及的相同商品时，就形成了‘订单表锁->库存表锁’与‘库存表锁->订单表锁’的循环等待，触发死锁。数据库死锁检测机制会中断其中一个事务（回滚），导致应用层重试，重试又可能再次陷入死锁，加之锁超时设置，最终引发雪崩效应。

### 修复措施

临时缓解与根本修复。

**修复操作**:

- 【临时】在业务低峰期，与开发团队确认后，临时调整涉及的核心事务，在应用层对‘订单ID’和‘商品ID’进行排序后再请求数据库锁（例如，统一按‘订单ID, 商品ID’升序排序），强制锁获取顺序一致，打破死锁条件。
- 【根本】推动开发团队重构相关业务逻辑，将两个接口对相同资源的更新顺序标准化。同时，评估将库存扣减改为使用`SELECT ... FOR UPDATE`提前锁定，或使用乐观锁（版本号）机制，减少锁持有范围和竞争。
- 优化数据库配置，针对此场景适当调整`deadlock_timeout`（默认1s），权衡死锁检测开销与响应速度。
