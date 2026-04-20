# 绑定变量首次执行参数特殊导致计划缓存污染，引发全表扫描和CPU饱和

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `B1-RC-13_EP-CPU_L2` |
| 生成模式 | direct |
| 根因 | B1-RC-13 — 绑定变量偏斜（bind peeking） |
| 表象入口 | OB-016 — CPU使用率持续超过90% |
| 入口组 | EP-CPU |
| 复杂度等级 | L2 (score=4) |
| 链路深度 | 3 |
| 涉及 OB 数 | 3 |
| 误导假设数 | 0 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 主备
- 节点数: 2
- 数据库版本: openGauss 5.0.0
- 关键配置:
  - `plan_cache_mode` = `auto`
  - `enable_opfusion` = `on`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| B1-RC-13 | RC | 绑定变量偏斜（bind peeking） | root_cause |
| OB-003 | OB | 执行计划发生突变 | intermediate |
| OB-001 | OB | 全表扫描（Seq Scan） | intermediate |
| OB-016 | OB | CPU使用率持续超过90% | surface |

### 因果边

- **B1-RC-13** → **OB-003**: 应用使用绑定变量查询，首次执行时传入一个高选择性的参数值（如status=‘active’，仅占1%数据），优化器基于此值生成使用索引的执行计划并缓存。后续传入低选择性参数值（如status=‘inactive’，占99%数据）时，仍沿用缓存的索引计划，导致计划选择错误。
- **OB-003** → **OB-001**: 由于错误的执行计划（为高选择性参数设计）被用于低选择性参数，原本应使用全表扫描更优的查询，却强制使用了索引扫描。对于低选择性参数，索引扫描需要回表大量数据，实际执行时优化器或执行器可能因成本估算偏差，在特定条件下（如索引扫描成本估算过高后重规划）退化为全表扫描，或者由于索引扫描效率极低，在监控视图中表现为大量顺序读取。
- **OB-001** → **OB-016**: 大量并发查询错误地执行全表扫描，需要顺序读取大表的全部数据页，导致CPU密集型操作（数据解压、条件过滤、行投影）激增，数据库进程CPU使用率持续处于高位。

## 诊断过程

### 告警触发 [T+0m]

监控平台触发CPU使用率告警，显示主库节点CPU使用率持续超过95%，持续10分钟。通过gsql连接数据库，使用top命令确认是gaussdb进程导致。

**观察到的现象**: OB-016

### 排查过程 [T+5m]

首先排查当前活跃会话，识别高CPU消耗的查询。

**观察到的现象**: OB-004, OB-018

**执行的命令**:

```sql
gsql -d postgres -c "SELECT pid, query, state, wait_event_type, wait_event FROM dbe_perf.session WHERE state='active' ORDER BY query_start;"
```

```sql
gsql -d postgres -c "SELECT queryid, query, calls, total_time, mean_time, rows FROM dbe_perf.statement ORDER BY total_time DESC LIMIT 5;"
```

**关键发现**: 发现大量活跃会话在执行同一条查询：`SELECT * FROM orders WHERE status = $1 AND create_time > $2`，状态为‘active’，且执行时间均较长。dbe_perf.statement视图中该查询的total_time和calls数异常高，平均执行时间（mean_time）从平时的10ms激增至500ms。

**考虑的假设**: B1-RC-01, B1-RC-06, C1-RC-01
**排除的假设**: B1-RC-01：检查orders表在(status, create_time)上有联合索引，并非缺少索引。, B1-RC-06：检查表膨胀情况，`SELECT n_dead_tup, n_live_tup FROM pg_stat_user_tables WHERE relname='orders';` 显示死元组比例正常，autovacuum工作正常。, C1-RC-01：虽然现象是全表扫描，但需要先查明为何有索引却不用。

### 排查过程 [T+15m]

深入分析问题查询的执行计划。获取其中一个会话的详细执行计划，并与历史正常计划对比。

**观察到的现象**: OB-003, OB-001

**执行的命令**:

```sql
gsql -d postgres -c "EXPLAIN (ANALYZE, VERBOSE) SELECT * FROM orders WHERE status = 'inactive' AND create_time > '2024-01-01';"
```

```sql
gsql -d postgres -c "SELECT userid, dbid, queryid, query, planid, query_plan FROM dbe_perf.plan_cache WHERE query LIKE '%orders WHERE status%';"
```

```sql
gsql -d postgres -c "SELECT datname, query, plans, calls, total_plan_time FROM pg_stat_statements WHERE query LIKE '%orders WHERE status%' ORDER BY total_plan_time DESC;"
```

**关键发现**: 1. 对参数值‘inactive’执行EXPLAIN，显示执行计划为全表扫描（Seq Scan）。2. 从plan_cache中查询到该语句的缓存计划，其计划显示为索引扫描（Index Scan using idx_order_status_time）。3. pg_stat_statements显示该语句只有1个计划（plans=1），但调用次数（calls）巨大。这表明所有查询都使用了同一个缓存的索引计划，但实际执行时（对于‘inactive’参数）却走了全表扫描，存在计划与执行脱节的现象，是典型的绑定变量偏斜（bind peeking）特征：计划基于首次执行时的参数生成并缓存，不适用于后续不同数据分布的参数。

**考虑的假设**: B1-RC-13

### 根因确认 [T+25m]

确认根因为绑定变量偏斜。进一步验证首次执行时的参数值。

**确认根因**: B1-RC-13
**证据**: 联系应用团队确认，该查询在应用启动时首次执行，传入的参数status值为‘active’（代表活跃订单，数据量极少）。优化器基于此高选择性值生成了高效的索引扫描计划并缓存。后续业务大量查询传入的status值为‘inactive’（历史订单，数据量占99%），但数据库仍尝试使用缓存的索引计划，由于实际数据分布差异巨大，该计划效率极低，在某些情况下（如因成本估算变化）执行器退化为全表扫描，导致CPU资源被大量全表扫描操作耗尽。通过查询`SELECT status, count(*) FROM orders GROUP BY status;` 验证了‘active’与‘inactive’的数据量极端不平衡。

### 修复措施

解决绑定变量偏斜问题，消除全表扫描，降低CPU负载。

**修复操作**:

- 短期措施：在数据库会话中执行 `DISCARD PLANS;` 清空当前会话的计划缓存，或重启应用使新的连接重新生成计划。对于当前问题查询，使用 `gsql -d postgres -c "DEALLOCATE ALL;"` 清除预备语句。
- 长期措施：调整数据库参数，将 `plan_cache_mode` 设置为 `force_generic_plan` 或 `auto` 并确保 `enable_opfusion` 配置合理，鼓励优化器选择通用计划或更频繁地根据参数重新规划。
- 应用侧优化：建议对数据分布极度不均的列，考虑拆分为不同查询或使用Hint（如`/*+ indexscan(orders idx_order_status_time) */` 或 `/*+ seqscan(orders) */`）强制指定执行计划，但需评估维护成本。
