# 数据库升级后优化器行为变更引发全表扫描，导致CPU持续高负载

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `B1-RC-14_EP-CPU_L3` |
| 生成模式 | direct |
| 根因 | B1-RC-14 — 优化器跨版本行为变更 |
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
- 数据库版本: openGauss 5.1.0
- 关键配置:
  - `work_mem` = `64MB`
  - `shared_buffers` = `16GB`
  - `max_connections` = `1000`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| B1-RC-14 | RC | 优化器跨版本行为变更 | root_cause |
| OB-003 | OB | 执行计划发生突变 | intermediate |
| OB-001 | OB | 全表扫描（Seq Scan） | intermediate |
| OB-017 | OB | load average超过CPU核数 | intermediate |
| OB-018 | OB | pg_stat_activity显示大量active查询 | intermediate |
| OB-016 | OB | CPU使用率持续超过90% | surface |

### 因果边

- **B1-RC-14** → **OB-003**: 数据库从 openGauss 5.0.0 升级到 5.1.0 后，优化器对特定复杂查询（如多表关联、子查询）的成本估算模型发生变更，导致原本使用索引的计划被错误地评估为成本更高，从而选择了新的、低效的执行计划。
- **OB-003** → **OB-001**: 新的执行计划错误地放弃了原有的高效索引访问路径，转而选择对大型表进行全表扫描，以获取查询所需的数据。
- **OB-001** → **OB-017**: 大量并发查询同时进行全表扫描，需要从磁盘读取大量数据页并进行内存中的过滤计算，导致系统负载急剧上升，load average 指标超过 CPU 物理核心数。
- **OB-017** → **OB-018**: 高负载导致 CPU 调度队列积压，大量执行全表扫描的查询无法快速完成，在 `pg_stat_activity` 视图中表现为长时间处于 'active' 状态的查询数量激增。
- **OB-018** → **OB-016**: 大量活跃的、进行全表扫描的查询持续消耗 CPU 周期进行数据遍历和条件判断，使得数据库进程的 CPU 使用率持续超过 90%，触发告警。

## 误导假设

### 假设 1: B1-RC-01 — 缺少必要索引

- 支持该假设的 OB: OB-001, OB-016
- 排除证据: DBA 使用 `\d+` 命令检查了相关表结构，确认涉及查询的关键字段（如 `user_id`, `order_time`）上已存在 B-tree 索引。进一步使用 `EXPLAIN (ANALYZE, BUFFERS)` 分析慢查询，发现执行计划中明确显示了索引的存在，但优化器在成本估算后仍然选择了 `Seq Scan`，排除了索引缺失的可能性。

## 诊断过程

### 告警触发 [T+0m]

DBA 收到监控系统告警，显示数据库主节点 CPU 使用率持续超过 95%，且 load average 达到 48（机器为 32 核）。通过 `top` 命令确认，占用 CPU 的主要是多个 `gaussdb` 进程。

**观察到的现象**: OB-016, OB-017

### 排查过程 [T+10m]

DBA 首先登录数据库，使用 `gsql` 连接，查询当前活跃会话以定位问题源头。

**观察到的现象**: OB-018

**执行的命令**:

```sql
gsql -d postgres -p 26000 -c "SELECT pid, query_start, state, query FROM dbe_perf.session_history WHERE state='active' ORDER BY query_start LIMIT 20;"
```

```sql
gsql -d postgres -p 26000 -c "SELECT datname, usename, client_addr, application_name, state, count(*) FROM pg_stat_activity GROUP BY 1,2,3,4,5 ORDER BY count(*) DESC;"
```

**关键发现**: 发现大量 `active` 状态的查询都指向同一个业务报表接口，其 SQL 模式类似，涉及多张大表的关联和聚合。`pg_stat_activity` 中此类查询的并发数异常高。

**考虑的假设**: B1-RC-01, B1-RC-10, B1-RC-14
**排除的假设**: B1-RC-10：虽然连接数较高，但通过 `show max_connections;` 和活动会话对比，未达到上限，且问题集中在特定SQL模式，非全局性连接争抢。

### 排查过程 [T+25m]

DBA 抓取一个典型慢查询，分析其执行计划。同时，检查相关表是否存在索引。

**观察到的现象**: OB-001, OB-003, OB-004

**执行的命令**:

```sql
gsql -d mydb -p 26000 -c "\d+ orders"
```

```sql
gsql -d mydb -p 26000 -c "\d+ order_items"
```

```sql
gsql -d mydb -p 26000 -c "EXPLAIN (ANALYZE, BUFFERS, VERBOSE) SELECT o.user_id, SUM(oi.amount) FROM orders o JOIN order_items oi ON o.order_id = oi.order_id WHERE o.create_time > '2024-01-01' AND o.status = 'COMPLETED' GROUP BY o.user_id HAVING SUM(oi.amount) > 1000;"
```

**关键发现**: 确认 `orders` 表的 `create_time` 和 `status` 字段上有复合索引，`order_items` 表的 `order_id` 上也有索引。但 `EXPLAIN` 结果显示，优化器对 `orders` 表选择了全表扫描（Seq Scan），而不是使用索引。执行时间长达数十秒，且 `BUFFERS` 显示读取了大量数据块。与运维记录对比，该查询在升级前执行计划是使用索引的，执行时间在秒级。

**考虑的假设**: B1-RC-01
**排除的假设**: B1-RC-01：索引确实存在，但未被使用。排除‘缺少必要索引’的假设。

### 根因确认 [T+40m]

DBA 回顾近期变更记录，发现一周前数据库从 openGauss 5.0.0 升级到了 5.1.0。怀疑是优化器行为变更导致。通过对比升级前后该SQL的执行计划（从历史性能视图或测试环境获取），并查阅 5.1.0 的 release notes 进行验证。

**确认根因**: B1-RC-14
**证据**: 1. 在保留的 5.0.0 测试环境中执行相同查询，`EXPLAIN` 显示使用 `(create_time, status)` 索引的 `Index Scan`。2. 在生产环境 5.1.0 中，强制使用索引（如 `set enable_seqscan=off;`）后，查询性能恢复。3. 查阅 openGauss 5.1.0 发布说明，确认优化器在‘多表关联成本估算’和‘子查询扁平化’方面有行为调整，可能导致对某些复杂查询的成本计算产生偏差，从而选择了次优计划。

### 修复措施

采取临时规避措施和长期解决方案。

**修复操作**:

- 【临时措施】在业务应用层对该特定报表SQL使用优化器提示（Hint），强制其使用索引，例如：`SELECT /*+ IndexScan(orders idx_orders_time_status) */ ...`。
- 【长期方案】收集更详细的表统计信息：`ANALYZE VERBOSE orders, order_items;`。
- 评估并调整可能影响优化器选择的参数，如 `random_page_cost`（如果存储是SSD，可适当调低），使成本估算更贴近新版本的实际I/O性能。
- 将案例反馈给开发团队，考虑在后续版本中优化相关查询的代价模型，或为受影响的SQL创建更合适的索引。
