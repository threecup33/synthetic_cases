# 数据库升级后核心交易查询性能骤降

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `B1-RC-14_EP-QRY_L1` |
| 生成模式 | direct |
| 根因 | B1-RC-14 — 优化器跨版本行为变更 |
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
- 数据库版本: GaussDB 6.0
- 关键配置:
  - `enable_autoanalyze` = `on`
  - `autovacuum` = `on`
  - `work_mem` = `64MB`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| B1-RC-14 | RC | 优化器跨版本行为变更 | root_cause |
| OB-001 | OB | 全表扫描（Seq Scan） | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | surface |

### 因果边

- **B1-RC-14** → **OB-001**: 数据库从 5.0 升级到 6.0 后，优化器对特定多表连接（如包含多个 OR 条件的子查询）的成本估算模型发生变更，错误地认为全表扫描的成本低于使用复合索引，导致执行计划选择了低效的 Seq Scan。
- **OB-001** → **OB-004**: 原本使用索引范围扫描能在毫秒内完成的查询，改为全表扫描后需要读取数百万行数据，导致单次查询耗时从 <10ms 骤增至 >5s，应用端出现大量超时告警。

## 诊断过程

### 告警触发 [T+0m]

数据库在凌晨完成从 GaussDB 5.0 到 6.0 的滚动升级后，上午业务高峰时段，监控系统显示核心交易系统的多个关键查询响应时间（P95）从平时的 <10ms 飙升至 >5s，应用日志出现大量数据库查询超时告警，用户投诉交易缓慢。

**观察到的现象**: OB-004

### 排查过程 [T+15m]

DBA 首先登录主库，使用 gsql 连接数据库，检查当前活跃会话和慢查询。发现多个会话长时间运行同一个涉及 `orders` 和 `order_items` 表的连接查询。通过 `EXPLAIN ANALYZE` 分析该查询的当前执行计划，并与升级前保存的历史计划进行对比。

**观察到的现象**: OB-001, OB-004

**执行的命令**:

```sql
gsql -d mydb -c "SELECT pid, query, state, now() - query_start AS duration FROM dbe_perf.session WHERE state = 'active' AND query LIKE '%orders%order_items%' ORDER BY duration DESC LIMIT 5;"
```

```sql
gsql -d mydb -c "EXPLAIN (ANALYZE, BUFFERS) SELECT o.order_id, SUM(oi.amount) FROM orders o JOIN order_items oi ON o.order_id = oi.order_id WHERE o.status IN ('PENDING', 'PROCESSING') AND oi.product_type = 'ELECTRONICS' GROUP BY o.order_id HAVING SUM(oi.amount) > 1000;"
```

```sql
gsql -d mydb -c "SELECT schemaname, tablename, indexname FROM pg_catalog.pg_indexes WHERE tablename IN ('orders', 'order_items');"
```

**关键发现**: 1. 多个活跃会话在执行同一个分组聚合查询，每个已运行超过5秒。2. `EXPLAIN` 结果显示，查询计划对 `orders` 表选择了 Seq Scan，过滤条件 `o.status IN ('PENDING', 'PROCESSING')` 没有使用已存在的复合索引 `idx_orders_status_time`。而在升级前的执行计划中，该条件使用了索引扫描。3. 确认 `orders` 表上存在 `idx_orders_status_time (status, create_time)` 索引，且 `status` 列的区分度足够高。

**考虑的假设**: B1-RC-01, B1-RC-02, B1-RC-14
**排除的假设**: B1-RC-01 (缺少必要索引)：因为 `idx_orders_status_time` 索引确实存在，且理论上适用于该查询条件。, B1-RC-02 (统计信息滞后)：立即手动执行 `ANALYZE orders;` 并重新检查执行计划，发现计划未变，排除统计信息问题。

### 根因确认 [T+45m]

排除了索引缺失和统计信息问题后，焦点转向版本升级带来的变化。DBA 查阅 GaussDB 6.0 的 release notes 和优化器相关文档，并尝试使用 `SET` 命令临时调整优化器参数，观察计划是否变化。

**确认根因**: B1-RC-14
**证据**: 1. 在 GaussDB 6.0 的《SQL 调优指南》中确认，优化器对包含 `IN` 列表或 `OR` 条件的子查询的成本计算模型进行了调整，以更通用地处理偏斜数据。2. 通过命令 `SET enable_seqscan = off;` 后再次执行 `EXPLAIN`，优化器立即选择了 `idx_orders_status_time` 索引扫描，且预估成本大幅下降。这证明索引本身有效，但默认情况下优化器认为全表扫描成本更低。3. 对比升级前后的 `pg_catalog.pg_settings` 中 `optimizer_*` 相关参数，确认部分默认值已发生变化。综合判断，根因是版本升级导致的优化器成本估算模型变更，使得特定查询模式下的执行计划发生退化。

### 修复措施

为快速恢复业务，采用查询级 Hint 进行临时修复，并规划长期方案。

**修复操作**:

- 临时方案：指导应用开发人员在问题 SQL 中添加 GaussDB 的 `/*+ indexscan(orders idx_orders_status_time) */` 优化器 Hint，强制使用索引扫描。
- 验证：应用 Hint 后，再次执行 `EXPLAIN ANALYZE`，确认执行计划恢复为索引扫描，查询耗时降至 2ms 以内。
- 长期方案：收集所有受影响的 SQL 语句，评估使用 Hint、调整 `optimizer_*` 参数（如 `optimizer_cost_model`）或更新统计信息收集策略的利弊，制定全面的优化器适应性调整方案。
