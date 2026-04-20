# 并行查询配置不当引发临时文件激增导致磁盘空间告警

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `B1-RC-09_EP-DSK_L1` |
| 生成模式 | direct |
| 根因 | B1-RC-09 — 并行查询配置不当 |
| 表象入口 | OB-024 — 磁盘使用率超过阈值 |
| 入口组 | EP-DSK |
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
  - `max_parallel_workers_per_gather` = `8`
  - `work_mem` = `64MB`
  - `temp_file_limit` = `-1`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| B1-RC-09 | RC | 并行查询配置不当 | root_cause |
| OB-026 | OB | temp_files目录占用过大 | intermediate |
| OB-024 | OB | 磁盘使用率超过阈值 | surface |

### 因果边

- **B1-RC-09** → **OB-026**: 并行查询配置不当（max_parallel_workers_per_gather 设置过高）导致大量并发排序/哈希操作，每个工作进程都可能因 work_mem 不足而生成临时文件，临时文件总量远超预期。
- **OB-026** → **OB-024**: 大量并发生成的临时文件（temp files）在数据库数据目录下的 pg_tblspc 或临时表空间目录中快速累积，直接占用了大量磁盘空间，导致磁盘使用率迅速超过告警阈值。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发磁盘使用率告警，显示主库（Primary）节点的数据盘使用率在短时间内从70%飙升至95%。告警信息提示剩余空间不足。

**观察到的现象**: OB-024

### 排查过程 [T+10m]

DBA登录主库节点，首先使用系统命令检查磁盘空间占用情况，发现数据库数据目录下的临时文件目录（pg_tblspc/xxx/PG_xxx_yyy/Temp）占用空间异常巨大。随后连接数据库，检查当前活动会话和资源使用情况。

**观察到的现象**: OB-026, OB-018

**执行的命令**:

```sql
df -h /data/gaussdb/data
```

```sql
du -sh /data/gaussdb/data/pg_tblspc/*/*/Temp
```

```sql
gsql -d postgres -c "SELECT pid, query, state, wait_event FROM dbe_perf.session_stat_activity WHERE state = 'active' AND query NOT LIKE '%dbe_perf%' ORDER BY query_start;"
```

```sql
gsql -d postgres -c "SELECT datname, temp_files, temp_bytes FROM pg_stat_database WHERE datname NOT IN ('template0', 'template1', 'postgres');"
```

**关键发现**: 1. 临时文件目录占用超过200GB。2. 当前有多个活跃会话正在执行复杂的分析型查询（包含多表JOIN和GROUP BY）。3. pg_stat_database视图显示业务数据库的temp_files和temp_bytes在告警时段内急剧增长。

**考虑的假设**: C3-RC-03, C3-RC-05, B1-RC-09
**排除的假设**: C3-RC-03（表/索引膨胀）：通过检查表大小变化历史，未发现特定表在短时间内急剧膨胀。, C3-RC-05（日志文件无限增长）：检查pg_log目录大小正常，且日志轮转配置正确。

### 根因确认 [T+30m]

DBA进一步分析问题查询的执行计划，并检查相关配置参数。

**确认根因**: B1-RC-09
**证据**: 使用gsql的EXPLAIN (ANALYZE, VERBOSE)分析一个典型慢查询，发现其执行计划使用了并行扫描（Gather），并行度为8。结合show max_parallel_workers_per_gather;确认该参数被设置为8。在高并发场景下，多个此类查询同时执行，每个查询的8个工作进程都可能因work_mem（64MB）不足以容纳排序或哈希表而溢出到磁盘，瞬间产生大量临时文件（8 workers * N queries）。将max_parallel_workers_per_gather临时调整为2后，临时文件生成速率显著下降，磁盘空间增长趋势得到遏制。

### 修复措施

调整并行查询配置，并清理临时文件释放空间。

**修复操作**:

- 在业务低峰期，通过gsql执行：ALTER SYSTEM SET max_parallel_workers_per_gather TO 2; 并重启实例使配置生效。
- 评估work_mem设置，根据业务负载特点进行适当优化。
- 在确认无活跃查询使用临时文件后，安全地清理了累积的临时文件目录。
- 设置合理的temp_file_limit参数，防止单个查询耗尽磁盘空间。
