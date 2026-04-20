# 数据库升级后核心查询计划突变引发CPU持续高负载

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `B1-RC-14_EP-CPU_L1` |
| 生成模式 | direct |
| 根因 | B1-RC-14 — 优化器跨版本行为变更 |
| 表象入口 | OB-016 — CPU使用率持续超过90% |
| 入口组 | EP-CPU |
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
  - `max_connections` = `500`
  - `shared_buffers` = `32GB`
  - `work_mem` = `64MB`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| B1-RC-14 | RC | 优化器跨版本行为变更 | root_cause |
| OB-001 | OB | 全表扫描（Seq Scan） | intermediate |
| OB-016 | OB | CPU使用率持续超过90% | surface |

### 因果边

- **B1-RC-14** → **OB-001**: 数据库从5.x版本升级到6.x版本后，优化器对特定复杂查询（涉及多表关联和子查询）的成本估算模型发生变更，错误地低估了索引扫描的成本，导致原本使用索引的查询计划被替换为全表扫描计划。
- **OB-001** → **OB-016**: 多个核心业务查询并发执行全表扫描，需要读取和处理大量数据页，导致数据库进程CPU消耗急剧增加，系统整体CPU使用率持续超过90%。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发CPU使用率告警，显示数据库主节点CPU使用率持续超过95%，持续时间超过15分钟。同时，业务侧反馈多个核心交易页面响应缓慢。

**观察到的现象**: OB-016

### 排查过程 [T+10m]

登录主节点，使用gsql连接数据库，首先检查当前活跃会话和资源消耗情况。

**观察到的现象**: OB-001, OB-004

**执行的命令**:

```sql
gsql -d postgres -c "SELECT pid, usename, application_name, state, query FROM pg_stat_activity WHERE state = 'active' ORDER BY query_start;"
```

```sql
gsql -d postgres -c "SELECT query, calls, total_time, mean_time, rows FROM dbe_perf.statement_history WHERE dbname = 'prod_db' ORDER BY total_time DESC LIMIT 10;"
```

```sql
gsql -d postgres -c "EXPLAIN (ANALYZE, BUFFERS) SELECT o.order_id, c.customer_name, SUM(oi.amount) FROM orders o JOIN customers c ON o.cust_id = c.id JOIN order_items oi ON o.order_id = oi.order_id WHERE o.create_date >= '2024-01-01' GROUP BY o.order_id, c.customer_name HAVING SUM(oi.amount) > 1000;"
```

**关键发现**: 发现大量活跃会话在执行同一个复杂的多表关联聚合查询。从dbe_perf.statement_history中看到该查询的平均执行时间从升级前的约200ms激增至15秒以上。对该查询执行EXPLAIN ANALYZE，发现执行计划中关键的表连接（customers表）使用了Seq Scan，而非预期的索引扫描（customers_pkey）。

**考虑的假设**: B1-RC-01, B1-RC-02, B1-RC-14
**排除的假设**: B1-RC-01（缺少必要索引）：检查customers表，确认id列上的主键索引customers_pkey存在且状态正常。, B1-RC-02（统计信息滞后）：手动执行ANALYZE customers;后，再次检查执行计划，Seq Scan依然被选中，排除统计信息问题。

### 根因确认 [T+45m]

怀疑是版本升级导致的优化器行为变化。通过对比升级前后的执行计划快照和优化器参数进行确认。

**确认根因**: B1-RC-14
**证据**: 1. 查询数据库升级日志，确认一周前从GaussDB 5.1.0升级至6.0。2. 在测试环境回退到5.1.0版本，执行相同查询，计划使用索引扫描，性能正常。3. 在6.0版本中，通过设置优化器参数（如enable_seqscan=off）强制禁用全表扫描后，查询计划恢复为索引扫描，执行时间和CPU消耗立刻恢复正常水平。这证实了是6.0版本优化器成本估算模型的变更导致了错误的计划选择。

### 修复措施

为受影响的查询创建执行计划绑定（Plan Guide），强制其使用索引扫描计划，作为临时解决方案。同时，向研发团队反馈优化器行为变更问题，评估长期解决方案（如调整查询写法或等待官方补丁）。

**修复操作**:

- 使用gsql连接数据库，为问题SQL创建执行计划绑定：CREATE PLAN BINDING FOR (SELECT o.order_id, c.customer_name, SUM(oi.amount) FROM orders o JOIN customers c ON o.cust_id = c.id JOIN order_items oi ON o.order_id = oi.order_id WHERE o.create_date >= '2024-01-01' GROUP BY o.order_id, c.customer_name HAVING SUM(oi.amount) > 1000) USING (SELECT o.order_id, c.customer_name, SUM(oi.amount) FROM orders o JOIN customers c ON o.cust_id = c.id JOIN order_items oi ON o.order_id = oi.order_id WHERE o.create_date >= '2024-01-01' GROUP BY o.order_id, c.customer_name HAVING SUM(oi.amount) > 1000);
- 刷新计划缓存：SELECT dbe_perf.invalidate_plan_cache();
- 监控CPU使用率和查询性能，确认已恢复正常。
