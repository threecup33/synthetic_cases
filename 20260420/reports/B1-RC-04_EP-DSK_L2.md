# work_mem配置过低致高并发排序查询耗尽磁盘空间

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `B1-RC-04_EP-DSK_L2` |
| 生成模式 | direct |
| 根因 | B1-RC-04 — work_mem不足致磁盘排序 |
| 表象入口 | OB-024 — 磁盘使用率超过阈值 |
| 入口组 | EP-DSK |
| 复杂度等级 | L2 (score=4) |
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
  - `shared_buffers` = `16GB`
  - `max_connections` = `1000`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| B1-RC-04 | RC | work_mem不足致磁盘排序 | root_cause |
| OB-002 | OB | 磁盘排序/Hash溢出（temp files生成） | intermediate |
| OB-026 | OB | temp_files目录占用过大 | intermediate |
| OB-024 | OB | 磁盘使用率超过阈值 | surface |

### 因果边

- **B1-RC-04** → **OB-002**: 数据库实例的work_mem参数配置过低（如4MB），当并发执行包含排序（ORDER BY）或哈希聚合（GROUP BY）的查询时，每个会话的排序/哈希操作所需内存超过work_mem限制，数据库被迫将中间结果写入磁盘临时文件（temp files）。
- **OB-002** → **OB-026**: 大量并发查询持续生成临时文件，这些文件存储在数据库的临时文件目录（如pg_tblspc下的临时表空间或默认的base/pgsql_tmp目录）中。由于业务查询模式复杂且并发高，临时文件累积速度极快，导致该目录占用的磁盘空间急剧增长。
- **OB-026** → **OB-024**: 临时文件目录所在的文件系统分区磁盘空间被快速消耗，当使用率超过监控告警阈值（如85%）时，触发磁盘空间告警。这是DBA最先观察到的表象。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发告警，显示数据库主节点（Primary）的 `/data` 分区磁盘使用率在2小时内从65%快速上升至92%，并持续增长。告警信息为磁盘空间即将耗尽。

**观察到的现象**: OB-024

### 排查过程 [T+10m]

DBA登录主节点，首先使用 `df -h` 确认 `/data` 分区使用率已达94%。定位到占用空间最大的目录为数据库数据目录下的 `base/pgsql_tmp`。使用 `du -sh` 和 `ls -lh` 命令发现该目录下存在大量以 `pgsql_tmp` 开头的临时文件，总大小超过200GB，且文件数量仍在快速增加。同时，业务侧反馈多个报表查询响应变慢（OB-004）。

**观察到的现象**: OB-026, OB-004

**执行的命令**:

```sql
df -h /data
```

```sql
du -sh /data/openGauss/data/base/pgsql_tmp
```

```sql
ls -lh /data/openGauss/data/base/pgsql_tmp | head -20
```

```sql
gsql -d postgres -c "SELECT count(*) FROM pg_stat_activity WHERE state='active';"
```

```sql
gsql -d postgres -c "SELECT datname, pid, query FROM pg_stat_activity WHERE query LIKE '%ORDER BY%' OR query LIKE '%GROUP BY%';" | head -5
```

**关键发现**: 1. `/data/openGauss/data/base/pgsql_tmp` 目录异常巨大（>200GB）。2. 活动会话中有大量正在执行包含 ORDER BY 或 GROUP BY 子句的复杂查询。

**考虑的假设**: C3-RC-03, C3-RC-05, B1-RC-04
**排除的假设**: C3-RC-03: 表/索引膨胀致空间持续增长。使用 `gsql` 查询 `pg_relation_size` 确认核心业务表大小稳定，未发现异常增长。, C3-RC-05: 日志文件无限增长。检查 `pg_log` 目录，日志文件大小正常且已配置日志轮转。

### 根因确认 [T+25m]

DBA进一步分析临时文件产生的根源。查询 `dbe_perf.session_stat` 视图，发现大量会话的 `temp_files` 和 `temp_bytes` 指标非常高。同时，检查数据库关键内存参数，发现 `work_mem` 被设置为全局默认的4MB。结合业务查询特征（多表关联、大结果集排序），判断此配置对于当前并发负载严重不足。

**确认根因**: B1-RC-04
**证据**: 1. 执行 `gsql -d postgres -c "SHOW work_mem;"` 确认 `work_mem=4MB`。2. 执行 `gsql -d postgres -c "SELECT pid, query_start, query, temp_files, temp_bytes FROM dbe_perf.session_stat WHERE temp_files > 0 ORDER BY temp_bytes DESC LIMIT 10;"`，结果显示排名靠前的会话 `temp_bytes` 均超过百MB，且其查询语句均包含多字段排序或哈希聚合。这直接证明了低 `work_mem` 设置导致大量磁盘排序，进而生成海量临时文件。

### 修复措施

采取临时措施与长期优化相结合的方式解决问题。

**修复操作**:

- 紧急清理：在业务低峰期，重启数据库实例（`gs_ctl restart -D /data/openGauss/data`）以清空 `pgsql_tmp` 目录下的临时文件，立即释放磁盘空间。
- 参数优化：根据服务器总内存和并发连接数，在 `postgresql.conf` 中将 `work_mem` 从 4MB 调整为 64MB。使用 `gs_guc reload -D /data/openGauss/data -c "work_mem=64MB"` 使配置生效。
- 会话级调整：对于特定的超复杂查询，在应用层或SQL中通过 `SET work_mem='256MB'` 进行会话级调优。
- 查询优化：建议开发团队对部分报表查询进行优化，例如增加筛选条件、使用更高效的索引或分页查询，减少单次排序的数据量。
