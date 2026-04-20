# 统计信息采样偏差引发全表扫描导致磁盘空间告警

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `B1-RC-11_EP-DSK_L2` |
| 生成模式 | direct |
| 根因 | B1-RC-11 — 统计信息采样偏差致数据分布判断失真 |
| 表象入口 | OB-024 — 磁盘使用率超过阈值 |
| 入口组 | EP-DSK |
| 复杂度等级 | L2 (score=4) |
| 链路深度 | 3 |
| 涉及 OB 数 | 3 |
| 误导假设数 | 0 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 分布式
- 节点数: 6
- 数据库版本: GaussDB 6.0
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
| OB-003 | OB | 执行计划发生突变 | intermediate |
| OB-001 | OB | 全表扫描（Seq Scan） | intermediate |
| OB-024 | OB | 磁盘使用率超过阈值 | surface |

### 因果边

- **B1-RC-11** → **OB-003**: 由于统计信息采样偏差，优化器误判了关键查询条件（`status = 'ACTIVE'`）的选择性，认为符合条件的行数极少，从而选择了错误的执行计划（如使用错误的索引或放弃索引）。
- **OB-003** → **OB-001**: 错误的执行计划导致原本应走高效索引扫描的查询，变成了对超大表（例如数亿行）的全表扫描。
- **OB-001** → **OB-024**: 大量并发查询执行全表扫描，产生巨量的磁盘I/O和临时数据，导致数据库所在分区的磁盘空间被临时文件和数据缓存快速占满。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发磁盘使用率超过95%的告警，告警对象为业务核心数据库实例的DN数据盘。告警显示磁盘空间在2小时内从70%快速上升至95%。

**观察到的现象**: OB-024

### 排查过程 [T+15m]

DBA登录告警节点，首先检查磁盘空间占用明细，发现`/gaussdb/data/datanode1/pg_tblspc`下的临时文件目录（对应`temp_files`）和数据库数据目录占用异常增长。通过`gsql`连接到数据库，检查当前活跃会话和近期慢SQL。

**观察到的现象**: OB-005, OB-004

**执行的命令**:

```sql
df -h /gaussdb/data/datanode1
```

```sql
du -sh /gaussdb/data/datanode1/pg_tblspc/* --max-depth=1 | sort -rh
```

```sql
gsql -p 25308 -d postgres -c "SELECT pid, query_start, state, query FROM dbe_perf.session_history WHERE state='active' ORDER BY query_start DESC LIMIT 20;"
```

```sql
gsql -p 25308 -d postgres -c "SELECT query, total_time, calls FROM dbe_perf.statement_history WHERE dbname='myapp_db' AND total_time > 10000 ORDER BY total_time DESC LIMIT 10;"
```

**关键发现**: 1. 磁盘空间主要被`base`目录和`pgsql_tmp`目录占用。2. `dbe_perf.session_history`显示大量会话长时间处于`active`状态，执行同一个查询`SELECT * FROM orders WHERE status = 'ACTIVE' AND user_id = $1`。3. `dbe_perf.statement_history`显示该查询的平均执行时间从平时的毫秒级突增到分钟级，调用次数很高。

**考虑的假设**: B1-RC-01, B1-RC-02, B1-RC-11
**排除的假设**: B1-RC-01（缺少必要索引）：检查`orders`表，发现`(status, user_id)`上存在复合索引。使用`EXPLAIN`分析慢查询，发现计划确实未使用该索引，但索引本身存在，故排除。, B1-RC-02（autoanalyze未执行）：检查`pg_stat_all_tables`，发现`orders`表的`last_analyze`和`last_autoanalyze`时间均在1小时内，说明自动分析已执行，故排除。

### 根因确认 [T+45m]

聚焦于为什么存在索引但优化器未使用。进一步分析执行计划和表数据分布。

**确认根因**: B1-RC-11
**证据**: 1. 执行`EXPLAIN (ANALYZE, BUFFERS) SELECT * FROM orders WHERE status = 'ACTIVE' AND user_id = 12345;`，显示执行计划为`Seq Scan on orders`，过滤器为`(status = 'ACTIVE'::text)`，但未使用`user_id`条件。计划显示预估行数为`rows=10`，但实际行数为`rows=1`。2. 执行`SELECT n_distinct, most_common_vals, most_common_freqs FROM pg_stats WHERE tablename='orders' AND attname='status';`，发现`status`列的`most_common_vals`中不包含`'ACTIVE'`，且`n_distinct`值很大，导致优化器严重低估`status='ACTIVE'`的行数（认为极其罕见）。3. 实际查询`SELECT count(*) FROM orders WHERE status = 'ACTIVE';`，发现结果有约500万行（占总表5%），与统计信息严重不符。根本原因是最近一次`ANALYZE`采样时，恰好没有采集到足够多的`'ACTIVE'`样本，导致统计信息失真。优化器基于失真的统计信息，认为`status='ACTIVE'`条件过滤性极强，加上`user_id`的筛选，预估结果集极小，因此认为全表扫描成本低于索引扫描。

### 修复措施

手动更新统计信息，并考虑调整采样参数。

**修复操作**:

- 在业务低峰期，对`orders`表执行手动分析并增大采样目标：`gsql -p 25308 -d myapp_db -c "ANALYZE VERBOSE orders;"` 随后执行 `SET default_statistics_target = 1000; ANALYZE orders(status);` 以获取更准确的列统计信息。
- 观察执行计划是否恢复使用索引：`EXPLAIN SELECT * FROM orders WHERE status = 'ACTIVE' AND user_id = 12345;`，确认计划变更为`Index Scan using idx_orders_status_userid on orders`。
- 清理临时文件释放空间（数据库重启后会自动清理，或手动清理`pgsql_tmp`目录）。
- 考虑对`status`这类低基数但分布可能随时间变化的列，在变更密集期后增加手动分析任务，或适当提高该列的`STATISTICS`值。
