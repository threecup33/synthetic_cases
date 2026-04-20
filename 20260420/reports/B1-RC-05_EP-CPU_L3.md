# 索引膨胀引发全表扫描，导致CPU持续高负载

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `B1-RC-05_EP-CPU_L3` |
| 生成模式 | direct |
| 根因 | B1-RC-05 — 索引长期未REINDEX维护 |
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
  - `shared_buffers` = `32GB`
  - `work_mem` = `64MB`
  - `maintenance_work_mem` = `2GB`
  - `autovacuum` = `on`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| B1-RC-05 | RC | 索引长期未REINDEX维护 | root_cause |
| OB-008 | OB | 索引bloat ratio过高 | intermediate |
| OB-001 | OB | 全表扫描（Seq Scan） | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | intermediate |
| OB-018 | OB | pg_stat_activity显示大量active查询 | intermediate |
| OB-016 | OB | CPU使用率持续超过90% | surface |

### 因果边

- **B1-RC-05** → **OB-008**: 由于索引长期未进行REINDEX维护，导致索引页内存在大量死元组和碎片，索引物理大小膨胀，有效数据密度降低，索引扫描效率下降。
- **OB-008** → **OB-001**: 索引膨胀导致其B-Tree结构深度增加，随机I/O增多，优化器估算的索引扫描成本（cost）远高于实际值，从而错误地选择了全表扫描作为执行计划。
- **OB-001** → **OB-004**: 原本可以通过高效索引定位少量数据的查询，被迫进行全表扫描，需要读取和处理的数据量剧增，导致单个查询的响应时间显著变长。
- **OB-004** → **OB-018**: 大量慢查询（全表扫描）长时间运行不结束，持续占用数据库连接和会话资源，导致pg_stat_activity视图中active状态的会话数居高不下。
- **OB-018** → **OB-016**: 大量并发的全表扫描操作需要CPU资源来遍历和过滤海量数据行，导致数据库进程的CPU使用率持续处于高位，系统整体CPU使用率超过90%。

## 误导假设

### 假设 1: B1-RC-01 — 缺少必要索引

- 支持该假设的 OB: OB-001, OB-004
- 排除证据: 通过查询 `pg_catalog.pg_indexes` 和 `dbe_perf.statement` 视图，确认相关慢查询SQL语句所涉及的表上存在对应的索引定义。使用 `EXPLAIN (ANALYZE, BUFFERS)` 分析慢查询，发现执行计划中确实列出了相关索引，但优化器估算其成本过高而选择了全表扫描，这排除了‘索引缺失’的可能性。

## 诊断过程

### 告警触发 [T+0m]

监控平台触发CPU使用率告警，显示数据库主节点CPU使用率持续超过95%，持续时间超过15分钟。登录服务器使用top命令确认，`gaussdb` 进程占用CPU资源最高。

**观察到的现象**: OB-016

### 排查过程 [T+10m]

首先排查当前活跃会话，识别高负载来源。然后分析慢查询，检查执行计划。初步怀疑是缺少索引导致全表扫描。

**观察到的现象**: OB-018, OB-001, OB-004

**执行的命令**:

```sql
gsql -d postgres -c "SELECT pid, query_start, state, query FROM pg_stat_activity WHERE state='active' ORDER BY query_start;"
```

```sql
gsql -d postgres -c "SELECT schemaname, relname, indexrelname, pg_relation_size(indexrelid) as index_size FROM pg_catalog.pg_stat_user_indexes WHERE schemaname NOT LIKE 'pg_%' ORDER BY idx_scan ASC LIMIT 10;"
```

```sql
gsql -d mydb -c "EXPLAIN (ANALYZE, BUFFERS) SELECT * FROM order_detail WHERE user_id = 12345 AND create_time > '2024-01-01';"
```

**关键发现**: 1. `pg_stat_activity` 显示大量活跃查询，状态为‘active’，查询内容多为针对 `order_detail` 表的点查和范围查询。2. 对其中一个典型慢查询进行 `EXPLAIN ANALYZE`，发现其执行计划为 `Seq Scan on order_detail`，尽管该表在 `(user_id, create_time)` 上存在复合索引。优化器估算的索引扫描成本（~1500）远高于全表扫描成本（~800）。

**考虑的假设**: B1-RC-01
**排除的假设**: B1-RC-01：因为检查确认相关索引已存在，只是未被使用。

### 根因确认 [T+30m]

排除索引缺失后，深入分析索引本身的状态。检查索引的物理大小、膨胀率以及统计信息。

**确认根因**: B1-RC-05
**证据**: 使用以下命令检查 `order_detail` 表上关键索引的膨胀情况：`gsql -d mydb -c "SELECT schemaname, tablename, indexname, pg_relation_size(indexname::regclass) as index_size, (pg_relation_size(indexname::regclass) / (SELECT pg_relation_size(oid) FROM pg_class WHERE relname='order_detail'))::numeric(5,2) as index_table_ratio FROM pg_catalog.pg_indexes WHERE tablename = 'order_detail';"` 发现 `idx_order_detail_user_time` 索引大小达到 45GB，而表本身大小为 60GB，索引/表大小比高达 0.75，极不正常。进一步使用 `dbe_perf.stat_user_indexes` 查看该索引的扫描次数 (`idx_scan`) 极低，而 `pg_stat_all_tables` 显示该表更新频繁 (`n_tup_upd`, `n_tup_del` 很高)。结合 `autovacuum` 日志，确认该索引因长期未进行 `REINDEX`，内部碎片和死元组堆积严重，导致索引扫描效率低下，优化器弃用。

### 修复措施

在业务低峰期，对膨胀的索引执行REINDEX操作，并考虑调整autovacuum相关参数以更积极地清理索引。

**修复操作**:

- 在维护窗口，使用 `gsql -d mydb -c "REINDEX INDEX CONCURRENTLY idx_order_detail_user_time;"` 在线重建索引。
- 监控重建过程中的CPU和I/O使用情况。
- 重建完成后，再次执行原慢查询，`EXPLAIN ANALYZE` 显示执行计划变回 `Index Scan using idx_order_detail_user_time`，响应时间从秒级降至毫秒级。
- 制定定期索引健康检查计划，将索引膨胀率监控纳入日常巡检。
