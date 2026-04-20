# 因autovacuum配置不当导致表膨胀及查询性能退化

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `B1-RC-03_EP-QRY_L2` |
| 生成模式 | direct |
| 根因 | B1-RC-03 — autovacuum被禁用或配置不当 |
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
  - `autovacuum` = `off`
  - `autovacuum_vacuum_scale_factor` = `0.5`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| B1-RC-03 | RC | autovacuum被禁用或配置不当 | root_cause |
| OB-007 | OB | 死元组比例超过阈值 | intermediate |
| OB-001 | OB | 全表扫描（Seq Scan） | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | surface |

### 因果边

- **B1-RC-03** → **OB-007**: autovacuum进程被禁用或配置的触发阈值过高，导致无法及时清理UPDATE/DELETE操作产生的死元组，死元组在表中持续累积。
- **OB-007** → **OB-001**: 表中死元组比例过高，导致优化器认为全表扫描（需要读取所有页面，包括死元组）的成本低于使用索引扫描（需要额外回表访问膨胀的数据页），从而选择了错误的执行计划。
- **OB-001** → **OB-004**: 执行计划从高效的索引扫描退化为低效的全表扫描，需要读取和处理的数据量剧增，导致查询的物理I/O和CPU消耗大幅增加，响应时间显著变慢。

## 诊断过程

### 告警触发 [T+0m]

DBA收到应用告警，核心交易流水表的查询接口响应时间从平均50ms飙升至超过5秒，大量请求超时，用户投诉强烈。通过gsql连接到数据库，在dbe_perf.statement_history中确认相关SQL的执行时间确实异常升高。

**观察到的现象**: OB-004

### 排查过程 [T+10m]

首先怀疑是执行计划突变。使用gsql分析问题SQL的执行计划，发现计划从之前的索引扫描（Index Scan）变成了全表扫描（Seq Scan）。检查相关表的索引状态，确认索引存在且未被损坏。

**观察到的现象**: OB-001, OB-003

**执行的命令**:

```sql
gsql -d postgres -c "EXPLAIN (ANALYZE, BUFFERS) SELECT * FROM txn_log WHERE user_id = 'xxx' AND create_time > '2024-01-01';"
```

```sql
gsql -d postgres -c "SELECT schemaname, tablename, indexname FROM pg_indexes WHERE tablename = 'txn_log';"
```

**关键发现**: 执行计划显示对txn_log表进行了全表扫描（Seq Scan），尽管user_id和create_time字段上存在复合索引。计划中显示该表需要扫描约2000万个数据块。

**考虑的假设**: B1-RC-01, B1-RC-02
**排除的假设**: B1-RC-01（缺少必要索引）：检查确认相关查询字段上存在复合索引，假设不成立。, B1-RC-02（统计信息滞后）：手动执行ANALYZE txn_log;后，再次查看执行计划，依然选择全表扫描，假设不成立。

### 根因确认 [T+30m]

排除了索引和统计信息问题后，怀疑表本身可能膨胀。检查表的死元组比例和autovacuum状态。

**执行的命令**:

```sql
gsql -d postgres -c "SELECT schemaname, relname, n_live_tup, n_dead_tup, round(n_dead_tup::numeric/(n_live_tup+n_dead_tup), 4) as dead_ratio FROM pg_stat_user_tables WHERE relname = 'txn_log';"
```

```sql
gsql -d postgres -c "SHOW autovacuum;"
```

```sql
gsql -d postgres -c "SHOW autovacuum_vacuum_scale_factor; SHOW autovacuum_vacuum_threshold;"
```

```sql
gsql -d postgres -c "SELECT pid, query_start, state, query FROM pg_stat_activity WHERE query LIKE '%autovacuum%' AND query LIKE '%txn_log%';"
```

**确认根因**: B1-RC-03
**证据**: 关键发现：1. txn_log表的n_dead_tup高达1500万，n_live_tup为500万，死元组比例(dead_ratio)高达75%，远超10%的常见健康阈值。2. 参数`autovacuum`被设置为`off`，且`autovacuum_vacuum_scale_factor`为0.5（即50%），阈值过高。3. pg_stat_activity中未发现针对txn_log表的autovacuum进程。结论：由于autovacuum被禁用，且即使启用，触发阈值也设置得过高，导致该高更新频率表的死元组无法被自动清理，造成严重表膨胀。优化器面对膨胀的表，计算出的索引扫描成本（需要访问大量包含死元组的堆页面）高于全表扫描成本，因此错误地选择了全表扫描计划。

### 修复措施

临时恢复业务并根治问题。

**修复操作**:

- 1. 紧急手动执行VACUUM ANALYZE txn_log;以清理死元组并更新统计信息。执行后，死元组比例降至接近0%。
- 2. 验证修复：再次执行问题查询，执行计划恢复为索引扫描，响应时间回到正常范围（约60ms）。
- 3. 修改数据库参数：通过gs_guc reload命令将`autovacuum`设置为`on`，并将`autovacuum_vacuum_scale_factor`调整为更积极的0.05（5%）。
- 4. 对数据库内其他高更新表进行检查，并考虑对类似表设置更低的、表级的autovacuum阈值。
