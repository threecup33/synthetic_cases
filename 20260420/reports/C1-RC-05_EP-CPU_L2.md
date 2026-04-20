# 报表系统上线后数据库CPU持续飙高

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `C1-RC-05_EP-CPU_L2` |
| 生成模式 | direct |
| 根因 | C1-RC-05 — 大量复杂排序/聚合并发执行 |
| 表象入口 | OB-016 — CPU使用率持续超过90% |
| 入口组 | EP-CPU |
| 复杂度等级 | L1 (score=4) |
| 链路深度 | 3 |
| 涉及 OB 数 | 3 |
| 误导假设数 | 0 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 主备
- 节点数: 2
- 数据库版本: openGauss 5.0.0
- 关键配置:
  - `work_mem` = `4MB`
  - `max_connections` = `1000`
  - `shared_buffers` = `16GB`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| C1-RC-05 | RC | 大量复杂排序/聚合并发执行 | root_cause |
| OB-002 | OB | 磁盘排序/Hash溢出（temp files生成） | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | intermediate |
| OB-016 | OB | CPU使用率持续超过90% | surface |

### 因果边

- **C1-RC-05** → **OB-002**: 多个并发查询同时执行包含 ORDER BY、GROUP BY 或 DISTINCT 的复杂操作，每个查询都需要在内存或磁盘上进行大规模数据排序或哈希聚合。当并发量高且数据量大时，单个查询的 work_mem 可能不足，导致大量临时文件（temp files）被生成到磁盘，这是排序/聚合操作无法完全在内存中完成的直接表现。
- **OB-002** → **OB-004**: 磁盘排序和哈希溢出（生成临时文件）的 I/O 操作远慢于内存操作。当大量查询同时进行磁盘排序时，I/O 子系统成为瓶颈，导致每个查询的物理执行时间（尤其是排序/聚合阶段）显著增加，进而使得查询的整体响应时间（Response Time）异常升高。
- **OB-004** → **OB-016**: 查询响应时间升高意味着每个查询在数据库进程中占用的 CPU 时间片变长。由于大量并发查询长时间处于活跃执行状态（而非等待），它们持续消耗 CPU 周期进行数据计算、比较和内存管理，导致整个数据库节点的 CPU 使用率被推高并持续维持在 90% 以上。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发告警，显示主数据库节点（Primary）的 CPU 使用率持续超过 95%，持续时间超过 15 分钟。通过操作系统命令 top 确认，占用 CPU 的主要是多个 gaussdb 进程。

**观察到的现象**: OB-016

### 排查过程 [T+5m]

登录主节点，使用 gsql 连接数据库，首先检查当前活跃会话和慢查询。

**观察到的现象**: OB-002, OB-004, OB-018

**执行的命令**:

```sql
gsql -d postgres -c "SELECT pid, query_start, state, query FROM pg_stat_activity WHERE state='active' AND backend_type='client backend' ORDER BY query_start;"
```

```sql
gsql -d postgres -c "SELECT datname, temp_files, temp_bytes FROM pg_stat_database WHERE datname NOT IN ('template0', 'template1', 'postgres');"
```

```sql
gsql -d postgres -c "SELECT * FROM dbe_perf.session_stat WHERE query LIKE '%ORDER BY%' OR query LIKE '%GROUP BY%' OR query LIKE '%DISTINCT%';"
```

**关键发现**: 1. 发现大量（约50个）活跃会话，其查询语句均包含复杂的多表 JOIN 后接 ORDER BY 或 GROUP BY 子句，来自新上线的报表系统。2. 业务数据库的 temp_files 和 temp_bytes 在告警时段内急剧增长。3. 会话统计显示这些查询的执行时间都已超过正常值数倍。

**考虑的假设**: C1-RC-01, C1-RC-02, C1-RC-05
**排除的假设**: C1-RC-01：查询计划显示虽然涉及多表，但主要表都有索引，Seq Scan 不是主要模式。, C1-RC-02：查询并非简单的点查或短查询，而是复杂的分析型查询，不符合‘高并发短查询’特征。

### 根因确认 [T+20m]

进一步分析单个问题查询的执行计划，并检查系统临时目录。

**确认根因**: C1-RC-05
**证据**: 1. 对其中一个典型慢查询执行 EXPLAIN (ANALYZE, BUFFERS)，显示执行计划中 Sort 和 HashAggregate 节点的 `Work_mem used` 远低于 `Work_mem wanted`，且 `Temp File: number of blocks written` 数值巨大，确认发生了磁盘排序/聚合。2. 操作系统 `df -h` 和 `ls -lh` 检查 `$GAUSSHOME/pg_tblspc` 下的临时文件空间，发现空间使用率在告警期间快速增长。3. 结合业务确认，报表系统在告警时间点启动了定时批量任务，并发执行了数十个包含复杂排序和聚合的报表查询。

### 修复措施

临时缓解与长期优化。

**修复操作**:

- 【临时】与业务方协调，暂时降低报表任务的并发度，分批执行。
- 【调优】根据查询的数据量评估，在会话级或针对特定查询调高 `work_mem` 参数（例如 SET work_mem='64MB'），使更多排序/聚合操作在内存中完成。
- 【优化】建议开发团队对报表SQL进行优化，检查是否可以通过增加过滤条件减少排序/聚合的数据量，或为排序/分组字段增加合适的复合索引。
- 【监控】加强对于 `pg_stat_statements` 中排序/聚合操作和临时文件生成的监控告警。
