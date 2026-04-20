# 因绑定变量偏斜导致关键交易查询全表扫描引发CPU饱和

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `B1-RC-13_EP-CPU_L3` |
| 生成模式 | direct |
| 根因 | B1-RC-13 — 绑定变量偏斜（bind peeking） |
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
  - `enable_auto_analyze` = `on`
  - `plan_cache_mode` = `auto`
  - `enable_opfusion` = `off`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| B1-RC-13 | RC | 绑定变量偏斜（bind peeking） | root_cause |
| OB-003 | OB | 执行计划发生突变 | intermediate |
| OB-001 | OB | 全表扫描（Seq Scan） | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | intermediate |
| OB-018 | OB | pg_stat_activity显示大量active查询 | intermediate |
| OB-016 | OB | CPU使用率持续超过90% | surface |

### 因果边

- **B1-RC-13** → **OB-003**: 绑定变量偏斜导致优化器基于首次传入的变量值（例如，一个高选择性的值）生成了一个索引扫描计划，并被缓存。当后续传入低选择性的变量值时，缓存的计划不再高效，但依然被复用。
- **OB-003** → **OB-001**: 对于低选择性的查询条件，缓存的索引扫描计划效率极低，优化器在特定条件下（如统计信息未更新或成本估算偏差）可能选择退化为全表扫描，或者索引扫描后需要回表大量数据，其效果等同于全表扫描。
- **OB-001** → **OB-004**: 全表扫描需要顺序读取大量数据页，导致单个查询的响应时间从毫秒级骤增至秒级甚至分钟级。
- **OB-004** → **OB-018**: 大量并发执行的慢查询（全表扫描）长时间处于active状态，无法快速完成，导致pg_stat_activity中积压了大量正在运行的会话。
- **OB-018** → **OB-016**: 大量并发的全表扫描操作需要CPU资源进行数据页的解码、谓词过滤和结果集组装，导致数据库进程的CPU使用率持续处于高位。

## 误导假设

### 假设 1: B1-RC-01 — 缺少必要索引

- 支持该假设的 OB: OB-001, OB-004
- 排除证据: DBA通过gsql连接到数据库，检查了相关表的索引定义：`\d+ sales_orders`。发现查询条件列`customer_id`和`order_date`上存在复合索引`idx_customer_order`。进一步使用`EXPLAIN ANALYZE SELECT * FROM sales_orders WHERE customer_id = $1 AND order_date > $2;`（传入一个典型的高选择性值）验证，执行计划明确显示使用了该索引（Index Scan using idx_customer_order），且代价很低。这排除了缺少索引的可能性。

## 诊断过程

### 告警触发 [T+0m]

监控平台触发CPU使用率告警，显示数据库主节点CPU使用率持续超过95%，持续10分钟。同时，业务侧反馈核心交易接口响应缓慢。

**观察到的现象**: OB-016

### 排查过程 [T+5m]

DBA登录主节点，首先使用top命令确认是gaussdb进程导致CPU高。随后通过gsql连接数据库，检查当前活动会话。

**观察到的现象**: OB-018, OB-004

**执行的命令**:

```sql
top -c -p `pidof gaussdb`
```

```sql
gsql -d postgres -c "SELECT datid, pid, usename, application_name, state, query FROM pg_stat_activity WHERE state='active' ORDER BY query_start;"
```

```sql
gsql -d postgres -c "SELECT * FROM dbe_perf.wait_events WHERE wait_event != 'None';"
```

**关键发现**: 发现大量活跃会话（约50个）都在执行同一条SQL：`SELECT * FROM sales_orders WHERE customer_id = $1 AND order_date > $2;`，状态为‘active’，且已运行数秒至数十秒。等待事件视图未显示明显的锁或I/O等待。

**考虑的假设**: B1-RC-01, B1-RC-13
**排除的假设**: B1-RC-01：检查表索引后确认相关索引存在，且对高选择性值执行计划正确。

### 根因确认 [T+25m]

深入分析该SQL的执行计划缓存问题。对比不同参数值下的执行计划。

**确认根因**: B1-RC-13
**证据**: 1. 查询计划缓存：`SELECT query, planid, query_plan FROM dbe_perf.plan_cache WHERE query LIKE '%sales_orders%customer_id%';` 发现该语句只有一个缓存计划。
2. 获取该计划：`EXPLAIN (VERBOSE, COSTS OFF) SELECT * FROM sales_orders WHERE customer_id = 1001 AND order_date > '2024-01-01';` (1001是高活跃客户，订单很少) 显示为高效的`Index Scan using idx_customer_order`。
3. 模拟问题参数执行：`EXPLAIN (ANALYZE, BUFFERS) SELECT * FROM sales_orders WHERE customer_id = 0 AND order_date > '2024-01-01';` (customer_id=0是一个特殊值，代表‘测试客户’，历史订单量极大，占全表30%)。结果显示执行计划依然使用了`idx_customer_order`，但实际执行时间很长，`Buffers: shared hit=XX read=大量`，且`Rows Removed by Filter: 0` 表明索引选择度极低，几乎读取了所有索引项并回表，实质是低效的索引扫描（效果类全表扫描）。
4. 根本原因：该语句使用绑定变量，首次执行时传入的是高选择性的customer_id=1001，优化器进行bind peeking后生成了索引扫描计划并缓存。当后续传入低选择性的customer_id=0时，缓存的计划被直接复用，导致性能灾难。

### 修复措施

临时规避与长期解决方案

**修复操作**:

- 1. 临时措施：在业务高峰期，对受影响的会话执行 `DISCARD PLANS;` 清空当前数据库连接的计划缓存，强制下次执行时重新生成计划。
- 2. 应用层优化：建议开发修改逻辑，将 customer_id=0 的查询拆分为独立语句或使用Hint（如 `/*+ no plan_cache */`）绕过计划缓存。
- 3. 参数评估：评估设置 `plan_cache_mode` 为 `force_generic_plan` 或使用 `custom_plan` 模式的可行性，以应对数据偏斜严重的场景。
