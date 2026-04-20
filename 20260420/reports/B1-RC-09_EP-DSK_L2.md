# 并行查询配置过高导致临时文件激增及磁盘空间告警

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `B1-RC-09_EP-DSK_L2` |
| 生成模式 | direct |
| 根因 | B1-RC-09 — 并行查询配置不当 |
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
  - `max_parallel_workers_per_gather` = `16`
  - `work_mem` = `4MB`
  - `temp_file_limit` = `-1`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| B1-RC-09 | RC | 并行查询配置不当 | root_cause |
| OB-002 | OB | 磁盘排序/Hash溢出（temp files生成） | intermediate |
| OB-027 | OB | pg_database_size突增 | intermediate |
| OB-024 | OB | 磁盘使用率超过阈值 | surface |

### 因果边

- **B1-RC-09** → **OB-002**: 并行查询配置不当（max_parallel_workers_per_gather设置过高）导致大量并行工作进程同时执行复杂排序或哈希连接，每个进程分配的work_mem不足，无法在内存中完成操作，从而大量生成临时文件（temp files）。
- **OB-002** → **OB-027**: 大量临时文件（temp files）在数据库实例的临时表空间（pg_tblspc）或默认表空间（base/pg_tmp）中生成并累积，导致数据库目录（pg_database_size）的磁盘占用空间在短时间内急剧增加。
- **OB-027** → **OB-024**: 数据库目录（pg_database_size）的异常快速增长，迅速消耗了数据盘（通常是挂载在 /data 或 /gaussdb/data 下的分区）的可用空间，导致磁盘使用率超过告警阈值（如90%）。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发磁盘使用率告警，显示主库数据目录所在磁盘使用率已达到95%，超过90%的告警阈值。告警信息显示空间在过去2小时内快速增长了约200GB。

**观察到的现象**: OB-024

### 排查过程 [T+15m]

登录主库节点，首先检查数据库整体大小和表空间使用情况，发现数据库总大小异常增长，但具体表（user_tables）的大小并未显著变化。随后检查临时文件目录。

**观察到的现象**: OB-027, OB-002

**执行的命令**:

```sql
gsql -d postgres -c "SELECT pg_database_size('my_db');"
```

```sql
gsql -d my_db -c "SELECT schemaname, tablename, pg_total_relation_size(schemaname||'.'||tablename) FROM pg_tables WHERE schemaname NOT IN ('pg_catalog', 'information_schema') ORDER BY 3 DESC LIMIT 10;"
```

```sql
du -sh /gaussdb/data/data/base/pg_tmp*
```

```sql
find /gaussdb/data/data/base/pg_tmp* -type f -name "pgsql_tmp*" | wc -l
```

**关键发现**: 数据库总大小（pg_database_size）比2小时前增长了约180GB，但最大的用户表大小未变。临时文件目录（/gaussdb/data/data/base/pg_tmp*）下存在数万个临时文件，总大小约180GB，与空间增长量吻合。

**考虑的假设**: B1-RC-03, C3-RC-03, B1-RC-09
**排除的假设**: B1-RC-03: autovacuum被禁用或配置不当。检查pg_stat_user_tables，n_dead_tup未显著积累，且autovacuum进程运行正常。, C3-RC-03: 表/索引膨胀致空间持续增长。使用gs_clean检查表膨胀率，未发现异常膨胀的表。

### 根因确认 [T+45m]

进一步分析当前正在运行的查询和近期慢查询日志，发现多个复杂分析查询（包含多表JOIN和ORDER BY）的执行计划显示使用了并行查询，且并行度很高。检查相关配置参数。

**确认根因**: B1-RC-09
**证据**: 1. 查询 `SELECT pid, query, query_start FROM pg_stat_activity WHERE state = 'active' AND query LIKE '%Parallel%';` 发现多个活跃查询使用了并行计划。
2. 查询 `SHOW max_parallel_workers_per_gather;` 结果为16，而系统CPU核数为32。
3. 查询 `SHOW work_mem;` 结果为4MB。
4. 分析其中一个慢查询的执行计划（EXPLAIN ANALYZE），显示其使用了16个并行工作进程，且由于work_mem不足（每个进程仅4MB），在Hash Join或Sort阶段生成了大量临时文件到磁盘。
5. 计算：16个并行进程 * 4MB work_mem = 64MB 总内存预算，对于处理大量中间结果集远远不够，迫使大量数据溢出到磁盘。

### 修复措施

临时清理磁盘空间并调整并行查询配置，避免短期内再次触发。

**修复操作**:

- 重启数据库实例以强制清理所有临时文件（在业务低峰期执行）。
- 使用gs_guc工具动态调整参数：`gs_guc set -I all -N all -c "max_parallel_workers_per_gather=4"` 将并行度从16降至4。
- 根据系统总内存和并发度，适当调大work_mem：`gs_guc set -I all -N all -c "work_mem=32MB"`。
- 建议业务侧对超大型查询进行分批处理或优化查询逻辑。
- 设置temp_file_limit参数限制单个查询可使用的临时文件总大小，防止单个查询耗尽磁盘。
