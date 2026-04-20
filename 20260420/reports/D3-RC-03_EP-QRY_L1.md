# 参数类型隐式转换导致索引失效，关键查询响应时间飙升

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `D3-RC-03_EP-QRY_L1` |
| 生成模式 | direct |
| 根因 | D3-RC-03 — 数据类型不匹配 |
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
  - `work_mem` = `64MB`
  - `shared_buffers` = `16GB`
  - `maintenance_work_mem` = `2GB`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| D3-RC-03 | RC | 数据类型不匹配 | root_cause |
| OB-001 | OB | 全表扫描（Seq Scan） | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | surface |

### 因果边

- **D3-RC-03** → **OB-001**: 应用传入的查询参数类型与表字段定义类型不匹配（如将字符串传入数值字段），导致优化器无法使用为该字段创建的B-tree索引，查询计划被迫退化为全表扫描。
- **OB-001** → **OB-004**: 全表扫描需要顺序读取表中的所有数据页，当表数据量较大时，I/O开销和CPU处理时间急剧增加，导致查询响应时间从毫秒级飙升至分钟级，触发应用超时告警。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发告警，显示核心交易系统的订单查询接口平均响应时间从平时的50ms左右异常升高至超过30秒，大量应用连接超时，用户投诉无法查询订单。

**观察到的现象**: OB-004

### 排查过程 [T+5m]

DBA登录主库，使用gsql连接数据库，首先检查当前活跃会话和慢查询。发现大量会话在执行同一条查询语句，状态为‘active’，且已运行较长时间。

**观察到的现象**: OB-004, OB-005

**执行的命令**:

```sql
gsql -d mydb -p 5432 -c "SELECT pid, usename, application_name, state, query, now() - query_start AS duration FROM pg_stat_activity WHERE state = 'active' AND query NOT LIKE '%pg_stat_activity%' ORDER BY duration DESC LIMIT 10;"
```

```sql
gsql -d mydb -p 5432 -c "SELECT * FROM dbe_perf.statement WHERE query like '%SELECT * FROM orders WHERE customer_id%' ORDER BY start_time DESC LIMIT 1;"
```

**关键发现**: 发现大量会话在执行 `SELECT * FROM orders WHERE customer_id = $1` 查询，参数 `$1` 的值在日志中显示为带引号的字符串（如 '10086'），而 `orders.customer_id` 字段定义为 `bigint`。这些查询的执行时间都已超过20秒。

**考虑的假设**: B1-RC-01, B1-RC-02, C4-RC-01
**排除的假设**: B1-RC-01（缺少必要索引）：检查表结构确认 `customer_id` 字段上存在索引 `idx_orders_customer_id`。, B1-RC-02（统计信息滞后）：对 `orders` 表执行 `ANALYZE` 后，问题依旧，排除统计信息问题。, C4-RC-01（磁盘I/O时延高）：检查 `iostat` 和数据库 `pg_stat_io` 视图，未发现磁盘I/O等待异常高的现象。

### 根因确认 [T+15m]

进一步分析具体查询的执行计划，以确认索引为何未被使用。

**确认根因**: D3-RC-03
**证据**: 使用 `EXPLAIN (ANALYZE, BUFFERS)` 对问题查询进行分析。当使用字符串参数 `'10086'` 时，执行计划显示为对 `orders` 表的 `Seq Scan`，过滤条件为 `(customer_id = '10086'::bigint)`，表明发生了隐式类型转换。当使用正确的数值参数 `10086` 时，执行计划显示为 `Index Scan using idx_orders_customer_id`。这证实了由于应用传入字符串参数，导致优化器无法直接使用索引，必须对 `customer_id` 列进行隐式转换，从而触发了全表扫描。

### 修复措施

修复应用层代码，确保传入查询参数的数据类型与数据库表字段定义严格一致。

**修复操作**:

- 立即联系应用开发团队，定位并修复发送查询的代码模块，将 `customer_id` 参数从字符串类型改为长整型（bigint）后再传入数据库。
- 作为临时缓解措施，在数据库会话级别为受影响的查询提示使用索引（但需注意GaussDB/openGauss对Hint的支持度），并建议开发团队尽快修复。
- 在数据库层面，考虑对 `orders` 表增加一个函数索引 `CREATE INDEX idx_orders_customer_id_text ON orders (cast(customer_id as text));` 以应对历史遗留的字符串参数查询（此方案需评估维护成本）。
