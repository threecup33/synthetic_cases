# Hint失效引发全表扫描与临时文件激增导致磁盘空间告警

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `B1-RC-12_EP-DSK_L2` |
| 生成模式 | direct |
| 根因 | B1-RC-12 — Hint或Plan guide失效 |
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
  - `work_mem` = `64MB`
  - `temp_file_limit` = `-1`
  - `maintenance_work_mem` = `1GB`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| B1-RC-12 | RC | Hint或Plan guide失效 | root_cause |
| OB-001 | OB | 全表扫描（Seq Scan） | intermediate |
| OB-002 | OB | 磁盘排序/Hash溢出（temp files生成） | intermediate |
| OB-024 | OB | 磁盘使用率超过阈值 | surface |

### 因果边

- **B1-RC-12** → **OB-001**: 由于优化器Hint失效，原本应走索引扫描（Index Scan）的关键业务查询错误地选择了全表扫描（Seq Scan），导致需要读取和处理大量数据页。
- **OB-001** → **OB-002**: 全表扫描产生了巨大的中间结果集，超出了 work_mem 配置，导致排序和Hash聚合操作无法在内存中完成，必须将中间数据写入磁盘临时文件（temp files）。
- **OB-002** → **OB-024**: 大量并发查询同时生成巨大的临时文件，这些文件位于数据库的临时表空间（默认在数据目录的 pgsql_tmp 子目录下），快速消耗了数据盘的空间，触发磁盘使用率告警。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发告警，显示生产环境 GaussDB 集群中一个数据节点（DN）的数据盘使用率超过 90% 阈值，且仍在快速上升。

**观察到的现象**: OB-024

### 排查过程 [T+10m]

DBA 登录告警节点，首先检查磁盘空间占用明细，发现 pg_tblspc 下的临时表空间目录占用异常巨大。随后检查数据库当前活动会话和资源消耗。

**观察到的现象**: OB-002, OB-018

**执行的命令**:

```sql
df -h /gaussdb/data/dn1
```

```sql
du -sh /gaussdb/data/dn1/pg_tblspc/*
```

```sql
gsql -p 26000 -d postgres -c "SELECT pid, query_start, state, query FROM dbe_perf.session_statistics WHERE state='active' ORDER BY query_start LIMIT 20;"
```

```sql
gsql -p 26000 -d postgres -c "SELECT datname, temp_files, temp_bytes FROM dbe_perf.stat_database WHERE datname NOT LIKE 'template%';"
```

**关键发现**: 1. 数据盘 /gaussdb/data/dn1 使用率已达 95%。2. 临时表空间目录（对应 pg_tblspc 下的链接）占用了超过 200GB 空间。3. 当前有大量活跃查询，其 SQL 文本显示为同一报表查询。4. stat_database 视图显示，业务数据库的 temp_files 和 temp_bytes 在过去一小时内激增。

**考虑的假设**: C3-RC-02, B1-RC-04
**排除的假设**: C3-RC-02 (大量临时文件未清理)：临时文件是当前正在运行的查询产生的，并非历史残留。, B1-RC-04 (work_mem不足致磁盘排序)：检查发现 work_mem 配置为 64MB，对于该报表查询的中间结果集确实偏小，但这只是直接原因，需要探究为何会产生如此巨大的中间结果集。

### 根因确认 [T+45m]

DBA 对其中一个运行缓慢的报表查询进行深入分析，获取其执行计划，并与历史正常时期的计划进行对比。

**执行的命令**:

```sql
gsql -p 26000 -d mydb -c "EXPLAIN (ANALYZE, BUFFERS, VERBOSE) SELECT /*+ indexscan(tbl idx_col) */ ... FROM large_table tbl WHERE ...;"
```

```sql
gsql -p 26000 -d mydb -c "SELECT schemaname, tablename, indexname FROM pg_catalog.pg_indexes WHERE tablename = 'large_table';"
```

```sql
gsql -p 26000 -d mydb -c "SELECT schemaname, relname, n_live_tup, n_dead_tup, last_autovacuum, last_autoanalyze FROM pg_catalog.pg_stat_all_tables WHERE relname = 'large_table';"
```

**确认根因**: B1-RC-12
**证据**: 1. 关键报表查询的执行计划显示，尽管 SQL 中使用了 `/*+ indexscan(tbl idx_col) */` 的 GaussDB 优化器 Hint，但实际执行计划却采用了 Seq Scan on large_table。2. 目标索引 idx_col 确认存在且状态正常。3. 表 large_table 的统计信息近期已更新（last_autoanalyze 为几小时前），排除统计信息滞后问题。4. 对比历史执行计划快照，确认该查询在之前一直正确使用索引扫描。综合判断，优化器 Hint 在此特定场景下失效，导致执行计划突变，引发全表扫描。

### 修复措施

临时清理磁盘空间并修复查询执行计划。

**修复操作**:

- 紧急终止部分正在生成大量临时文件的报表查询会话（使用 `SELECT pg_terminate_backend(pid);`）。
- 清理已完成的临时文件（重启数据库实例或等待会话结束自动清理）。
- 修改问题 SQL，将失效的 `/*+ indexscan */` Hint 替换为更明确的 `/*+ indexscan(tbl) */` 或使用 `set enable_seqscan=off;` 会话级参数强制禁用全表扫描，并进行测试验证。
- 将修复后的 SQL 部署到应用端。
- 长期措施：建立执行计划基线（Plan Guide）管理机制，并监控关键查询的执行计划稳定性。
