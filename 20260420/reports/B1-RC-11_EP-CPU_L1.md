# 统计信息采样偏差导致全表扫描，引发主库CPU持续高负载

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `B1-RC-11_EP-CPU_L1` |
| 生成模式 | direct |
| 根因 | B1-RC-11 — 统计信息采样偏差致数据分布判断失真 |
| 表象入口 | OB-016 — CPU使用率持续超过90% |
| 入口组 | EP-CPU |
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
| OB-016 | OB | CPU使用率持续超过90% | surface |

### 因果边

- **B1-RC-11** → **OB-001**: 由于统计信息采样偏差，优化器错误地低估了特定条件（如`status='active'`）的匹配行数，认为其仅占总行数的很小比例，从而放弃了使用索引的计划，选择了代价更低的顺序扫描。
- **OB-001** → **OB-016**: 大量并发查询因执行计划错误而执行全表扫描，需要顺序读取和处理海量数据页，导致CPU密集型操作激增，CPU使用率持续超过90%。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发CPU使用率告警，显示主库节点CPU使用率持续超过95%，持续时间超过15分钟。同时，业务系统报告核心交易查询响应时间变慢。

**观察到的现象**: OB-016

### 排查过程 [T+10m]

登录主库，使用gsql连接数据库，首先检查当前活跃会话和正在执行的SQL。

**观察到的现象**: OB-001, OB-018

**执行的命令**:

```sql
gsql -d postgres -p 5432 -c "SELECT pid, query, state, wait_event_type, wait_event FROM dbe_perf.session WHERE state='active' AND query NOT LIKE '%dbe_perf%' ORDER BY query_start;"
```

```sql
gsql -d postgres -p 5432 -c "SELECT schemaname, relname, seq_scan, seq_tup_read, idx_scan FROM dbe_perf.stat_all_tables WHERE schemaname NOT IN ('pg_catalog', 'dbe_perf') ORDER BY seq_tup_read DESC LIMIT 5;"
```

**关键发现**: 发现大量活跃会话（约30个）都在执行同一条查询：`SELECT * FROM orders WHERE status = 'active' AND create_time > '2024-01-01';`。`dbe_perf.stat_all_tables`视图显示`orders`表的`seq_tup_read`值在短时间内急剧上升，而`idx_scan`增长缓慢，表明大量查询正在对该表进行全表扫描。

**考虑的假设**: B1-RC-01, B1-RC-02, B1-RC-11
**排除的假设**: B1-RC-01：检查orders表发现，在(status, create_time)列上存在复合索引。排除“缺少必要索引”。, B1-RC-02：检查`pg_stat_user_tables`，`orders`表的`last_analyze`时间显示为1小时前，autoanalyze工作正常。排除“autoanalyze被禁用或阈值过高”。

### 根因确认 [T+25m]

深入分析orders表的统计信息和特定查询的执行计划。

**执行的命令**:

```sql
gsql -d postgres -p 5432 -c "EXPLAIN (ANALYZE, BUFFERS) SELECT * FROM orders WHERE status = 'active' AND create_time > '2024-01-01';"
```

```sql
gsql -d postgres -p 5432 -c "SELECT tablename, attname, n_distinct, most_common_vals, most_common_freqs FROM pg_stats WHERE tablename='orders' AND attname='status';"
```

```sql
gsql -d postgres -p 5432 -c "SELECT schemaname, tablename, attname, correlation FROM dbe_perf.table_column_statistics WHERE tablename='orders' AND attname='create_time';"
```

```sql
gsql -d postgres -p 5432 -c "SELECT count(*) FROM orders WHERE status='active';"
```

```sql
gsql -d postgres -p 5432 -c "SELECT count(*) FROM orders;"
```

**确认根因**: B1-RC-11
**证据**: 1. 执行计划显示优化器选择了`Seq Scan on orders`，预估行数仅为约500行，而实际执行返回了约20万行，预估严重失真。
2. 查询`pg_stats`发现，`status`列的`most_common_vals`中不包含`'active'`，且`n_distinct`值很大，优化器认为`status='active'`是低频值。
3. 实际执行`SELECT count(*)`发现，`status='active'`的行数约占全表的40%（20万/50万），与统计信息反映的“低频值”完全不符。
4. 推断在最近一次`ANALYZE`采样时，恰好没有采集到足够多的`status='active'`的数据页，导致对该值的选择性估计严重偏低，进而生成了错误的执行计划。

### 修复措施

手动收集更准确的统计信息以纠正优化器的错误判断，并考虑调整统计信息收集策略。

**修复操作**:

- 在业务低峰期，对`orders`表执行手动分析，并增加采样率以提高准确性：`gsql -d postgres -p 5432 -c "ANALYZE VERBOSE orders;"`
- 观察执行计划，确认优化器已正确选择索引扫描。
- 考虑未来对`status`列使用`ALTER TABLE orders ALTER COLUMN status SET STATISTICS 500;`增加统计信息目标，或对包含`status`列的查询使用`CREATE STATISTICS`扩展统计信息。
