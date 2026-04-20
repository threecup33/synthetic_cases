# 因autovacuum配置不当导致核心交易表查询性能严重退化

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `B1-RC-03_EP-QRY_L1` |
| 生成模式 | direct |
| 根因 | B1-RC-03 — autovacuum被禁用或配置不当 |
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
  - `autovacuum` = `off`
  - `autovacuum_vacuum_scale_factor` = `0.5`
  - `maintenance_work_mem` = `64MB`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| B1-RC-03 | RC | autovacuum被禁用或配置不当 | root_cause |
| OB-007 | OB | 死元组比例超过阈值 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | surface |

### 因果边

- **B1-RC-03** → **OB-007**: autovacuum进程被禁用或配置的触发阈值过高，导致其无法及时清理UPDATE/DELETE操作产生的死元组，死元组在表中持续累积，比例远超正常水平。
- **OB-007** → **OB-004**: 表中存在大量死元组，导致对该表的查询（即使是基于索引的点查）需要扫描更多的数据页，增加了I/O开销和CPU处理时间，最终表现为查询响应时间显著升高。

## 诊断过程

### 告警触发 [T+0m]

DBA收到应用告警，核心交易系统的多个查询接口响应时间从平时的50ms左右飙升至2-5秒，部分前端页面超时。通过gsql连接到数据库，在dbe_perf.statement_history中确认相关SQL语句的执行时间确实异常升高。

**观察到的现象**: OB-004

### 排查过程 [T+10m]

首先检查是否存在锁等待或资源瓶颈。使用gsql查询dbe_perf.wait_events和pg_stat_activity，未发现明显的锁等待（OB-010）或大量活跃线程（OB-018）。系统负载（OB-017）和磁盘I/O（OB-028）均在正常范围。怀疑是执行计划突变（OB-003），但通过gsql执行EXPLAIN ANALYZE分析慢查询，发现执行计划本身稳定，但实际执行时扫描的行数远超预期。

**观察到的现象**: OB-007

**执行的命令**:

```sql
gsql -d postgres -c "SELECT query, state, wait_event FROM pg_stat_activity WHERE state != 'idle';"
```

```sql
gsql -d postgres -c "SELECT schemaname, relname, n_dead_tup, n_live_tup, round(n_dead_tup::numeric/(n_dead_tup+n_live_tup), 3) as dead_ratio FROM pg_stat_user_tables ORDER BY dead_ratio DESC LIMIT 10;"
```

```sql
gsql -d postgres -c "EXPLAIN (ANALYZE, BUFFERS) SELECT * FROM t_order WHERE order_id = 'xxx';"
```

**关键发现**: 发现核心交易表`t_order`的死元组比例（dead_ratio）高达0.45，远超10%的经验阈值。该表有约1000万行数据，其中死元组就有约450万。

**考虑的假设**: B1-RC-01, B1-RC-02, B1-RC-03
**排除的假设**: B1-RC-01（缺少必要索引）：查询使用了主键索引，执行计划显示是Index Scan，排除了全表扫描的可能。, B1-RC-02（统计信息滞后）：手动执行ANALYZE后，统计信息已更新，但查询性能未改善，排除了统计信息问题。

### 根因确认 [T+25m]

高死元组比例指向清理机制失效。检查autovacuum配置和运行状态。

**确认根因**: B1-RC-03
**证据**: 1. 通过gsql查询`show autovacuum;`返回`off`，确认autovacuum进程被全局禁用。2. 检查postgresql.conf历史备份，发现一周前的一次“性能调优”中，误将`autovacuum`参数设置为`off`，并大幅提高了`autovacuum_vacuum_scale_factor`至0.5，意图减少autovacuum开销。这导致即使autovacuum开启，也需要表中50%的行变为死元组才会触发清理，对于频繁更新的`t_order`表极不适用。

### 修复措施

重新启用并优化autovacuum配置，并立即对问题表进行手动清理。

**修复操作**:

- 使用gsql以超级用户连接，对`t_order`表执行手动VACUUM ANALYZE以快速回收空间并更新统计信息：`VACUUM (VERBOSE, ANALYZE) t_order;`
- 在线修改autovacuum参数（需重启生效或使用ALTER SYSTEM）：`gs_guc reload -D /gaussdb/data/dn1 -c "autovacuum=on" -c "autovacuum_vacuum_scale_factor=0.05" -c "autovacuum_vacuum_cost_delay=10ms"`
- 增加maintenance_work_mem以提升单次VACUUM效率：`gs_guc reload -D /gaussdb/data/dn1 -c "maintenance_work_mem=1GB"`
- 监控`t_order`表的死元组比例，确认其下降至正常水平（<5%）。应用查询响应时间恢复至正常范围。
