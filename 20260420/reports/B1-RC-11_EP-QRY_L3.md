# 因统计信息失真导致订单查询全表扫描的慢SQL故障

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `B1-RC-11_EP-QRY_L3` |
| 生成模式 | direct |
| 根因 | B1-RC-11 — 统计信息采样偏差致数据分布判断失真 |
| 表象入口 | OB-004 — 查询响应时间异常升高 |
| 入口组 | EP-QRY |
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
  - `default_statistics_target` = `100`
  - `autovacuum` = `on`
  - `work_mem` = `64MB`
  - `shared_buffers` = `16GB`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| B1-RC-11 | RC | 统计信息采样偏差致数据分布判断失真 | root_cause |
| OB-006 | OB | 统计信息严重滞后 | intermediate |
| OB-003 | OB | 执行计划发生突变 | intermediate |
| OB-001 | OB | 全表扫描（Seq Scan） | intermediate |
| OB-028 | OB | 磁盘I/O等待率高（await持续高） | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | surface |

### 因果边

- **B1-RC-11** → **OB-006**: 由于统计信息采样比例（default_statistics_target）设置过低，且数据分布严重倾斜（如大部分数据集中在少数分区），导致自动收集的统计信息无法准确反映真实的数据分布，造成统计信息在数值上“新鲜”（last_analyze时间新），但内容上“滞后失真”。
- **OB-006** → **OB-003**: 优化器基于失真的统计信息（例如，错误地低估了某个高选择性过滤条件的行数）进行代价估算，导致其选择了一个次优的执行计划（例如，错误地选择了全表扫描而非索引扫描）。
- **OB-003** → **OB-001**: 次优的执行计划具体表现为对一张大表（例如订单表）进行了全表扫描，而原本应该使用的高效索引未被选中。
- **OB-001** → **OB-028**: 全表扫描需要从磁盘读取大量数据页，产生大量随机I/O，导致磁盘I/O队列堆积，await时间显著升高。
- **OB-028** → **OB-004**: 高磁盘I/O等待导致SQL语句执行过程中大部分时间在等待数据从磁盘加载，CPU空闲等待，整体查询响应时间因此异常升高，从毫秒级变为秒级甚至分钟级。

## 误导假设

### 假设 1: B1-RC-01 — 缺少必要索引

- 支持该假设的 OB: OB-001, OB-004
- 排除证据: 通过 gsql 连接到数据库，使用 `\d+ sales_orders` 命令检查表结构，确认在 `customer_id` 和 `order_date` 字段上存在复合索引 `idx_orders_customer_date`。进一步使用 `EXPLAIN (ANALYZE, BUFFERS) SELECT ...` 对慢查询进行分析，发现执行计划中确实列出了该索引，但优化器估算使用索引的成本高于全表扫描，因此未使用。这排除了索引缺失的可能性。

## 诊断过程

### 告警触发 [T+0m]

DBA收到应用团队告警，核心业务中‘查询用户近期订单’的API接口响应时间从平时的50ms左右飙升至15秒以上，大量请求超时，用户投诉激增。通过监控系统查看数据库节点指标，发现主库的查询平均响应时间（`pg_stat_database`视图）异常升高。

**观察到的现象**: OB-004

### 排查过程 [T+5m]

DBA首先登录主库，使用gsql检查当前活跃会话。发现多个会话在执行同一条SQL：`SELECT * FROM sales_orders WHERE customer_id = $1 AND order_date > CURRENT_DATE - INTERVAL '30 days' ORDER BY order_date DESC LIMIT 100;`，状态为‘active’，且已运行较长时间。检查系统资源，发现磁盘util和await很高，但CPU使用率正常。初步怀疑是执行计划问题或锁等待。

**观察到的现象**: OB-005, OB-028

**执行的命令**:

```sql
gsql -d mydb -c "SELECT pid, query_start, state, query FROM pg_stat_activity WHERE state='active' AND query NOT LIKE '%pg_stat_activity%' ORDER BY query_start;"
```

```sql
gsql -d mydb -c "SELECT * FROM dbe_perf.statement WHERE query like '%sales_orders%customer_id%' ORDER BY total_time DESC LIMIT 5;"
```

```sql
iostat -x 1 5
```

**关键发现**: 发现多个会话卡在同一条查询上。`dbe_perf.statement` 显示该语句历史平均执行时间很短，但当前实例的执行时间极长。iostat显示磁盘sdb的await持续在150ms以上，util接近100%。

**考虑的假设**: B1-RC-01, B1-RC-11, B1-RC-02
**排除的假设**: B1-RC-01 (通过检查表索引结构排除，见red_herrings)

### 根因确认 [T+25m]

为了确认执行计划，DBA在测试环境使用一个典型的customer_id执行EXPLAIN ANALYZE。发现优化器选择了对sales_orders表进行全表扫描（Seq Scan），而放弃了可用的索引。检查表的统计信息，发现last_analyze就在几小时前，并非陈旧。但进一步分析数据特征：sales_orders表按月份分区，大部分活跃用户（customer_id在特定范围）的订单集中分布在最近两个分区，数据倾斜严重。怀疑统计信息采样未能捕获这种倾斜。手动对目标分区执行`ANALYZE VERBOSE sales_orders`并提高采样比例后，再次执行EXPLAIN，优化器正确选择了索引扫描，代价估算与实际行数匹配。

**执行的命令**:

```sql
gsql -d mydb -c "EXPLAIN (ANALYZE, BUFFERS) SELECT * FROM sales_orders WHERE customer_id = 12345 AND order_date > CURRENT_DATE - INTERVAL '30 days' ORDER BY order_date DESC LIMIT 100;"
```

```sql
gsql -d mydb -c "SELECT schemaname, tablename, attname, null_frac, n_distinct, most_common_vals, most_common_freqs FROM pg_stats WHERE tablename = 'sales_orders' AND attname IN ('customer_id', 'order_date');"
```

```sql
gsql -d mydb -c "SELECT count(*) FROM sales_orders WHERE customer_id = 12345;"
```

```sql
gsql -d mydb -c "ANALYZE VERBOSE sales_orders;"
```

```sql
gsql -d mydb -c "SET default_statistics_target=1000; ANALYZE sales_orders;"
```

**确认根因**: B1-RC-11
**证据**: 1. 执行计划突变（OB-003）：从索引扫描变为全表扫描（OB-001）。2. 统计信息时间戳新鲜但内容失真（OB-006）：`pg_stats`中customer_id的`most_common_vals`未包含导致慢查询的特定值（如12345），其频率被严重低估。3. 提高`default_statistics_target`并重新ANALYZE后，统计信息中包含了关键值的更准确频率，优化器随即生成了正确的索引扫描计划，查询性能恢复正常。这证实根因是默认的统计信息采样不足以刻画严重倾斜的数据分布，导致优化器代价计算错误。

### 修复措施

1. 立即对受影响的sales_orders表执行手动分析，并临时提高采样精度以快速恢复业务。2. 评估后，修改该表的默认统计信息目标：`ALTER TABLE sales_orders ALTER COLUMN customer_id SET STATISTICS 1000;`，并更新自动化分析作业脚本，对该表使用更高的分析比例。3. 考虑对数据倾斜严重的列建立扩展统计信息（CREATE STATISTICS）以帮助优化器。4. 将此次案例纳入监控，对关键大表的统计信息准确性（估算行数 vs 实际行数）增加定期检查。

**修复操作**:

- 对sales_orders表执行`SET default_statistics_target=1000; ANALYZE sales_orders;`
- 修改表列统计信息目标：`ALTER TABLE sales_orders ALTER COLUMN customer_id SET STATISTICS 1000;`
- 将更新后的ANALYZE命令加入日常维护脚本
