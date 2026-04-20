# 核心业务订单查询因缺少复合索引导致全表扫描，响应时间从毫秒级恶化至分钟级

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `B1-RC-01_EP-QRY_L1` |
| 生成模式 | direct |
| 根因 | B1-RC-01 — 缺少必要索引 |
| 表象入口 | OB-004 — 查询响应时间异常升高 |
| 入口组 | EP-QRY |
| 复杂度等级 | L2 (score=3) |
| 链路深度 | 2 |
| 涉及 OB 数 | 2 |
| 误导假设数 | 0 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 主备
- 节点数: 3
- 数据库版本: GaussDB 6.0
- 关键配置:
  - `shared_buffers` = `32GB`
  - `work_mem` = `64MB`
  - `maintenance_work_mem` = `2GB`
  - `max_connections` = `1000`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| B1-RC-01 | RC | 缺少必要索引 | root_cause |
| OB-001 | OB | 全表扫描（Seq Scan） | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | surface |

### 因果边

- **B1-RC-01** → **OB-001**: 由于表`t_order`缺少对`customer_id`和`order_date`字段的复合索引，当查询条件包含这两个字段时，优化器无法选择索引扫描，只能退而求其次选择全表扫描。
- **OB-001** → **OB-004**: 对包含数千万行数据的`t_order`表进行全表扫描，需要顺序读取大量数据页，导致I/O开销巨大，查询执行时间从毫秒级飙升至分钟级，响应时间异常升高。

## 诊断过程

### 告警触发 [T+0m]

DBA收到应用监控告警，核心业务‘订单历史查询’接口平均响应时间从平日的50ms左右飙升至超过2分钟，大量请求超时，用户投诉激增。通过gsql连接到数据库，在`pg_stat_activity`中观察到大量状态为‘active’的该类型查询语句。

**观察到的现象**: OB-004

### 排查过程 [T+5m]

首先检查数据库整体负载和资源使用情况，排除系统级瓶颈。然后聚焦于问题SQL语句本身，分析其执行计划。

**观察到的现象**: OB-001, OB-004

**执行的命令**:

```sql
gsql -d mydb -c "SELECT pid, query, state, now() - xact_start AS duration FROM pg_stat_activity WHERE query LIKE '%t_order%customer_id%order_date%' AND state = 'active';"
```

```sql
gsql -d mydb -c "SELECT datname, usename, application_name, client_addr FROM pg_stat_activity WHERE query LIKE '%t_order%customer_id%order_date%' AND state = 'active';"
```

```sql
gsql -d mydb -c "EXPLAIN (ANALYZE, BUFFERS) SELECT * FROM t_order WHERE customer_id = 12345 AND order_date >= '2024-01-01' ORDER BY order_date DESC LIMIT 100;"
```

```sql
gsql -d mydb -c "SELECT schemaname, tablename, indexname FROM pg_indexes WHERE tablename = 't_order';"
```

```sql
gsql -d mydb -c "SELECT schemaname, relname, n_live_tup, n_dead_tup, last_autovacuum, last_autoanalyze FROM pg_stat_user_tables WHERE relname = 't_order';"
```

**关键发现**: 1. 系统级CPU、内存、I/O使用率均正常，未发现瓶颈。2. 问题SQL的执行计划显示为`Seq Scan on t_order`，扫描了全表约5000万行数据，执行时间超过120秒。3. 检查`t_order`表的索引，发现仅有主键索引`order_id_pk`，缺少针对`customer_id`和`order_date`的复合索引。4. 表的统计信息近期已更新，`last_autoanalyze`为几小时前。

**考虑的假设**: B1-RC-01, B1-RC-02, B1-RC-04
**排除的假设**: B1-RC-02：统计信息`last_autoanalyze`时间很近，采样率默认，判断统计信息未过时。, B1-RC-04：执行计划中未出现`temp files`或`Disk`字样，且`work_mem`配置足够处理LIMIT 100的排序，排除内存不足导致磁盘排序。

### 根因确认 [T+20m]

结合执行计划和索引现状，确认性能问题的根本原因。

**确认根因**: B1-RC-01
**证据**: 1. `EXPLAIN`输出明确显示执行计划为`Seq Scan`。2. `pg_indexes`查询结果证实`t_order`表上不存在`(customer_id, order_date)`或类似组合的索引。3. 业务查询模式（按客户和时间范围筛选并排序）与缺失的索引列高度匹配。综合判断，缺少必要的复合索引是导致优化器被迫选择全表扫描，进而引发查询响应时间异常升高的根本原因。

### 修复措施

为问题表创建合适的复合索引，并验证效果。

**修复操作**:

- 在业务低峰期，使用gsql执行创建索引命令：`CREATE INDEX CONCURRENTLY idx_t_order_customer_date ON t_order(customer_id, order_date DESC);`
- 索引创建完成后，再次执行`EXPLAIN (ANALYZE)`验证，确认执行计划已变为`Index Scan using idx_t_order_customer_date`，执行时间恢复至毫秒级。
- 通知应用团队验证接口性能，确认响应时间恢复正常。
