# 核心交易表索引膨胀导致查询性能骤降

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `B1-RC-05_EP-QRY_L1` |
| 生成模式 | direct |
| 根因 | B1-RC-05 — 索引长期未REINDEX维护 |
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
  - `maintenance_work_mem` = `1GB`
  - `autovacuum` = `on`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| B1-RC-05 | RC | 索引长期未REINDEX维护 | root_cause |
| OB-008 | OB | 索引bloat ratio过高 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | surface |

### 因果边

- **B1-RC-05** → **OB-008**: 由于长期未对索引进行REINDEX维护，索引页内存在大量死元组和碎片，导致索引物理大小（pg_relation_size）远大于其逻辑大小（pg_indexes_size估算），索引膨胀率（bloat ratio）显著升高。
- **OB-008** → **OB-004**: 高度膨胀的索引导致查询时需要扫描的物理索引页数量剧增，I/O开销显著上升，同时索引树结构可能不再最优，遍历效率下降，最终导致原本高效的索引扫描查询响应时间异常升高。

## 诊断过程

### 告警触发 [T+0m]

DBA收到应用告警，核心交易系统的多个关键查询（如根据订单ID查询详情）响应时间从平时的10ms内飙升至2-3秒，导致用户界面超时和投诉。通过gsql连接到主库，在dbe_perf.statement_history中确认了相关SQL的执行时间异常升高。

**观察到的现象**: OB-004

### 排查过程 [T+15m]

首先检查执行计划，确认查询确实走了预期的索引（idx_order_id）。但执行计划显示索引扫描的代价（cost）和预估行数（rows）与实际执行时间严重不符。检查系统负载，CPU和I/O均未达到瓶颈。怀疑是索引本身效率问题。

**观察到的现象**: OB-004

**执行的命令**:

```sql
gsql -d postgres -c "SET current_schema = trade_schema; EXPLAIN (ANALYZE, BUFFERS) SELECT * FROM orders WHERE order_id = '123456';"
```

```sql
gsql -d postgres -c "SELECT schemaname, tablename, indexname, idx_scan, idx_tup_read, idx_tup_fetch FROM pg_stat_user_indexes WHERE indexrelname = 'idx_order_id';"
```

```sql
gsql -d postgres -c "SELECT pg_size_pretty(pg_relation_size('idx_order_id')) as phys_size;"
```

```sql
gsql -d postgres -c "SELECT pg_size_pretty(pg_indexes_size('orders')) as total_idx_size;"
```

**关键发现**: 执行计划显示为Index Scan using idx_order_id，但实际执行时间远高于优化器预估。pg_stat_user_indexes显示该索引扫描次数（idx_scan）极高。索引物理大小（phys_size）为1.2GB，而通过pg_indexes_size估算的逻辑大小远小于此值，暗示索引膨胀。

**考虑的假设**: B1-RC-01, B1-RC-02, B1-RC-05
**排除的假设**: B1-RC-01（查询已走索引），B1-RC-02（统计信息最近已更新，且执行计划未显示统计信息偏差导致的误判）

### 根因确认 [T+30m]

使用GaussDB/openGauss内置函数进一步计算索引膨胀率，确认索引膨胀严重。追溯运维记录，发现该表频繁进行UPDATE和DELETE操作（标记订单状态），但从未对该索引执行过REINDEX操作。

**确认根因**: B1-RC-05
**证据**: 执行命令：`SELECT schemaname, tablename, indexname, (pg_relation_size(indexrelid) - (pg_total_relation_size(indexrelid) - pg_relation_size(indexrelid))) / pg_relation_size(indexrelid)::float * 100 as bloat_ratio_pct FROM pg_stat_user_indexes WHERE indexrelname = 'idx_order_id';` 结果显示bloat_ratio_pct超过65%。结合历史运维记录，确认idx_order_id索引自创建以来从未进行REINDEX维护，是导致其严重膨胀和查询性能退化的根本原因。

### 修复措施

在业务低峰期，对膨胀的索引执行REINDEX操作，并制定定期的索引维护计划。

**修复操作**:

- 在备库验证命令：`gsql -d postgres -c "REINDEX INDEX CONCURRENTLY trade_schema.idx_order_id;"` （使用CONCURRENTLY避免锁表，GaussDB/openGauss支持）。
- 主备切换后，在原主库（现备库）执行同样的REINDEX操作。
- 将关键业务表的索引REINDEX纳入月度维护窗口。
