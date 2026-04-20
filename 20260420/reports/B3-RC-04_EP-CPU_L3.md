# 大批量更新引发锁竞争导致CPU饱和

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `B3-RC-04_EP-CPU_L3` |
| 生成模式 | direct |
| 根因 | B3-RC-04 — 大批量更新未分批执行 |
| 表象入口 | OB-016 — CPU使用率持续超过90% |
| 入口组 | EP-CPU |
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
  - `max_connections` = `1000`
  - `thread_pool_attr` = `'16,2,64'`
  - `lockwait_timeout` = `20min`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| B3-RC-04 | RC | 大批量更新未分批执行 | root_cause |
| OB-010 | OB | 锁等待出现 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | intermediate |
| OB-014 | OB | 线程池队列积压 | intermediate |
| OB-018 | OB | pg_stat_activity显示大量active查询 | intermediate |
| OB-016 | OB | CPU使用率持续超过90% | surface |

### 因果边

- **B3-RC-04** → **OB-010**: 一个会话执行大批量UPDATE（如UPDATE t SET col=val WHERE condition），该操作会获取并持有大量行锁（RowExclusiveLock），直到事务提交。其他并发会话尝试更新或删除同一张表的任意行时，都需要等待这些行锁被释放，从而产生广泛的锁等待。
- **OB-010** → **OB-004**: 大量并发事务因等待行锁而被阻塞，无法继续执行。这些被阻塞的事务的查询响应时间会显著增加，因为大部分时间消耗在等待锁释放上，而非实际的数据处理。
- **OB-004** → **OB-014**: 由于查询响应时间异常升高，每个查询占用数据库工作线程（backend）的时间变长。新的连接请求到达时，因没有空闲的工作线程可用，只能进入线程池的等待队列，导致队列积压。
- **OB-014** → **OB-018**: 线程池队列中的连接请求最终会获得工作线程并开始执行查询。同时，那些因锁等待而阻塞的查询在pg_stat_activity中状态仍为‘active’。这两部分加起来，导致pg_stat_activity视图中显示大量处于‘active’状态的会话，远超出正常业务并发量。
- **OB-018** → **OB-016**: 大量‘active’状态的查询（包括真正在执行的和在等待锁的）意味着数据库进程（postgres）有大量线程在并发运行。即使很多在等待I/O或锁，调度和上下文切换本身，以及那些正在执行计算的查询（如WHERE条件过滤、索引扫描），会持续消耗大量CPU资源，导致整体CPU使用率持续超过90%。

## 误导假设

### 假设 1: B3-RC-01 — 长事务未及时提交持锁

- 支持该假设的 OB: OB-010, OB-004
- 排除证据: 通过查询`dbe_perf.wait_events`和`pg_stat_activity`，发现大量等待事件为`transactionid`或`tuple`的会话，其阻塞者（blocking_pid）指向同一个会话。进一步查询该阻塞会话的当前事务开始时间（xact_start）和最后活动时间（query_start），发现其事务持续时间并不长（仅几分钟），且正在执行一个明确的UPDATE语句，而非空闲长事务。这排除了‘长事务未提交持锁’的假设，锁的源头是当前正在执行的大批量更新操作本身。

## 诊断过程

### 告警触发 [T+0m]

监控平台触发CPU使用率告警，显示数据库主节点CPU使用率持续在95%以上，Load Average达到8（机器为4核）。

**观察到的现象**: OB-016, OB-017

### 排查过程 [T+5m]

DBA登录主节点，首先检查数据库活动状态和等待事件。

**观察到的现象**: OB-018, OB-010

**执行的命令**:

```sql
gsql -d postgres -c "SELECT count(*), state FROM dbe_perf.session_stat_activity WHERE pid <> pg_backend_pid() GROUP BY state;"
```

```sql
gsql -d postgres -c "SELECT wait_event, count(*) FROM dbe_perf.wait_events WHERE wait_event <> '' GROUP BY wait_event ORDER BY count DESC LIMIT 5;"
```

```sql
gsql -d postgres -c "SELECT pid, state, query, xact_start, query_start, wait_event FROM dbe_perf.session_stat_activity WHERE state = 'active' ORDER BY query_start LIMIT 10;"
```

**关键发现**: 发现大量（>200个）会话状态为‘active’。等待事件中`Lock`类型占绝大多数。进一步查看活动会话，发现许多会话的查询是简单的UPDATE或SELECT ... FOR UPDATE，且`wait_event`显示为等待`transactionid`或`tuple`。同时注意到一个会话（pid 8848）正在执行一个涉及数百万行记录的UPDATE语句，且无等待事件。

**考虑的假设**: B3-RC-01, B3-RC-04
**排除的假设**: B3-RC-01：初步怀疑是长事务持锁，但检查疑似阻塞源会话（pid 8848）的`xact_start`时间，发现事务才开始2分钟，并非‘长时间’未提交。

### 根因确认 [T+15m]

深入分析锁等待链和问题会话的执行计划。

**执行的命令**:

```sql
gsql -d postgres -c "SELECT w1.pid as waiting_pid, w1.wait_event, w2.pid as blocking_pid, w2.query as blocking_query FROM dbe_perf.wait_events w1 JOIN dbe_perf.session_stat_activity w2 ON w1.pid = w2.pid WHERE w1.wait_event_type = 'Lock' AND w2.wait_event is null AND w2.query LIKE '%UPDATE%large_table%';"
```

```sql
gsql -d postgres -c "EXPLAIN (VERBOSE, COSTS OFF) UPDATE large_table SET status = 'processed' WHERE create_time < '2024-10-20';"
```

```sql
gsql -d postgres -c "SELECT schemaname, relname, n_live_tup, n_dead_tup FROM pg_stat_user_tables WHERE relname = 'large_table';"
```

**确认根因**: B3-RC-04
**证据**: 锁等待链清晰显示，大量会话在等待行锁，而阻塞者正是pid 8848，其执行的是一条没有分批、没有限制的UPDATE语句：`UPDATE large_table SET status = 'processed' WHERE create_time < '2024-10-20';`。执行计划显示为全表扫描（Seq Scan），预计影响行数达850万。该UPDATE语句在一个事务中执行，持续获取和持有数百万行锁，导致所有并发修改此表的操作被阻塞。被阻塞的会话堆积并持续消耗CPU进行等待管理和上下文切换，最终引发CPU饱和告警。

### 修复措施

立即终止问题会话，并指导应用方修改批量更新逻辑。

**修复操作**:

- 使用`SELECT pg_terminate_backend(8848);`终止正在执行大批量UPDATE的会话，立即解除锁等待链。
- 监控显示CPU使用率和活跃会话数在几分钟内迅速回落至正常水平。
- 与开发团队沟通，将该大批量更新任务重写为分批执行（例如使用PL/pgSQL循环，每次更新一定数量行并`COMMIT`释放锁），并建议在业务低峰期执行。
- 考虑对`WHERE`条件字段`create_time`建立索引，以加速定位需要更新的行，减少扫描和锁持有范围。
