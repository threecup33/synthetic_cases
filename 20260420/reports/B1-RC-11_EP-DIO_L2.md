# 统计信息采样偏差导致全表扫描激增，引发磁盘I/O等待率告警

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `B1-RC-11_EP-DIO_L2` |
| 生成模式 | direct |
| 根因 | B1-RC-11 — 统计信息采样偏差致数据分布判断失真 |
| 表象入口 | OB-028 — 磁盘I/O等待率高（await持续高） |
| 入口组 | EP-DIO |
| 复杂度等级 | L2 (score=5) |
| 链路深度 | 3 |
| 涉及 OB 数 | 3 |
| 误导假设数 | 0 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 主备
- 节点数: 2
- 数据库版本: openGauss 5.0.0
- 关键配置:
  - `autovacuum` = `on`
  - `autovacuum_analyze_threshold` = `50`
  - `autovacuum_analyze_scale_factor` = `0.1`
  - `default_statistics_target` = `100`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| B1-RC-11 | RC | 统计信息采样偏差致数据分布判断失真 | root_cause |
| OB-001 | OB | 全表扫描（Seq Scan） | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | intermediate |
| OB-028 | OB | 磁盘I/O等待率高（await持续高） | surface |

### 因果边

- **B1-RC-11** → **OB-001**: 由于统计信息采样偏差，优化器误判了数据分布，认为某列的值高度集中，使用索引过滤效率不高，从而错误地选择了全表扫描的执行计划。
- **OB-001** → **OB-004**: 全表扫描需要读取大量数据页，导致单个查询的物理I/O和CPU消耗显著增加，使得查询响应时间从毫秒级上升到秒级甚至分钟级。
- **OB-004** → **OB-028**: 大量并发执行的慢查询（全表扫描）持续产生高强度的随机I/O请求，超过了存储子系统的处理能力，导致磁盘I/O队列堆积，平均等待时间（await）持续升高。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发磁盘I/O等待率（await）持续超过50ms的告警，对应数据库主节点。同时，业务系统反馈多个核心查询响应变慢。

**观察到的现象**: OB-028

### 排查过程 [T+10m]

登录主节点，首先检查系统资源。使用iostat确认磁盘await指标持续高位。在数据库内部，检查当前活跃会话和慢查询。

**观察到的现象**: OB-004, OB-018

**执行的命令**:

```sql
iostat -x 1
```

```sql
gsql -d postgres -c "SELECT pid, query_start, state, query FROM dbe_perf.session WHERE state='active' ORDER BY query_start;"
```

```sql
gsql -d postgres -c "SELECT query, calls, total_time, rows FROM dbe_perf.statement ORDER BY total_time DESC LIMIT 10;"
```

**关键发现**: iostat显示磁盘await高达80ms。dbe_perf.session显示大量活跃查询在执行同一个模式：对表`orders`的查询。dbe_perf.statement显示该查询的平均执行时间从平时的10ms激增到5s，调用次数很高。

**考虑的假设**: B1-RC-01, B1-RC-02, B1-RC-11
**排除的假设**: B1-RC-01（缺少必要索引）：检查发现表`orders`在查询条件列`customer_id`和`status`上存在复合索引。, B1-RC-02（autoanalyze未执行）：检查`pg_stat_all_tables`，发现表`orders`的`last_analyze`和`last_autoanalyze`时间均在几小时前，autoanalyze工作正常。

### 根因确认 [T+30m]

怀疑是执行计划问题。获取问题查询的当前执行计划，并与历史正常计划对比。同时，检查该表的统计信息详情。

**执行的命令**:

```sql
gsql -d postgres -c "EXPLAIN (ANALYZE, BUFFERS) SELECT * FROM orders WHERE customer_id = 12345 AND status = 'SHIPPED';"
```

```sql
gsql -d postgres -c "SELECT schemaname, tablename, attname, n_distinct, most_common_vals, most_common_freqs FROM pg_stats WHERE tablename = 'orders' AND attname IN ('customer_id', 'status');"
```

```sql
gsql -d postgres -c "SELECT reltuples, relpages FROM pg_class WHERE relname = 'orders';"
```

```sql
gsql -d postgres -c "SELECT count(*) FROM orders WHERE customer_id = 12345 AND status = 'SHIPPED';"
```

```sql
gsql -d postgres -c "SELECT count(*) FROM orders TABLESAMPLE SYSTEM (1);"
```

**确认根因**: B1-RC-11
**证据**: 1. 执行计划显示优化器选择了全表扫描（Seq Scan），预估行数仅为几百行，但实际执行返回了数十万行。
2. 查询`pg_stats`发现，对于`status='SHIPPED'`，统计信息显示其频率（most_common_freqs）极高，接近1.0，导致优化器认为几乎所有行都满足此条件，使用索引不划算。
3. 实际对表进行采样计数和全表计数对比，发现`status='SHIPPED'`的实际频率远低于统计信息所示。这是因为最近一次`ANALYZE`采样时，恰逢一批历史数据迁移，`status`值高度集中于`SHIPPED`，造成了严重的采样偏差。优化器基于失真的统计信息，生成了错误的执行计划。

### 修复措施

手动更新统计信息，并考虑调整统计信息收集策略。

**修复操作**:

- 在业务低峰期，对表`orders`执行手动`ANALYZE`，使用更大的采样比例：`gsql -d postgres -c "ANALYZE VERBOSE orders;"`。
- 观察执行计划是否恢复为使用索引扫描。
- 评估后，适当增大该表的`STATISTICS`目标值：`gsql -d postgres -c "ALTER TABLE orders ALTER COLUMN status SET STATISTICS 500;"`，以便收集更详细的MCV列表。
- 考虑对数据分布可能发生剧变的关键表，在批量操作后安排手动`ANALYZE`。
