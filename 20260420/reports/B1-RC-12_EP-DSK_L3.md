# 优化器Hint失效引发全表扫描与临时文件激增导致磁盘空间告警

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `B1-RC-12_EP-DSK_L3` |
| 生成模式 | direct |
| 根因 | B1-RC-12 — Hint或Plan guide失效 |
| 表象入口 | OB-024 — 磁盘使用率超过阈值 |
| 入口组 | EP-DSK |
| 复杂度等级 | L2 (score=7) |
| 链路深度 | 4 |
| 涉及 OB 数 | 5 |
| 误导假设数 | 1 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 主备
- 节点数: 2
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
| OB-003 | OB | 执行计划发生突变 | intermediate |
| OB-001 | OB | 全表扫描（Seq Scan） | intermediate |
| OB-002 | OB | 磁盘排序/Hash溢出（temp files生成） | intermediate |
| OB-027 | OB | pg_database_size突增 | intermediate |
| OB-024 | OB | 磁盘使用率超过阈值 | surface |

### 因果边

- **B1-RC-12** → **OB-003**: 由于优化器版本升级，原有的优化器Hint（/*+ indexscan(tbl idx_name) */）在新的优化器逻辑下被忽略，导致执行计划从预期的索引扫描退化为全表扫描。
- **OB-003** → **OB-001**: 执行计划突变后，核心查询语句不再使用索引，而是对大表（数亿行）进行全表扫描，产生大量磁盘I/O。
- **OB-001** → **OB-002**: 全表扫描产生大量中间结果，由于work_mem配置不足，排序和Hash操作无法在内存中完成，需要将临时数据写入磁盘，导致temp_files目录下生成大量临时文件。
- **OB-002** → **OB-027**: 大量临时文件（temp files）的生成，直接导致数据库实例的存储空间占用（pg_database_size）在短时间内急剧增加。
- **OB-027** → **OB-024**: 数据库存储空间的快速膨胀，最终导致数据库所在分区的磁盘使用率超过告警阈值（如90%）。

## 误导假设

### 假设 1: B1-RC-01 — 缺少必要索引

- 支持该假设的 OB: OB-001, OB-004
- 排除证据: DBA通过gsql连接数据库，使用 `\d+` 命令检查相关表结构，确认目标查询涉及的字段上存在复合索引。进一步使用 `EXPLAIN (ANALYZE, BUFFERS) SELECT ...` 对问题SQL进行分析，发现执行计划中确实列出了可用索引，但优化器估算全表扫描成本更低而选择了它，这排除了索引缺失的可能性。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发告警，显示数据库主节点（Primary）所在数据盘使用率达到92%，超过90%的告警阈值。告警信息显示空间在过去2小时内增长了约200GB。

**观察到的现象**: OB-024

### 排查过程 [T+15m]

DBA登录主节点，首先检查数据库总体大小和表空间使用情况，发现`pg_default`表空间增长异常。随后检查当前活跃会话，发现多个会话长时间运行同一复杂报表查询，且查询状态为‘active’，但进展缓慢。

**观察到的现象**: OB-027, OB-005

**执行的命令**:

```sql
df -h /gaussdb/data
```

```sql
gsql -d postgres -c "SELECT pg_database_size('业务库名');"
```

```sql
gsql -d 业务库名 -c "SELECT schemaname, relname, pg_size_pretty(pg_relation_size(relid)) FROM pg_stat_user_tables ORDER BY pg_relation_size(relid) DESC LIMIT 5;"
```

```sql
gsql -d 业务库名 -c "SELECT pid, query_start, state, query FROM pg_stat_activity WHERE state='active' AND query LIKE '%关键报表%' ORDER BY query_start;"
```

**关键发现**: 1. 数据库总大小比2小时前增长了约180GB。2. 多个活跃会话正在执行同一个包含多表JOIN和排序的报表查询。3. 查询已运行超过10分钟，通常应在1分钟内完成。

**考虑的假设**: B1-RC-01, B1-RC-04, B1-RC-12
**排除的假设**: B1-RC-01：检查表结构确认相关字段存在索引。

### 排查过程 [T+40m]

DBA对其中一个卡住的查询会话执行`EXPLAIN (ANALYZE, BUFFERS, VERBOSE)`，分析其执行计划。同时检查临时文件目录`/gaussdb/data/base/pgsql_tmp`的大小。发现该查询的执行计划与历史正常计划不同，且产生了大量临时文件。

**观察到的现象**: OB-001, OB-002, OB-003

**执行的命令**:

```sql
du -sh /gaussdb/data/base/pgsql_tmp
```

```sql
gsql -d 业务库名 -c "EXPLAIN (ANALYZE, BUFFERS, VERBOSE) /* 粘贴问题SQL */"
```

```sql
gsql -d 业务库名 -c "SELECT datname, temp_files, temp_bytes FROM pg_stat_database WHERE datname='业务库名';"
```

**关键发现**: 1. 临时文件目录占用超过150GB。2. 问题SQL的执行计划显示对核心大表`t_order`进行了全表扫描（Seq Scan），而历史计划显示应使用索引扫描。3. `pg_stat_database`显示`temp_files`和`temp_bytes`在短时间内暴增。4. SQL文本中包含优化器Hint `/*+ indexscan(t_order idx_order_time) */`，但执行计划中该Hint未生效。

**考虑的假设**: B1-RC-04, B1-RC-12
**排除的假设**: B1-RC-04：虽然work_mem较小，但根本原因是全表扫描产生了远超内存容量的中间数据，优化器选择错误计划是源头。

### 根因确认 [T+65m]

DBA对比了近期数据库的升级记录和该SQL的历史执行计划。发现一周前数据库版本从GaussDB 5.1升级到6.0。在测试环境中，使用相同数据和6.0版本，即使带有Hint，优化器也会因对数据分布的成本估算模型变更而忽略Hint，选择全表扫描。

**确认根因**: B1-RC-12
**证据**: 1. 版本升级记录与问题开始时间吻合。2. 在测试环境中复现了Hint失效现象。3. 查询`dbe_perf.statement`历史视图，确认该SQL在升级前的执行计划使用索引扫描，升级后变为全表扫描，尽管SQL文本（含Hint）未变。

### 修复措施

1. 紧急措施：终止当前所有运行的问题查询会话，释放磁盘临时文件空间。命令：`SELECT pg_terminate_backend(pid) FROM pg_stat_activity WHERE query LIKE '%关键报表%' AND state='active';` 随后手动清理临时文件目录。
2. 根本解决：与开发团队协同，重写问题SQL，移除失效的旧Hint，改用更稳定的优化器引导方式（如使用`set enable_seqscan=off;`会话级设置，或使用`pg_hint_plan`扩展创建更稳固的执行计划绑定）。
3. 长期措施：建立数据库版本升级后的核心SQL执行计划回归测试流程。

**修复操作**:

- 终止阻塞会话
- 清理临时文件
- 重写SQL优化器引导方案
- 建立计划回归测试流程
