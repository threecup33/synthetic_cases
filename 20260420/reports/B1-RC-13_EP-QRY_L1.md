# 绑定变量参数偏斜导致关键订单查询性能周期性劣化

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `B1-RC-13_EP-QRY_L1` |
| 生成模式 | direct |
| 根因 | B1-RC-13 — 绑定变量偏斜（bind peeking） |
| 表象入口 | OB-004 — 查询响应时间异常升高 |
| 入口组 | EP-QRY |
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
  - `plan_cache_mode` = `auto`
  - `enable_auto_analyze` = `on`
  - `autovacuum` = `on`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| B1-RC-13 | RC | 绑定变量偏斜（bind peeking） | root_cause |
| OB-003 | OB | 执行计划发生突变 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | surface |

### 因果边

- **B1-RC-13** → **OB-003**: 应用使用绑定变量执行查询，首次执行时传入了一个高选择性的参数值（例如 `status=1`，仅占总数据量的0.1%），优化器基于此值生成并缓存了使用索引扫描的高效执行计划。后续当传入一个低选择性的参数值（例如 `status=0`，占总数据量的99.9%）时，由于绑定变量计划缓存机制，数据库仍沿用之前为高选择性值生成的索引扫描计划，导致执行计划与当前数据分布严重不匹配。
- **OB-003** → **OB-004**: 对于低选择性的参数值，错误的索引扫描计划需要回表访问海量数据行，产生大量随机I/O，而全表扫描（Seq Scan）配合并行计算或顺序I/O可能更高效。这种计划突变导致查询执行时间从毫秒级骤增至数十秒甚至分钟级，响应时间异常升高。

## 诊断过程

### 告警触发 [T+0m]

DBA收到应用团队告警，称核心订单查询接口在业务高峰时段（上午10点）响应时间从平时的~50ms飙升至15-20秒，大量请求超时，用户投诉激增。监控系统显示数据库主节点QPS正常，但平均查询响应时间（`pg_stat_database`中的`tup_returned`/`xact_commit`估算）异常升高。

**观察到的现象**: OB-004

### 排查过程 [T+10m]

DBA登录主库，使用gsql连接数据库，首先检查当前活跃会话和慢查询。发现大量会话在执行同一条SQL模板，状态为‘active’，且已运行较长时间。

**观察到的现象**: OB-004, OB-005

**执行的命令**:

```sql
gsql -d postgres -p 5432 -c "SELECT pid, usename, application_name, client_addr, state, query, query_start, now()-query_start as duration FROM pg_stat_activity WHERE state='active' AND query NOT LIKE '%pg_stat_activity%' ORDER BY duration DESC LIMIT 10;"
```

```sql
gsql -d postgres -p 5432 -c "SELECT datname, xact_commit, tup_returned, tup_returned/NULLIF(xact_commit,0) as avg_tup_per_tx FROM pg_stat_database WHERE datname='order_db';"
```

**关键发现**: 发现大量会话在执行 `SELECT * FROM orders WHERE status = $1 AND create_time > $2 LIMIT 100;`，且传入的 `$1` 参数值多为 `0`。这些会话已运行超过10秒。数据库整体事务提交数正常，但平均每事务返回行数异常高，表明有查询正在处理大量数据。

**考虑的假设**: B1-RC-01, B1-RC-06, B1-RC-11
**排除的假设**: B1-RC-01（缺少必要索引）：检查表结构发现 `(status, create_time)` 上存在复合索引。, B1-RC-06（autovacuum追不上）：检查 `pg_stat_user_tables`，目标表的 `n_dead_tup` 不高，`last_autovacuum` 为近期时间。, B1-RC-11（统计信息偏差）：手动执行 `ANALYZE orders;` 后问题依旧，排除统计信息过时或采样偏差。

### 根因确认 [T+30m]

DBA怀疑是执行计划问题。查询GaussDB的plan cache视图，并对比不同参数值下的实际执行计划。

**执行的命令**:

```sql
gsql -d order_db -p 5432 -c "SELECT query, planid, query_plan FROM dbe_perf.global_plancache_status WHERE query LIKE '%orders WHERE status%';"
```

```sql
gsql -d order_db -p 5432 -c "EXPLAIN (ANALYZE, BUFFERS) SELECT * FROM orders WHERE status = 0 AND create_time > '2024-01-01' LIMIT 100;"
```

```sql
gsql -d order_db -p 5432 -c "EXPLAIN (ANALYZE, BUFFERS) SELECT * FROM orders WHERE status = 1 AND create_time > '2024-01-01' LIMIT 100;"
```

```sql
gsql -d order_db -p 5432 -c "SELECT status, COUNT(*) FROM orders GROUP BY status ORDER BY status;"
```

**确认根因**: B1-RC-13
**证据**: 1. 从 `dbe_perf.global_plancache_status` 发现该查询只有一个缓存的执行计划（planid）。2. 当传入 `status=1`（已完成订单，约占总量0.1%）时，执行计划显示使用索引 `idx_order_status_time` 进行索引扫描，速度快（<10ms）。3. 当传入 `status=0`（进行中订单，约占总量99.9%）时，执行计划**同样**显示使用相同的索引扫描，但需要回表访问巨量数据行，导致速度极慢（>15s）。4. 表数据分布统计证实 `status=0` 的行数占绝对多数。这表明优化器在首次（或某次）使用高选择性参数（status=1）生成计划并缓存后，后续即使传入低选择性参数（status=0），也错误地复用了该计划，导致性能劣化。这是典型的绑定变量窥探（Bind Peeking）引发的计划缓存副作用。

### 修复措施

临时规避与长期优化方案。

**修复操作**:

- 【临时恢复】在业务低峰期，使用 `gsql` 执行 `DISCARD PLANS;` 清空当前会话的计划缓存，强制下次执行时重新生成计划。观察确认传入 `status=0` 时生成了正确的全表扫描或并行扫描计划，性能恢复。
- 【应用优化】建议应用层对 `status=0` 和 `status=1` 的查询使用不同的SQL语句或Hint，例如为 `status=0` 的查询添加 `/*+ SeqScan(orders) */` 提示。
- 【参数调整】评估并测试修改数据库参数 `plan_cache_mode` 为 `force_generic_plan` 或使用 `prepare` 语句时指定 `generic plan` 选项的可行性，以牺牲高选择性查询性能为代价换取稳定性。
- 【架构建议】对于数据分布极度不均的列，考虑使用分区表或表达式索引，引导优化器做出更稳定的选择。
