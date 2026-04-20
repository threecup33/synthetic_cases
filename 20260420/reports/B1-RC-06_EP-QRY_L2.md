# 业务高峰写入导致死元组堆积，引发全表扫描和查询响应时间飙升

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `B1-RC-06_EP-QRY_L2` |
| 生成模式 | direct |
| 根因 | B1-RC-06 — autovacuum清理速率追不上写入产生死元组速率 |
| 表象入口 | OB-004 — 查询响应时间异常升高 |
| 入口组 | EP-QRY |
| 复杂度等级 | L2 (score=4) |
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
  - `autovacuum_vacuum_cost_limit` = `200`
  - `autovacuum_max_workers` = `3`
  - `autovacuum_vacuum_scale_factor` = `0.2`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| B1-RC-06 | RC | autovacuum清理速率追不上写入产生死元组速率 | root_cause |
| OB-007 | OB | 死元组比例超过阈值 | intermediate |
| OB-001 | OB | 全表扫描（Seq Scan） | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | surface |

### 因果边

- **B1-RC-06** → **OB-007**: 由于业务写入量激增，产生了大量死元组，而autovacuum进程的清理速度（受限于autovacuum_vacuum_cost_limit、autovacuum_max_workers等参数）无法跟上死元组的产生速度，导致表上的死元组比例持续累积并超过健康阈值。
- **OB-007** → **OB-001**: 表上堆积了大量死元组，导致表的物理大小（包含有效数据和死元组）远大于有效数据量。当查询需要扫描该表时，即使存在索引，优化器基于膨胀后的表大小和过时的统计信息，可能错误地认为全表扫描的成本更低，从而选择了低效的执行计划。
- **OB-001** → **OB-004**: 执行计划选择了全表扫描，需要读取大量包含死元组的物理数据页，导致I/O负载剧增和CPU消耗增加。扫描大量无效数据使得查询执行时间显著变长，最终表现为应用端查询响应时间异常升高。

## 诊断过程

### 告警触发 [T+0m]

业务应用监控告警，多个核心查询接口响应时间从平均50ms飙升至5秒以上，部分查询超时，用户投诉激增。DBA通过监控大盘确认数据库主节点响应时间P99指标异常升高。

**观察到的现象**: OB-004

### 排查过程 [T+10m]

DBA登录主库，首先检查当前活跃会话和慢查询。发现多个会话长时间处于‘active’状态，执行计划显示为对某张大表的全表扫描。初步怀疑是索引失效或统计信息问题。

**观察到的现象**: OB-001, OB-005

**执行的命令**:

```sql
gsql -d postgres -c "SELECT pid, query_start, state, query FROM pg_stat_activity WHERE state='active' AND query NOT LIKE '%pg_stat_activity%' ORDER BY query_start LIMIT 10;"
```

```sql
gsql -d postgres -c "EXPLAIN (ANALYZE, BUFFERS) SELECT * FROM order_detail WHERE status = 'pending' AND create_time > now() - interval '1 hour';"
```

**关键发现**: 发现多个慢查询都在对`order_detail`表进行全表扫描（Seq Scan）。该表在`status`和`create_time`字段上建有联合索引，但执行计划未使用。

**考虑的假设**: B1-RC-01, B1-RC-02
**排除的假设**: B1-RC-01（缺少必要索引）：检查表结构确认索引存在。, B1-RC-02（统计信息滞后）：手动执行`ANALYZE order_detail;`后，查询计划仍未改变，排除统计信息过时问题。

### 根因确认 [T+30m]

排除索引和统计信息问题后，DBA怀疑表膨胀导致优化器误判。检查表的死元组比例和膨胀情况。同时回顾业务日志，发现近期有大规模数据导入和更新操作。

**执行的命令**:

```sql
gsql -d postgres -c "SELECT schemaname, relname, n_live_tup, n_dead_tup, round(n_dead_tup::numeric/(n_live_tup+n_dead_tup), 4) as dead_ratio FROM pg_stat_user_tables WHERE relname = 'order_detail';"
```

```sql
gsql -d postgres -c "SELECT schemaname, tablename, pg_size_pretty(pg_relation_size(schemaname||'.'||tablename)) as size, pg_size_pretty(pg_total_relation_size(schemaname||'.'||tablename)) as total_size FROM pg_tables WHERE tablename = 'order_detail';"
```

```sql
gsql -d postgres -c "SELECT * FROM pg_stat_all_tables WHERE relname = 'order_detail';"
```

```sql
gsql -d postgres -c "SHOW autovacuum_vacuum_cost_limit; SHOW autovacuum_max_workers;"
```

**确认根因**: B1-RC-06
**证据**: 关键证据：1. `order_detail`表的`n_dead_tup`高达1200万，`n_live_tup`为800万，死元组比例(`dead_ratio`)达到60%，远超10%的健康阈值（OB-007）。2. 表的物理大小(`total_size`)为50GB，而估算的有效数据大小远小于此，证实表严重膨胀。3. 检查`pg_stat_all_tables`，该表的`last_autovacuum`时间在2小时前，但`n_dead_tup`仍在快速增长，说明autovacuum清理速度跟不上业务高峰期的写入/更新速度。4. 确认`autovacuum_vacuum_cost_limit`为默认值200，`autovacuum_max_workers`为3，在写入密集型场景下清理速度受限。

### 修复措施

临时缓解与根本解决。

**修复操作**:

- 【临时措施】在业务低峰期，对`order_detail`表执行手动VACUUM FULL以立即回收空间并消除死元组：`gsql -d postgres -c "VACUUM FULL VERBOSE ANALYZE order_detail;"`。执行后查询计划恢复使用索引，响应时间恢复正常。
- 【根本解决】调整autovacuum相关参数，提升清理速率以适应业务写入模式：`gsql -d postgres -c "ALTER SYSTEM SET autovacuum_vacuum_cost_limit = 1000;"` 和 `gsql -d postgres -c "ALTER SYSTEM SET autovacuum_max_workers = 5;"`，然后重启数据库生效。
- 建议业务方将大批量更新操作改为分批执行，减少单次事务产生的死元组数量。
