# 高并发写入致autovacuum滞后，死元组堆积引发磁盘空间告警

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `B1-RC-06_EP-DSK_L3` |
| 生成模式 | direct |
| 根因 | B1-RC-06 — autovacuum清理速率追不上写入产生死元组速率 |
| 表象入口 | OB-024 — 磁盘使用率超过阈值 |
| 入口组 | EP-DSK |
| 复杂度等级 | L2 (score=7) |
| 链路深度 | 4 |
| 涉及 OB 数 | 5 |
| 误导假设数 | 1 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 主备
- 节点数: 3
- 数据库版本: openGauss 5.0.0
- 关键配置:
  - `autovacuum` = `on`
  - `autovacuum_vacuum_cost_limit` = `200`
  - `autovacuum_vacuum_cost_delay` = `20ms`
  - `maintenance_work_mem` = `64MB`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| B1-RC-06 | RC | autovacuum清理速率追不上写入产生死元组速率 | root_cause |
| OB-007 | OB | 死元组比例超过阈值 | intermediate |
| OB-003 | OB | 执行计划发生突变 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | intermediate |
| OB-028 | OB | 磁盘I/O等待率高（await持续高） | intermediate |
| OB-024 | OB | 磁盘使用率超过阈值 | surface |

### 因果边

- **B1-RC-06** → **OB-007**: 由于业务持续高并发写入，产生大量死元组，而autovacuum进程因配置的清理速度（autovacuum_vacuum_cost_limit）过低，无法及时清理，导致死元组比例持续累积并超过阈值。
- **OB-007** → **OB-003**: 表中死元组比例过高，导致优化器基于统计信息估算的行数严重失真。对于需要扫描大量行的查询，优化器可能错误地选择全表扫描而非索引扫描，因为索引扫描的成本被高估（需要回表访问大量无效的死元组），从而引发执行计划突变。
- **OB-003** → **OB-004**: 执行计划从高效的索引扫描突变为低效的全表扫描，导致查询需要读取和处理的数据量剧增，查询响应时间显著升高。
- **OB-004** → **OB-028**: 大量查询因执行计划劣化而进行全表扫描，产生了远超正常水平的磁盘I/O请求，导致磁盘队列堆积，I/O等待时间（await）持续处于高位。
- **OB-028** → **OB-024**: 高I/O等待导致系统整体处理能力下降，包括autovacuum在内的后台进程I/O效率也受到影响，进一步加剧了死元组清理的滞后。同时，未被清理的死元组占据的物理空间无法被回收，表文件持续膨胀，最终导致磁盘使用率超过告警阈值。

## 误导假设

### 假设 1: B1-RC-01 — 缺少必要索引

- 支持该假设的 OB: OB-003, OB-004
- 排除证据: DBA检查了慢查询对应的表，使用 `\d+ table_name` 命令确认相关查询字段上已存在索引。进一步使用 `EXPLAIN (ANALYZE, BUFFERS)` 分析历史正常执行的SQL，发现其过去一直使用索引扫描，排除了缺少索引的可能性。执行计划突变是近期现象，而非一直缺失索引。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发磁盘使用率告警，显示主库（Primary）数据盘使用率超过85%阈值，且过去24小时持续快速上升。

**观察到的现象**: OB-024

### 排查过程 [T+15m]

DBA登录主库，首先检查数据库总体大小和表空间使用情况，确认是业务数据库文件膨胀。同时发现应用侧反馈多个核心查询响应变慢。

**观察到的现象**: OB-004, OB-027

**执行的命令**:

```sql
gsql -d postgres -c "SELECT pg_database_size('业务库名');"
```

```sql
gsql -d 业务库名 -c "SELECT schemaname, tablename, pg_total_relation_size(schemaname||'.'||tablename) as size FROM pg_tables WHERE schemaname NOT IN ('pg_catalog', 'information_schema') ORDER BY size DESC LIMIT 5;"
```

**关键发现**: 业务库总大小在过去一周增长了约40%。最大的几张表均为核心交易表。`dbe_perf.statement` 视图显示，涉及这些大表的多个查询平均响应时间（avg_time_ms）在过去几小时增长了5倍以上。

**考虑的假设**: B1-RC-01
**排除的假设**: B1-RC-01 (通过检查表索引结构排除)

### 排查过程 [T+45m]

分析慢查询的执行计划。检查系统I/O状态和锁等待情况。

**观察到的现象**: OB-003, OB-028

**执行的命令**:

```sql
gsql -d 业务库名 -c "EXPLAIN (ANALYZE, BUFFERS) SELECT ... FROM 大表 WHERE ...;"
```

```sql
iostat -x 1 5
```

```sql
gsql -d postgres -c "SELECT * FROM dbe_perf.wait_events WHERE wait_status='active';"
```

**关键发现**: 关键查询的执行计划从之前的索引扫描（Index Scan）变成了全表扫描（Seq Scan）。iostat显示磁盘`await`指标持续在100ms以上，远高于正常值（<20ms）。未发现严重的锁等待。

### 根因确认 [T+70m]

深入检查表膨胀和autovacuum状态。

**执行的命令**:

```sql
gsql -d 业务库名 -c "SELECT schemaname, relname, n_live_tup, n_dead_tup, round(n_dead_tup::numeric/(n_live_tup+n_dead_tup),4) as dead_ratio, last_autovacuum FROM pg_stat_all_tables WHERE n_dead_tup > 0 ORDER BY dead_ratio DESC LIMIT 10;"
```

```sql
gsql -d postgres -c "SELECT datname, pid, state, query FROM pg_stat_activity WHERE query LIKE '%autovacuum%';"
```

**确认根因**: B1-RC-06
**证据**: 发现多个核心交易表的死元组比例（dead_ratio）已超过30%，甚至达到50%。`last_autovacuum`时间显示这些表在最近一次高并发写入活动后并未及时被清理。虽然`pg_stat_activity`中有autovacuum进程在运行，但结合`autovacuum_vacuum_cost_limit=200`的保守配置、高I/O等待（OB-028）以及业务持续的高写入压力，确认autovacuum的清理速度（受cost limit和I/O延迟限制）远低于死元组的产生速度，导致恶性循环。

### 修复措施

临时紧急清理死元组并调整autovacuum参数。

**修复操作**:

- 1. 在业务低峰期，对死元组比例最高的表执行手动VACUUM FULL（需评估锁影响）或使用`VACUUM (VERBOSE, ANALYZE) 表名;`进行紧急清理。
- 2. 动态调整参数：`gs_guc reload -D /gaussdb/data/dn1 -c 'autovacuum_vacuum_cost_limit=2000'`，提高autovacuum的I/O预算，加速清理。
- 3. 优化业务：建议将部分批量更新操作改为分批执行，降低瞬时死元组产生峰值。
- 4. 长期规划：评估并调整`maintenance_work_mem`，考虑对核心表设置更激进的autovacuum阈值（如`autovacuum_vacuum_scale_factor`）。
