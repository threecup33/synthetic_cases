# 因autoanalyze配置不当导致统计信息滞后，引发查询计划突变并耗尽磁盘空间

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `B1-RC-02_EP-DSK_L2` |
| 生成模式 | direct |
| 根因 | B1-RC-02 — autoanalyze被禁用或阈值过高致analyze长期未执行 |
| 表象入口 | OB-024 — 磁盘使用率超过阈值 |
| 入口组 | EP-DSK |
| 复杂度等级 | L2 (score=5) |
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
  - `autovacuum_analyze_threshold` = `1000000`
  - `temp_file_limit` = `-1`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| B1-RC-02 | RC | autoanalyze被禁用或阈值过高致analyze长期未执行 | root_cause |
| OB-006 | OB | 统计信息严重滞后 | intermediate |
| OB-003 | OB | 执行计划发生突变 | intermediate |
| OB-024 | OB | 磁盘使用率超过阈值 | surface |

### 因果边

- **B1-RC-02** → **OB-006**: autoanalyze被禁用或触发阈值（autovacuum_analyze_threshold）设置过高，导致表数据发生大量变更后，系统未能自动触发ANALYZE操作，表的统计信息无法及时更新，与实际数据分布产生严重偏差。
- **OB-006** → **OB-003**: 优化器基于严重滞后的统计信息（如行数、数据分布）生成执行计划，错误地低估了中间结果集的大小，导致选择了错误的连接顺序或连接方式（如误用Hash Join），或错误地认为索引扫描成本过高而选择了全表扫描，从而产生性能突变的执行计划。
- **OB-003** → **OB-024**: 错误的执行计划（如大量全表扫描、错误的Hash Join导致中间结果集膨胀）导致查询需要读取和处理远超预期的数据量，产生大量临时文件（temp files）并写入磁盘，同时查询执行时间变长，占用的磁盘空间（特别是临时文件目录和表空间）在短时间内急剧增长，最终触发磁盘使用率告警。

## 诊断过程

### 告警触发 [T+0m]

DBA收到监控系统告警，显示数据库主节点（Primary）的 `/data` 分区磁盘使用率超过90%阈值。告警显示空间在最近2小时内快速增长。

**观察到的现象**: OB-024

### 排查过程 [T+10m]

DBA登录主节点，首先检查数据库总体空间使用情况和增长最快的对象。

**观察到的现象**: OB-002, OB-005

**执行的命令**:

```sql
df -h /data
```

```sql
gsql -d postgres -c "SELECT datname, pg_database_size(oid) FROM pg_database ORDER BY 2 DESC;"
```

```sql
gsql -d postgres -c "SELECT schemaname, tablename, pg_relation_size(schemaname||'.'||tablename) as size FROM dbe_perf.tables WHERE schemaname NOT IN ('pg_catalog', 'dbe_perf') ORDER BY size DESC LIMIT 10;"
```

```sql
du -sh /data/gaussdb/data/base/*/pgsql_tmp/* 2>/dev/null | sort -rh | head -5
```

**关键发现**: 发现 `/data/gaussdb/data/base` 下的临时文件目录（pgsql_tmp）占用了超过100GB空间，且仍在增长。数据库总大小正常，但存在大量临时文件。检查 `pg_stat_activity` 发现多个长时间运行的复杂关联查询，其执行计划显示为全表扫描和Hash Join。

**考虑的假设**: C3-RC-02, B1-RC-04
**排除的假设**: C3-RC-02：临时文件未清理通常是会话结束或数据库重启后自动清理，但当前会话活跃，非残留文件问题。, B1-RC-04：检查了相关会话的work_mem设置，虽然不高，但不足以解释为何优化器选择了产生如此巨大中间结果的执行计划。

### 根因确认 [T+45m]

DBA怀疑是执行计划问题导致产生了巨大的中间结果。选取一个正在运行的慢查询，获取其执行计划，并与历史正常时期的计划进行对比。同时检查相关表的统计信息新鲜度。

**确认根因**: B1-RC-02
**证据**: 1. 使用 `EXPLAIN (ANALYZE, BUFFERS)` 分析问题查询，发现优化器严重低估了关键大表 `orders` 的行数（估算10万行，实际近2000万行），导致选择了错误的Nested Loop连接，产生了巨大的中间结果集并溢出到磁盘。
2. 检查统计信息：`SELECT schemaname, tablename, last_analyze, last_autoanalyze, n_mod_since_analyze FROM dbe_perf.tables WHERE tablename = 'orders';` 结果显示 `last_autoanalyze` 为3周前，`n_mod_since_analyze` 高达1500万。
3. 检查autoanalyze配置：`gsql -c 'SHOW autovacuum_analyze_threshold;'` 显示为 `1000000`。虽然 `n_mod_since_analyze` (1500万) 远超此阈值，但进一步检查发现 `autovacuum_analyze_scale_factor` 默认值为0.1，触发条件为 `阈值 + 表大小*比例因子`。对于上亿行的大表，阈值设置相对过低，但问题在于 `last_autoanalyze` 时间久远，说明可能曾有长时间的事务或锁阻止了autoanalyze执行，或者配置被临时修改过。检查历史参数日志确认 `autovacuum_analyze_threshold` 曾在一周前被误设置为一个极大值（如1000000000），后虽改回，但期间积累了大量变更未分析。

### 修复措施

立即手动更新关键表的统计信息，并调整autoanalyze配置，同时清理临时文件释放空间。

**修复操作**:

- 1. 在业务低峰期，对 `orders` 及相关表执行手动ANALYZE：`gsql -d mydb -c 'ANALYZE VERBOSE orders, order_items;'`
- 2. 将 `autovacuum_analyze_threshold` 调整为更合理的值（如500000），并降低 `autovacuum_analyze_scale_factor`（如0.05），以对大表小表都更敏感：`gsql -c 'ALTER SYSTEM SET autovacuum_analyze_threshold TO 500000; ALTER SYSTEM SET autovacuum_analyze_scale_factor TO 0.05;'` 并重载配置。
- 3. 终止产生大量临时文件的异常查询会话（在确认可中断后）。
- 4. 观察确认新的查询执行计划恢复正常，临时文件不再增长，磁盘空间使用率下降。
