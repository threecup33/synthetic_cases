# 大批量更新阻塞并发事务导致线程池队列积压

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `B3-RC-04_EP-THR_L1` |
| 生成模式 | direct |
| 根因 | B3-RC-04 — 大批量更新未分批执行 |
| 表象入口 | OB-014 — 线程池队列积压 |
| 入口组 | EP-THR |
| 复杂度等级 | L2 (score=3) |
| 链路深度 | 2 |
| 涉及 OB 数 | 2 |
| 误导假设数 | 0 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 主备
- 节点数: 3
- 数据库版本: openGauss 5.0.0
- 关键配置:
  - `max_connections` = `1000`
  - `thread_pool_size` = `8`
  - `max_thread_num` = `64`
  - `lockwait_timeout` = `120s`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| B3-RC-04 | RC | 大批量更新未分批执行 | root_cause |
| OB-010 | OB | 锁等待出现 | intermediate |
| OB-014 | OB | 线程池队列积压 | surface |

### 因果边

- **B3-RC-04** → **OB-010**: 应用端发起一个未分批的大批量UPDATE语句（例如：UPDATE large_table SET status = 'processed' WHERE create_time < '2024-01-01';），该语句需要获取并持有目标数据行的行锁，直到事务提交。由于更新数据量巨大（数百万行），锁获取和持有时间极长，阻塞了其他并发事务对相同数据行的访问，导致大量锁等待。
- **OB-010** → **OB-014**: 大量并发事务因等待行锁而被阻塞，无法完成执行。这些被阻塞的事务持续占用数据库线程池中的工作线程，导致线程池中活跃线程数达到上限（max_thread_num）。新的客户端连接请求因无可用线程处理，只能在队列中积压，表现为线程池队列长度（thread_pool_queue_size）持续增长。

## 诊断过程

### 告警触发 [T+0m]

监控系统告警显示，数据库主节点线程池队列积压，大量应用连接请求超时。通过gsql连接数据库时响应缓慢，部分连接被拒绝。

**观察到的现象**: OB-014

### 排查过程 [T+5m]

登录主节点，首先检查线程池状态和活跃会话。

**观察到的现象**: OB-010, OB-014

**执行的命令**:

```sql
gsql -d postgres -c "SELECT * FROM dbe_perf.thread_wait_status WHERE node_name = 'dn_6001';"
```

```sql
gsql -d postgres -c "SELECT waiting, count(*) FROM pg_stat_activity WHERE state != 'idle' GROUP BY waiting;"
```

```sql
gsql -d postgres -c "SELECT locktype, relation::regclass, mode, granted, pid, query FROM pg_locks l JOIN pg_stat_activity a ON l.pid = a.pid WHERE NOT granted ORDER BY query_start;"
```

**关键发现**: 1. `thread_wait_status` 显示大量线程状态为 `waiting`，队列中有数十个请求排队。2. `pg_stat_activity` 查询显示超过50个会话的 `waiting` 字段为 `t`。3. `pg_locks` 查询发现大量行锁（`tuple`）等待，阻塞源头是一个长时间运行的UPDATE语句，其PID为 `12345`，正在更新 `orders` 表。

**考虑的假设**: B3-RC-01, B3-RC-02, B3-RC-04
**排除的假设**: B3-RC-01：检查长事务源头（PID 12345）的查询，发现它是一个明确的UPDATE操作，并非一个未提交的只读长事务。, B3-RC-02：检查近期DDL操作日志（`pg_catalog.pg_stat_operations`），未发现与 `orders` 表相关的ALTER TABLE等DDL操作。

### 根因确认 [T+15m]

深入分析阻塞源头的UPDATE语句及其影响。

**确认根因**: B3-RC-04
**证据**: 1. 查询阻塞源头会话的详细信息：`gsql -d postgres -c "SELECT query, xact_start, now() - xact_start AS duration FROM pg_stat_activity WHERE pid = 12345;"`。结果显示该UPDATE语句已运行超过10分钟。2. 评估UPDATE语句的影响范围：`gsql -d postgres -c "EXPLAIN (VERBOSE, COSTS OFF) UPDATE orders SET status = 'processed' WHERE create_time < '2024-01-01';"`。执行计划显示预计更新行数为 `8,500,000`。3. 检查 `orders` 表在 `create_time` 字段上的索引情况，确认存在索引，但UPDATE操作本身需要获取每行的行锁。结论：一个涉及850万行数据的大批量UPDATE语句，在未分批执行的情况下，长时间持有大量行锁，是引发大规模锁等待并最终导致线程池队列积压的根本原因。

### 修复措施

终止阻塞源头，优化批量更新逻辑，并考虑调整锁相关参数。

**修复操作**:

- 1. 在业务低峰期，使用 `SELECT pg_terminate_backend(12345);` 终止阻塞源头会话。立即观察到线程池队列下降，被阻塞会话陆续恢复。
- 2. 与开发团队沟通，将大批量UPDATE重写为分批执行（例如使用PL/pgSQL循环，每批处理1万行，并每批提交一次事务）。
- 3. 评估并建议业务方在类似批量操作中显式使用 `SELECT ... FOR UPDATE SKIP LOCKED` 来避免锁争用，或安排在维护窗口执行。
