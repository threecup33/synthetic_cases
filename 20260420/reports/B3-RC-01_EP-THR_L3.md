# 长事务持锁导致线程池饱和与连接排队

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `B3-RC-01_EP-THR_L3` |
| 生成模式 | direct |
| 根因 | B3-RC-01 — 长事务未及时提交持锁 |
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
  - `max_connections` = `500`
  - `lock_timeout` = `1min`
  - `thread_pool_attr` = `'16,2,64'`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| B3-RC-01 | RC | 长事务未及时提交持锁 | root_cause |
| OB-013 | OB | 事务平均持续时间异常长 | intermediate |
| OB-010 | OB | 锁等待出现 | intermediate |
| OB-005 | OB | 语句长时间running无进展 | intermediate |
| OB-015 | OB | 活跃线程数达到配置上限 | intermediate |
| OB-014 | OB | 线程池队列积压 | surface |

### 因果边

- **B3-RC-01** → **OB-013**: 一个应用连接开启事务后，执行了复杂查询但未提交，导致该事务长时间持有锁并占用连接资源，拉高了事务平均持续时间。
- **OB-013** → **OB-010**: 长事务持有了对关键业务表（如订单表）的排他锁（ExclusiveLock），后续需要访问相同数据行的其他DML操作（如更新订单状态）被阻塞，进入锁等待状态。
- **OB-010** → **OB-005**: 被阻塞的DML操作在等待锁资源释放期间，在pg_stat_activity中显示为‘active’状态，但执行时间（query_start）远早于当前时间，表现为长时间running且无进展。
- **OB-005** → **OB-015**: 这些被阻塞的‘active’查询持续占用数据库服务线程。由于线程池大小（max_connections）有限，活跃线程数逐渐达到配置上限，无法分配新的线程处理新请求。
- **OB-015** → **OB-014**: 当活跃线程数达到上限后，新的客户端连接请求无法立即获得服务线程，只能在连接池队列中等待，导致线程池队列积压，应用端出现连接超时或排队告警。

## 误导假设

### 假设 1: B3-RC-02 — DDL操作与DML争AccessExclusiveLock

- 支持该假设的 OB: OB-010, OB-005
- 排除证据: 通过查询pg_stat_activity和pg_locks，发现阻塞链的源头事务正在执行SELECT查询，而非ALTER TABLE等DDL语句。且pg_locks中未发现对表级AccessExclusiveLock的等待。同时检查了近期维护计划，确认此时段无DDL任务执行。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发告警，显示数据库连接池队列积压，大量应用请求超时。通过gsql连接数据库时响应缓慢。

**观察到的现象**: OB-014

### 排查过程 [T+5m]

登录数据库主节点，首先检查系统负载和连接状态。

**观察到的现象**: OB-015, OB-013

**执行的命令**:

```sql
gsql -d postgres -c "SELECT count(*), state FROM pg_stat_activity GROUP BY state;"
```

```sql
gsql -d postgres -c "SELECT * FROM dbe_perf.thread_wait_status WHERE thread_name like '%pool%';"
```

```sql
gsql -d postgres -c "SELECT * FROM pg_settings WHERE name IN ('max_connections', 'thread_pool_attr');"
```

**关键发现**: 发现active状态的连接数已接近max_connections(500)，大量连接状态为‘idle in transaction’。线程池监控显示工作线程全忙，队列中有请求等待。

**考虑的假设**: B3-RC-01, B3-RC-02, B4-RC-01
**排除的假设**: B4-RC-01: 线程池配置不足。但检查thread_pool_attr配置(16 groups, 2 threads per group reserve 64)相对于业务负载历史是合理的，且之前运行正常，故先排除静态配置问题。

### 排查过程 [T+15m]

深入分析活跃会话，寻找阻塞源头。怀疑存在锁竞争。

**观察到的现象**: OB-010, OB-005

**执行的命令**:

```sql
gsql -d postgres -c "SELECT pid, usename, application_name, client_addr, state, query_start, query FROM pg_stat_activity WHERE state = 'active' ORDER BY query_start ASC LIMIT 10;"
```

```sql
gsql -d postgres -c "SELECT blocked.pid AS blocked_pid, blocked.query AS blocked_query, blocking.pid AS blocking_pid, blocking.query AS blocking_query, blocking.query_start AS blocking_start FROM pg_catalog.pg_locks blocked_locks JOIN pg_catalog.pg_stat_activity blocked ON blocked_locks.pid = blocked.pid JOIN pg_catalog.pg_locks blocking_locks ON blocking_locks.locktype = blocked_locks.locktype AND blocking_locks.DATABASE IS NOT DISTINCT FROM blocked_locks.DATABASE AND blocking_locks.relation IS NOT DISTINCT FROM blocked_locks.relation AND blocking_locks.page IS NOT DISTINCT FROM blocked_locks.page AND blocking_locks.tuple IS NOT DISTINCT FROM blocked_locks.tuple AND blocking_locks.virtualxid IS NOT DISTINCT FROM blocked_locks.virtualxid AND blocking_locks.transactionid IS NOT DISTINCT FROM blocked_locks.transactionid AND blocking_locks.classid IS NOT DISTINCT FROM blocked_locks.classid AND blocking_locks.objid IS NOT DISTINCT FROM blocked_locks.objid AND blocking_locks.objsubid IS NOT DISTINCT FROM blocked_locks.objsubid AND blocking_locks.pid != blocked_locks.pid JOIN pg_catalog.pg_stat_activity blocking ON blocking_locks.pid = blocking.pid WHERE NOT blocked_locks.granted;"
```

```sql
gsql -d postgres -c "SELECT locktype, relation::regclass, mode, granted, pid FROM pg_locks WHERE relation = 'orders'::regclass;"
```

**关键发现**: 发现一个最早开始的活跃事务（PID: 8848），已运行超过2小时，执行一个复杂的多表关联SELECT查询。该事务持有了订单表(orders)上某些行的ExclusiveLock。一个阻塞链显示，后续数十个更新订单状态的DML操作（PID: 9xxx系列）都在等待这些行锁，状态为‘active’但实际被阻塞。这些被阻塞的查询导致了OB-005。检查近期DDL记录，此时段无DDL。

**考虑的假设**: B3-RC-02
**排除的假设**: B3-RC-02: DDL操作争锁。排查证据显示阻塞源是SELECT查询，不是DDL；且pg_locks中未发现表级AccessExclusiveLock等待。因此排除DDL操作导致锁竞争的可能性。

### 根因确认 [T+25m]

确认根因为应用程序逻辑缺陷，开启事务后未及时提交。

**确认根因**: B3-RC-01
**证据**: 1. 阻塞链源头事务(PID 8848)为只读SELECT查询，理论上不应长时间持有行级排他锁。进一步检查其上层应用逻辑（与应用团队确认），发现该查询在一个声明为‘REPEATABLE READ’隔离级别的事务中执行，且事务中后续还有未完成的逻辑，导致事务一直未提交。在GaussDB/openGauss中，即使SELECT在RR级别也可能为维护快照而持有锁。2. 该长事务的存在直接导致了锁等待链，进而消耗了所有可用线程资源。

### 修复措施

终止长事务以解除锁阻塞，并优化应用事务管理。

**修复操作**:

- 在业务低峰期，使用gsql执行 `SELECT pg_terminate_backend(8848);` 终止源头长事务。
- 阻塞链立即解除，被阻塞的更新操作迅速完成，活跃连接数下降，线程池队列清空。
- 与开发团队协作，审查并修复应用代码：a) 确保事务及时提交或回滚；b) 为长时间运行的只读查询使用更低的隔离级别（如Read Committed）或使用游标；c) 增加事务超时设置。
