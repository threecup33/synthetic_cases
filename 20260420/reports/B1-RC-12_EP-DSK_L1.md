# Hint失效导致报表查询生成海量临时文件，引发磁盘空间告警

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `B1-RC-12_EP-DSK_L1` |
| 生成模式 | direct |
| 根因 | B1-RC-12 — Hint或Plan guide失效 |
| 表象入口 | OB-024 — 磁盘使用率超过阈值 |
| 入口组 | EP-DSK |
| 复杂度等级 | L2 (score=3) |
| 链路深度 | 2 |
| 涉及 OB 数 | 2 |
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
| OB-002 | OB | 磁盘排序/Hash溢出（temp files生成） | intermediate |
| OB-024 | OB | 磁盘使用率超过阈值 | surface |

### 因果边

- **B1-RC-12** → **OB-002**: 由于Hint失效，优化器未能使用正确的索引，而是选择了错误的执行计划，导致一个高并发报表查询需要进行大规模排序和Hash连接，超出了work_mem配置，从而在磁盘上生成了大量临时文件（temp files）。
- **OB-002** → **OB-024**: 大量并发查询持续生成临时文件，这些文件堆积在数据库临时目录（如`$GAUSSLOG/pg_tmp`或`$GAUSSDATA/base/pgsql_tmp`）下，快速消耗磁盘空间，最终触发磁盘使用率告警。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发告警，显示数据库主节点（CN）的`/data`分区磁盘使用率超过90%阈值，且仍在持续增长。

**观察到的现象**: OB-024

### 排查过程 [T+10m]

DBA登录告警节点，首先检查数据库数据目录大小，发现`pg_database_size`并未显著增长。转而检查系统临时目录和数据库临时文件目录。

**观察到的现象**: OB-026

**执行的命令**:

```sql
df -h /data
```

```sql
du -sh $GAUSSDATA/*
```

```sql
du -sh $GAUSSLOG/pg_tmp/*
```

```sql
gsql -d postgres -c "SELECT datname, pg_database_size(datname) FROM pg_database ORDER BY 2 DESC;"
```

**关键发现**: `/data`分区使用率已达92%。数据库数据目录大小稳定，但`$GAUSSLOG/pg_tmp`目录占用超过200GB，且内部有大量以`pgsql_tmp`开头的文件。

**考虑的假设**: C3-RC-02, C3-RC-03
**排除的假设**: C3-RC-03（表/索引膨胀）：`pg_database_size`查询显示数据库总大小未突增，排除此原因。

### 根因确认 [T+25m]

定位到临时文件问题后，DBA查询`dbe_perf.session_stat_activity`视图，发现大量活跃会话正在执行同一个复杂的报表SQL，状态为`active`。进一步分析该SQL的执行计划。

**确认根因**: B1-RC-12
**证据**: 1. 通过`gsql`执行`EXPLAIN (ANALYZE, BUFFERS) ...`分析问题SQL，发现其执行计划未使用开发人员指定的`/*+ indexscan(tbl idx_col) */` Hint，而是选择了全表扫描后进行排序和Hash连接。
2. 检查`pg_hint_plan`扩展状态（如启用）及Hint语法，确认Hint本身书写正确。
3. 对比关闭优化器特定开关（如`enable_seqscan`）前后的执行计划，确认优化器因统计信息更新后对选择度估算变化，导致其认为忽略Hint、选择新计划成本更低，从而造成Hint失效。
4. 大量并发执行此低效计划，每个会话都因排序和Hash超出`work_mem`而生成数百MB的临时文件，导致磁盘空间被快速占满。

### 修复措施

临时清理磁盘空间并修复SQL执行计划。

**修复操作**:

- 1. 紧急联系业务方，暂时停止报表任务。
- 2. 手动清理`$GAUSSLOG/pg_tmp`目录下的历史临时文件（确认无活跃进程在使用后）。
- 3. 与开发人员确认业务逻辑，使用`pg_hint_plan`创建更稳固的Plan Guide（Outline）来固定该SQL的执行计划，强制使用索引扫描。
- 4. 在测试环境验证新Plan Guide的有效性后，在生产环境部署。
- 5. 考虑优化`work_mem`参数或对SQL进行业务逻辑拆分，减少单次操作的数据量。
