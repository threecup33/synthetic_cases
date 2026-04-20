# 高并发写入场景下autovacuum清理滞后导致查询计划劣化与响应时间飙升

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `B1-RC-06_EP-QRY_L3` |
| 生成模式 | direct |
| 根因 | B1-RC-06 — autovacuum清理速率追不上写入产生死元组速率 |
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
  - `autovacuum` = `on`
  - `autovacuum_vacuum_cost_limit` = `200`
  - `autovacuum_naptime` = `1min`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| B1-RC-06 | RC | autovacuum清理速率追不上写入产生死元组速率 | root_cause |
| OB-007 | OB | 死元组比例超过阈值 | intermediate |
| OB-003 | OB | 执行计划发生突变 | intermediate |
| OB-001 | OB | 全表扫描（Seq Scan） | intermediate |
| OB-028 | OB | 磁盘I/O等待率高（await持续高） | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | surface |

### 因果边

- **B1-RC-06** → **OB-007**: 由于业务持续高并发写入，产生大量死元组，而autovacuum进程的清理速度（受限于autovacuum_vacuum_cost_limit等参数）无法跟上死元组的生成速度，导致表上的死元组比例持续累积并超过阈值。
- **OB-007** → **OB-003**: 当表上的死元组比例过高时，优化器基于统计信息估算出的行数会严重偏离实际有效行数。对于需要扫描大量行的查询，优化器可能错误地认为全表扫描的成本低于使用索引，从而生成不同的执行计划。
- **OB-003** → **OB-001**: 执行计划突变后，原本使用索引的查询改为使用全表扫描（Seq Scan），需要读取更多的数据页。
- **OB-001** → **OB-028**: 全表扫描需要从磁盘读取大量数据页，导致磁盘I/O请求队列积压，磁盘I/O等待时间（await）持续升高。
- **OB-028** → **OB-004**: 磁盘I/O成为瓶颈，每个查询需要等待I/O的时间大幅增加，最终导致查询响应时间异常升高，触发应用超时告警。

## 误导假设

### 假设 1: B1-RC-01 — 缺少必要索引

- 支持该假设的 OB: OB-001, OB-003
- 排除证据: DBA通过gsql连接到数据库，使用`\d+`命令检查了响应变慢的表，确认表上存在相关查询字段的B-tree索引。进一步使用`EXPLAIN (ANALYZE, BUFFERS)`分析慢查询，发现执行计划显示`Index Scan`的成本估算远高于`Seq Scan`，说明索引存在但未被选用，排除了索引缺失的可能性。问题在于成本估算失真，而非索引不存在。

## 诊断过程

### 告警触发 [T+0m]

DBA收到应用监控告警，显示核心交易业务的多个查询接口响应时间（P99）从平时的50ms内飙升至5秒以上，大量请求超时。通过gsql连接到主库，在`dbe_perf.statement`视图中观察到相关SQL语句的平均执行时间显著增加。

**观察到的现象**: OB-004

### 排查过程 [T+10m]

首先怀疑是索引问题。检查了相关表的索引定义，确认存在。使用`EXPLAIN ANALYZE`分析慢查询，发现执行计划从之前的`Index Scan`变成了`Seq Scan`。同时，通过`iostat -x 1`命令观察到数据库数据盘`await`指标持续在50ms以上，`%util`接近100%。检查`pg_stat_activity`，发现大量查询状态为`active`，且`wait_event`多为`DataFileRead`。

**观察到的现象**: OB-003, OB-001, OB-028

**执行的命令**:

```sql
\d+ core_transaction_table
```

```sql
EXPLAIN (ANALYZE, BUFFERS) SELECT * FROM core_transaction_table WHERE create_date > '2024-01-01' AND status = 'SUCCESS';
```

```sql
SELECT * FROM dbe_perf.statement WHERE query LIKE '%core_transaction_table%' ORDER BY total_time DESC LIMIT 5;
```

```sql
iostat -x 1
```

**关键发现**: 1. 表上存在索引。2. 执行计划发生突变，改为全表扫描。3. 磁盘I/O等待非常高。4. 大量查询在等待I/O。

**考虑的假设**: B1-RC-01
**排除的假设**: B1-RC-01：检查确认索引存在，但优化器因成本估算问题未使用。

### 根因确认 [T+30m]

排除索引问题后，转向分析表的数据状态。检查表的膨胀和死元组情况。发现死元组比例极高，且autovacuum进程虽然正在运行，但进度缓慢。进一步分析近期的写入流量和autovacuum配置。

**执行的命令**:

```sql
SELECT schemaname, relname, n_live_tup, n_dead_tup, round(n_dead_tup::numeric/(n_live_tup+n_dead_tup),4) as dead_ratio FROM pg_stat_user_tables WHERE relname = 'core_transaction_table';
```

```sql
SELECT schemaname, relname, last_autovacuum, last_autoanalyze FROM pg_stat_user_tables WHERE relname = 'core_transaction_table';
```

```sql
SELECT * FROM pg_stat_progress_vacuum WHERE relid = 'core_transaction_table'::regclass;
```

```sql
SHOW autovacuum_vacuum_cost_limit; SHOW autovacuum_vacuum_cost_delay;
```

**确认根因**: B1-RC-06
**证据**: 关键证据：1. `core_transaction_table`表的`n_dead_tup`高达1500万，`n_live_tup`为500万，死元组比例(`dead_ratio`)达到75%，远超10%的常见告警阈值（OB-007）。2. `last_autovacuum`时间显示最近一次自动清理在几小时前，但表数据一直在被频繁更新。3. `autovacuum_vacuum_cost_limit`配置为200（默认值），在持续高并发写入（每秒产生数万死元组）的场景下，单个autovacuum进程的清理速率完全无法追上死元组的产生速率，导致死元组堆积。死元组堆积导致统计信息失真和计划突变，进而引发全表扫描和I/O瓶颈。

### 修复措施

采取临时和长期措施解决。

**修复操作**:

- 1. 【临时】在业务低峰期，使用gsql手动执行`VACUUM (VERBOSE, ANALYZE) core_transaction_table;`以快速清理死元组并更新统计信息。
- 2. 【调优】根据服务器I/O能力，适度调高`autovacuum_vacuum_cost_limit`（例如从200调整到1000），并考虑降低`autovacuum_vacuum_cost_delay`，以提升单个autovacuum进程的清理吞吐量。
- 3. 【监控】增加对`pg_stat_user_tables.n_dead_tup`和死元组比例的监控告警，提前发现类似趋势。
- 4. 【业务】与开发团队沟通，评估是否可以对大表进行分区，减少单表数据量及写入热点。
