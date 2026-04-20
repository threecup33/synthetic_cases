# 高并发连接导致临时文件激增引发磁盘空间告警

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `B1-RC-10_EP-DSK_L2` |
| 生成模式 | direct |
| 根因 | B1-RC-10 — 连接数过高致资源争抢 |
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
  - `max_connections` = `3000`
  - `work_mem` = `4MB`
  - `temp_file_limit` = `-1`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| B1-RC-10 | RC | 连接数过高致资源争抢 | root_cause |
| OB-002 | OB | 磁盘排序/Hash溢出（temp files生成） | intermediate |
| OB-026 | OB | temp_files目录占用过大 | intermediate |
| OB-024 | OB | 磁盘使用率超过阈值 | surface |

### 因果边

- **B1-RC-10** → **OB-002**: 大量并发连接同时执行复杂查询，每个连接分配的 work_mem 有限，当并发排序或哈希操作所需内存超过 work_mem 时，数据库被迫将中间结果写入磁盘临时文件，导致磁盘排序/Hash溢出。
- **OB-002** → **OB-026**: 大量并发连接持续生成临时文件，这些文件累积在数据库的临时文件目录（如 pg_tblspc 或 base/pgsql_tmp）下，导致该目录占用的磁盘空间急剧增长。
- **OB-026** → **OB-024**: 临时文件目录占用空间持续增长，最终耗尽数据库所在文件系统的可用空间，触发磁盘使用率超过阈值的告警。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发磁盘使用率告警，显示主库（Primary）数据盘使用率超过90%。告警信息显示为 `/data/gaussdb` 目录空间不足。

**观察到的现象**: OB-024

### 排查过程 [T+10m]

DBA登录主库，首先检查数据库整体大小和表空间使用情况，未发现单个数据库或表异常膨胀。随后检查WAL日志和归档目录，大小正常。最后检查临时文件目录。

**观察到的现象**: OB-026

**执行的命令**:

```sql
gsql -d postgres -c "SELECT datname, pg_database_size(datname) FROM pg_database ORDER BY 2 DESC;"
```

```sql
df -h /data/gaussdb
```

```sql
du -sh /data/gaussdb/data/base/pgsql_tmp/* 2>/dev/null | sort -rh | head -20
```

**关键发现**: `/data/gaussdb/data/base/pgsql_tmp` 目录占用超过200GB空间，远超正常水平。目录下存在大量以 `pgsql_tmp` 开头的临时文件。

**考虑的假设**: C3-RC-03, C3-RC-05
**排除的假设**: C3-RC-03（表/索引膨胀）：检查 `pg_stat_user_tables` 的 `n_dead_tup` 和 `pg_relation_size`，未发现异常膨胀的表。, C3-RC-05（日志文件无限增长）：检查 `pg_log` 和 `gs_profile` 目录大小，均在配置的日志轮转策略范围内，大小正常。

### 排查过程 [T+25m]

DBA怀疑是大量并发查询导致临时文件生成。检查当前活跃会话和临时文件统计信息。

**观察到的现象**: OB-002, OB-018

**执行的命令**:

```sql
gsql -d postgres -c "SELECT count(*) FROM pg_stat_activity WHERE state='active';"
```

```sql
gsql -d postgres -c "SELECT pid, query, temp_files, temp_bytes FROM dbe_perf.session_stat WHERE temp_files > 0 ORDER BY temp_bytes DESC LIMIT 20;"
```

```sql
gsql -d postgres -c "SHOW work_mem;"
```

```sql
gsql -d postgres -c "SELECT sum(temp_files) as total_temp_files, pg_size_pretty(sum(temp_bytes)) as total_temp_size FROM dbe_perf.session_stat;"
```

**关键发现**: 1. 当前活跃连接数高达1800+，接近 `max_connections` 上限。2. `session_stat` 视图显示大量会话的 `temp_files` 和 `temp_bytes` 值非常高。3. `work_mem` 配置为4MB，对于当前复杂的报表查询可能偏小。4. 临时文件总量与 `du` 命令查看到的空间占用吻合。

**考虑的假设**: B1-RC-04, B1-RC-10
**排除的假设**: B1-RC-04（work_mem不足致磁盘排序）：虽然work_mem配置较小是诱因，但根本原因是过高的并发连接数放大了这一问题。单个连接work_mem不足在低并发下可能不显著，高并发下则导致海量临时文件同时产生。

### 根因确认 [T+40m]

结合高并发连接数和普遍存在的磁盘排序现象，确认根因。进一步分析应用日志，发现此时正值业务高峰，大量报表任务并发启动。

**确认根因**: B1-RC-10
**证据**: 1. `pg_stat_activity` 显示活跃连接数异常高（1800+）。2. `dbe_perf.session_stat` 显示高比例会话存在 `temp_files`，且 `temp_bytes` 总量巨大。3. 临时文件目录空间占用与统计信息匹配。4. 业务确认此时有大量并发报表查询。这形成了“高并发连接 -> 每个连接work_mem不足 -> 大量并发磁盘排序 -> 临时文件目录爆满 -> 磁盘使用率告警”的完整证据链。

### 修复措施

采取紧急措施清理空间并调整配置，长期优化应用连接管理。

**修复操作**:

- 紧急清理：重启数据库实例（在业务低峰期），自动清理临时文件目录，释放磁盘空间。
- 参数调整：临时将 `work_mem` 从 4MB 调整为 16MB，以减少单个查询产生临时文件的概率。同时评估并计划降低 `max_connections` 至合理水平。
- 应用优化：推动业务侧改造，使用连接池（如PgBouncer）复用数据库连接，避免为每个报表任务创建独立连接。将部分报表查询改为异步任务，错峰执行。
- 监控增强：增加对 `dbe_perf.session_stat.temp_bytes` 总和的监控，并设置对 `pg_stat_activity` 中活跃连接数的阈值告警。
