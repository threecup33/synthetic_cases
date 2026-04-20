# work_mem配置过低导致磁盘排序文件激增，引发数据盘空间告警

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `B1-RC-04_EP-DSK_L1` |
| 生成模式 | direct |
| 根因 | B1-RC-04 — work_mem不足致磁盘排序 |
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
  - `work_mem` = `4MB`
  - `shared_buffers` = `16GB`
  - `max_connections` = `1000`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| B1-RC-04 | RC | work_mem不足致磁盘排序 | root_cause |
| OB-002 | OB | 磁盘排序/Hash溢出（temp files生成） | intermediate |
| OB-024 | OB | 磁盘使用率超过阈值 | surface |

### 因果边

- **B1-RC-04** → **OB-002**: 数据库全局参数 work_mem 设置过低（如 4MB），当并发执行包含排序（ORDER BY）或哈希聚合（GROUP BY）的复杂查询时，每个会话无法在分配的内存中完成排序操作，被迫将中间结果写入磁盘临时文件（temp files）。
- **OB-002** → **OB-024**: 大量并发查询持续生成临时文件，这些文件存储在数据库的临时表空间（默认位于数据目录的 pg_tblspc 或 base/pgsql_tmp 下），导致临时文件目录占用空间急剧增长，进而使得整个数据盘的使用率超过告警阈值（如 90%）。

## 诊断过程

### 告警触发 [T+0m]

DBA收到监控系统告警，提示数据库主节点（Primary）所在服务器的数据盘使用率已达到92%，超过90%的告警阈值。告警信息显示磁盘空间在过去2小时内快速消耗了约50GB。

**观察到的现象**: OB-024

### 排查过程 [T+10m]

DBA登录主节点，首先检查数据库数据目录大小，发现 `base` 目录下的 `pgsql_tmp` 子目录异常巨大。随后检查当前正在运行的查询和系统状态。

**观察到的现象**: OB-002

**执行的命令**:

```sql
df -h /data/gaussdb/data
```

```sql
du -sh /data/gaussdb/data/base/pgsql_tmp/* | sort -rh | head -20
```

```sql
gsql -d postgres -c "SELECT pid, query, state FROM dbe_perf.session_stat_activity WHERE state = 'active' AND query LIKE '%ORDER BY%' OR query LIKE '%GROUP BY%' LIMIT 10;"
```

```sql
gsql -d postgres -c "SELECT datname, temp_files, temp_bytes FROM dbe_perf.session_stat_database WHERE datname NOT LIKE 'template%';"
```

```sql
gsql -d postgres -c "SHOW work_mem;"
```

**关键发现**: 1. `/data/gaussdb/data/base/pgsql_tmp` 目录占用超过45GB空间，内部有大量 `pgsql_tmp*.` 文件。2. `dbe_perf.session_stat_activity` 视图显示有数十个活跃查询正在执行包含 `ORDER BY` 或 `GROUP BY` 的复杂报表SQL。3. `dbe_perf.session_stat_database` 显示业务数据库的 `temp_files` 计数和 `temp_bytes` 在过去几小时内急剧上升。4. 数据库参数 `work_mem` 的值为 `4MB`。

**考虑的假设**: C3-RC-03, C3-RC-05
**排除的假设**: C3-RC-03（表/索引膨胀致空间持续增长）: 检查 `pg_relation_size` 和最近表增长情况，未发现单表或索引有异常膨胀。, C3-RC-05（日志文件无限增长）: 检查 `pg_log` 目录大小正常，且日志已按策略轮转。

### 根因确认 [T+25m]

结合临时文件激增和大量排序查询同时出现的现象，以及极低的 work_mem 配置，确认根因。

**确认根因**: B1-RC-04
**证据**: 1. 系统视图 `dbe_perf.session_stat_database` 中 `temp_bytes` 的突增与磁盘空间消耗时间线完全吻合。2. 当前 `work_mem=4MB` 的配置，对于并发执行的、需要处理大量中间结果集的排序/聚合查询而言严重不足。3. 通过 `EXPLAIN ANALYZE` 分析一个典型慢查询，其执行计划明确显示 `Sort Method: external merge Disk: 123456kB`，证实了排序操作溢出了内存。

### 修复措施

临时清理磁盘空间并调整数据库参数，长期优化查询。

**修复操作**:

- 1. 在业务低峰期，重启数据库实例以清理所有临时文件（`pgsql_tmp` 目录下的文件在会话结束时会被清理，但重启是最快方式）。
- 2. 使用 gsql 连接数据库，动态调整 `work_mem` 参数：`ALTER SYSTEM SET work_mem TO '64MB';` 并执行 `SELECT pg_reload_conf();` 使其生效。该值基于服务器可用内存和并发连接数估算。
- 3. 建议应用层对部分超大结果集的报表查询进行分页或增加过滤条件，减少单次排序数据量。
- 4. 将调整后的 `work_mem` 参数写入 `postgresql.conf` 配置文件，确保重启后生效。
