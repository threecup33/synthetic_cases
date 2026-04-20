# 统计信息采样偏差导致关键查询全表扫描引发CPU饱和

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `B1-RC-11_EP-CPU_L3` |
| 生成模式 | direct |
| 根因 | B1-RC-11 — 统计信息采样偏差致数据分布判断失真 |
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
  - `autovacuum` = `on`
  - `default_statistics_target` = `100`
  - `work_mem` = `64MB`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| B1-RC-11 | RC | 统计信息采样偏差致数据分布判断失真 | root_cause |
| OB-003 | OB | 执行计划发生突变 | intermediate |
| OB-001 | OB | 全表扫描（Seq Scan） | intermediate |
| OB-018 | OB | pg_stat_activity显示大量active查询 | intermediate |
| OB-017 | OB | load average超过CPU核数 | intermediate |
| OB-016 | OB | CPU使用率持续超过90% | surface |

### 因果边

- **B1-RC-11** → **OB-003**: 由于统计信息采样偏差，优化器错误地估计了数据分布（例如，认为某个关键列的值分布均匀，而实际数据高度倾斜），导致其生成了错误的执行计划，选择了错误的连接顺序或访问路径。
- **OB-003** → **OB-001**: 错误的执行计划导致原本应使用高效索引扫描的查询，错误地选择了全表扫描（Seq Scan）作为数据访问方式。
- **OB-001** → **OB-018**: 大量并发查询执行全表扫描，每个查询都需要处理大量数据页，导致查询执行时间显著变长，大量会话长时间处于‘active’状态，堆积在pg_stat_activity视图中。
- **OB-018** → **OB-017**: 大量长时间运行的active查询持续消耗CPU资源，导致系统负载（load average）不断累积，超过了CPU核心数，反映出CPU资源队列中有大量任务在等待。
- **OB-017** → **OB-016**: 系统负载持续高位，意味着CPU资源被密集的计算任务（全表扫描的数据处理）完全占用，导致整体CPU使用率持续超过90%。

## 误导假设

### 假设 1: B1-RC-01 — 缺少必要索引

- 支持该假设的 OB: OB-001, OB-003
- 排除证据: DBA通过gsql连接到数据库，使用`\d+`命令检查了相关表结构，确认查询涉及的列上存在索引。进一步使用`EXPLAIN (ANALYZE, BUFFERS)`分析慢查询，发现执行计划中明确显示了索引的存在，但优化器估算的行数（`rows`）与实际返回的行数（`actual rows`）偏差巨大（例如，估算100行，实际返回100万行），这表明问题不是缺少索引，而是优化器基于错误的统计信息做出了不使用索引的决策。

## 诊断过程

### 告警触发 [T+0m]

监控平台触发CPU使用率告警，显示数据库主节点CPU使用率持续超过95%，load average达到16（机器为8核）。业务侧反馈多个关键查询响应缓慢。

**观察到的现象**: OB-016

### 排查过程 [T+5m]

DBA首先通过gsql连接到主库，检查当前活动会话和系统负载。

**观察到的现象**: OB-018, OB-017

**执行的命令**:

```sql
gsql -d postgres -c "SELECT pid, query, state, now()-query_start AS duration FROM pg_stat_activity WHERE state='active' ORDER BY duration DESC LIMIT 10;"
```

```sql
top -n 1 -b | grep -E "^(%Cpu|load)"
```

**关键发现**: 发现大量会话长时间处于‘active’状态，执行着相同的几个业务查询语句。系统load average为16.5，远超8核CPU。

**考虑的假设**: B1-RC-01, B1-RC-11
**排除的假设**: B1-RC-01 (排除原因见red_herrings部分)

### 根因确认 [T+25m]

在排除索引缺失后，DBA深入分析执行计划和表统计信息。

**执行的命令**:

```sql
gsql -d postgres -c "EXPLAIN (ANALYZE, BUFFERS, VERBOSE) SELECT ... FROM orders o JOIN customers c ON o.cust_id = c.id WHERE c.region = 'North' AND o.order_date > '2023-12-01';"
```

```sql
gsql -d postgres -c "SELECT tablename, attname, n_distinct, most_common_vals, most_common_freqs FROM pg_stats WHERE tablename IN ('orders', 'customers') AND attname IN ('cust_id', 'region', 'order_date');"
```

```sql
gsql -d postgres -c "SELECT schemaname, tablename, last_analyze, last_autoanalyze FROM pg_stat_all_tables WHERE schemaname='public' AND tablename IN ('orders', 'customers');"
```

**确认根因**: B1-RC-11
**证据**: 1. `EXPLAIN`显示执行计划选择了对`orders`表进行全表扫描，然后与`customers`表进行Hash Join。优化器估算`c.region = 'North'`的过滤条件将返回约500行，但`ANALYZE`显示实际返回了50万行。2. 查询`pg_stats`发现，`customers.region`列的`most_common_vals`中不包含‘North’，且`n_distinct`值被严重低估。这是由于最近一次`ANALYZE`（或`autoanalyze`）执行时，采样到的数据页恰好没有包含足够多的‘North’区域记录，导致优化器认为该值非常罕见，错误地估算了选择率。3. 基于这个严重失真的统计信息，优化器认为先扫描`customers`表（使用索引）再嵌套循环连接是高效的，但实际数据分布导致它错误地选择了全表扫描+Hash Join的灾难性计划。

### 修复措施

修复统计信息以纠正优化器的判断。

**修复操作**:

- 使用`ANALYZE VERBOSE orders, customers;`命令手动收集全表统计信息，确保采样覆盖所有数据块。
- 对于关键大表，考虑临时增大`default_statistics_target`参数或使用`ALTER TABLE ... ALTER COLUMN ... SET STATISTICS`提高特定列的统计信息采样精度。
- 观察业务查询执行计划是否恢复为正确的索引扫描，并监控CPU使用率回落至正常水平。
