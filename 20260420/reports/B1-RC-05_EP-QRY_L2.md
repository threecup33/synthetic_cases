# 核心交易表索引膨胀导致查询性能急剧下降

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `B1-RC-05_EP-QRY_L2` |
| 生成模式 | direct |
| 根因 | B1-RC-05 — 索引长期未REINDEX维护 |
| 表象入口 | OB-004 — 查询响应时间异常升高 |
| 入口组 | EP-QRY |
| 复杂度等级 | L1 (score=4) |
| 链路深度 | 3 |
| 涉及 OB 数 | 3 |
| 误导假设数 | 0 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 主备
- 节点数: 2
- 数据库版本: openGauss 5.0.0
- 关键配置:
  - `maintenance_work_mem` = `64MB`
  - `autovacuum` = `on`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| B1-RC-05 | RC | 索引长期未REINDEX维护 | root_cause |
| OB-008 | OB | 索引bloat ratio过高 | intermediate |
| OB-001 | OB | 全表扫描（Seq Scan） | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | surface |

### 因果边

- **B1-RC-05** → **OB-008**: 由于索引长期未进行REINDEX维护，索引页中积累了大量的死元组和空闲空间，导致索引物理大小远大于其逻辑大小，索引膨胀率（bloat ratio）显著升高。
- **OB-008** → **OB-001**: 索引膨胀导致其B-Tree结构深度增加，叶子节点分散，随机I/O增多，查询单行数据的成本急剧上升。当优化器基于统计信息计算成本时，发现使用膨胀索引的成本估算值超过了顺序扫描全表的成本，因此放弃了使用索引，转而选择全表扫描。
- **OB-001** → **OB-004**: 原本可以通过高效索引点查或范围扫描完成的查询，现在被迫进行全表扫描，需要读取和处理的数据量从几行激增到数百万行，导致查询的物理I/O和CPU消耗大幅增加，响应时间从毫秒级恶化到秒级甚至分钟级。

## 诊断过程

### 告警触发 [T+0m]

DBA收到应用告警和用户投诉，核心交易系统的订单查询接口响应时间从平时的50ms左右飙升到5-10秒，大量请求超时。通过监控系统查看数据库负载，发现该时段CPU使用率和磁盘I/O均有明显上升，但未达到瓶颈。

**观察到的现象**: OB-004

### 排查过程 [T+10m]

DBA登录主库，使用gsql连接数据库，首先检查当前活跃会话和慢查询。发现大量会话在执行同一条根据`order_id`查询订单详情的SQL，且执行计划异常。

**观察到的现象**: OB-001

**执行的命令**:

```sql
gsql -d postgres -c "SELECT pid, query, state, now() - query_start AS duration FROM dbe_perf.session WHERE query LIKE '%FROM orders WHERE order_id%' AND state = 'active';"
```

```sql
gsql -d postgres -c "EXPLAIN (ANALYZE, BUFFERS) SELECT * FROM orders WHERE order_id = '123456789';"
```

**关键发现**: 执行计划显示，对`orders`表的查询没有使用主键索引`pk_orders`，而是进行了全表扫描（Seq Scan）。表`orders`有约1000万行数据，全表扫描导致查询时间长达8秒。`order_id`字段上确实存在主键索引。

**考虑的假设**: B1-RC-01, B1-RC-02
**排除的假设**: B1-RC-01（缺少必要索引）：检查确认`orders`表在`order_id`上存在主键索引`pk_orders`，假设不成立。, B1-RC-02（统计信息滞后）：手动执行`ANALYZE orders;`后再次查看执行计划，优化器依然选择全表扫描，排除统计信息过时问题。

### 根因确认 [T+25m]

既然索引存在且统计信息最新，优化器仍不用索引，怀疑索引本身出了问题。检查索引的大小和健康度。

**执行的命令**:

```sql
gsql -d postgres -c "SELECT schemaname, tablename, indexname, pg_relation_size(indexname::regclass) as index_size FROM pg_catalog.pg_indexes WHERE tablename = 'orders';"
```

```sql
gsql -d postgres -c "SELECT nspname, relname as index_name, round(100 * pg_relation_size(indexrelid) / pg_relation_size(indrelid)) / 100 as index_to_table_ratio, (pg_stat_get_dead_tuples(indrelid)) as table_dead_tuples FROM pg_catalog.pg_class c JOIN pg_catalog.pg_namespace n ON n.oid = c.relnamespace JOIN pg_catalog.pg_index i ON i.indexrelid = c.oid WHERE c.relkind = 'i' AND i.indrelid = 'orders'::regclass;"
```

```sql
gsql -d postgres -c "\di+ pk_orders"
```

**确认根因**: B1-RC-05
**证据**: 发现主键索引`pk_orders`的物理大小异常巨大，达到了约1.5GB，而表本身大小约为2GB，索引与表大小比高达75%。通常该比值应在10%-20%左右。进一步查询`pg_stat_all_indexes`发现该索引的扫描次数近期骤降，而`pg_stat_all_tables`显示该表的顺序扫描次数暴增。这表明索引因严重膨胀（Bloat）导致查询效率极低，优化器评估其成本后弃用。该表业务繁忙，长期有UPDATE/DELETE操作，但从未执行过`REINDEX`操作。

### 修复措施

在业务低峰期，对膨胀的索引进行重建，恢复其查询效率。

**修复操作**:

- 在业务低峰期（如凌晨），使用`REINDEX INDEX CONCURRENTLY pk_orders;`在线重建主键索引，以最小化业务影响。
- 索引重建后，`pk_orders`大小缩减至约200MB。
- 验证关键查询的执行计划，确认优化器重新使用了索引点查，查询响应时间恢复至毫秒级。
- 将`REINDEX`操作纳入定期数据库维护计划，对核心表的高更新索引设定维护窗口。
