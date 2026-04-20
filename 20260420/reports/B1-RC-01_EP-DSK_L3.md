# 因缺少索引导致全表扫描与磁盘排序，引发临时文件暴增和磁盘空间告警

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `B1-RC-01_EP-DSK_L3` |
| 生成模式 | direct |
| 根因 | B1-RC-01 — 缺少必要索引 |
| 表象入口 | OB-024 — 磁盘使用率超过阈值 |
| 入口组 | EP-DSK |
| 复杂度等级 | L2 (score=7) |
| 链路深度 | 4 |
| 涉及 OB 数 | 5 |
| 误导假设数 | 1 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 主备
- 节点数: 3
- 数据库版本: openGauss 5.0.0
- 关键配置:
  - `work_mem` = `4MB`
  - `temp_file_limit` = `-1`
  - `maintenance_work_mem` = `64MB`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| B1-RC-01 | RC | 缺少必要索引 | root_cause |
| OB-001 | OB | 全表扫描（Seq Scan） | intermediate |
| OB-002 | OB | 磁盘排序/Hash溢出（temp files生成） | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | intermediate |
| OB-005 | OB | 语句长时间running无进展 | intermediate |
| OB-024 | OB | 磁盘使用率超过阈值 | surface |

### 因果边

- **B1-RC-01** → **OB-001**: 由于缺少对高频查询条件（如 `user_id`）的索引，优化器无法选择索引扫描，只能对大型表 `t_order` 进行全表扫描以定位目标数据行。
- **OB-001** → **OB-002**: 全表扫描产生大量中间结果，后续的 `ORDER BY create_time` 操作因 `work_mem` 不足，无法在内存中完成排序，导致大量临时文件写入磁盘的 `temp_files` 目录。
- **OB-002** → **OB-004**: 磁盘排序的 I/O 操作比内存排序慢数个数量级，显著增加了单个查询的响应时间，导致业务监控告警。
- **OB-004** → **OB-005**: 查询响应时间变长，导致应用端连接池中的连接被长时间占用。当并发量维持不变时，越来越多的查询进入 `running` 状态并排队等待 I/O 资源，表现为长时间无进展。
- **OB-005** → **OB-024**: 大量长时间运行的查询持续生成临时文件（`temp_files`），这些文件在事务结束前不会被清理。并发堆积导致 `temp_files` 目录占用的磁盘空间快速增长，最终触发磁盘使用率告警。

## 误导假设

### 假设 1: B1-RC-02 — autoanalyze被禁用或阈值过高致analyze长期未执行

- 支持该假设的 OB: OB-001, OB-004
- 排除证据: DBA 通过 `gsql` 连接到数据库，查询 `pg_stat_all_tables` 视图：`SELECT schemaname, relname, last_autoanalyze, last_analyze FROM pg_stat_all_tables WHERE relname = 't_order';`。结果显示 `last_autoanalyze` 时间在1小时前，说明 `autoanalyze` 工作正常。进一步检查 `postgresql.conf` 中 `autovacuum_analyze_threshold` 和 `autovacuum_analyze_scale_factor` 配置，均为默认值，未发现异常。统计信息是最新的，因此排除了此假设。

## 诊断过程

### 告警触发 [T+0m]

DBA 收到监控系统告警，提示数据库主节点 `/data` 分区磁盘使用率超过90%阈值。登录服务器后，使用 `df -h` 命令确认 `/data` 分区使用率为92%，其中数据库数据目录 `/data/gaussdb/data` 占用空间异常增长。

**观察到的现象**: OB-024

### 排查过程 [T+10m]

DBA 首先定位空间占用大的目录。使用 `du -sh /data/gaussdb/data/* | sort -rh` 发现 `base/<oid>/` 目录（用户数据）和 `pg_tblspc/` 目录大小正常，但 `pg_log/` 和 `pg_xlog/` (WAL) 目录大小在合理范围。最终发现 `pg_tmp/`（临时文件目录）异常庞大，占用近30GB。检查当前运行的查询：`gsql -c "SELECT pid, query, state, wait_event_type, wait_event FROM dbe_perf.session_stat WHERE state='active' ORDER BY query_start;"`，发现大量会话执行着类似的 `SELECT ... FROM t_order WHERE user_id=? ORDER BY create_time LIMIT 10` 查询，且状态为 `active` 但已运行数分钟。同时，`dbe_perf.statement` 视图显示该语句平均执行时间从平时的几十毫秒飙升到数秒。

**观察到的现象**: OB-004, OB-005, OB-024

**执行的命令**:

```sql
df -h
```

```sql
du -sh /data/gaussdb/data/* | sort -rh
```

```sql
gsql -c "SELECT pid, query, state, wait_event_type, wait_event FROM dbe_perf.session_stat WHERE state='active' ORDER BY query_start;"
```

```sql
gsql -c "SELECT query, total_time, calls, mean_time FROM dbe_perf.statement WHERE query LIKE '%t_order%' ORDER BY mean_time DESC LIMIT 5;"
```

**关键发现**: 1. 磁盘空间主要被 `pg_tmp` 目录占用。2. 大量活跃会话在执行同一模式的高延迟查询。3. 该查询平均响应时间异常升高。

**考虑的假设**: B1-RC-01, B1-RC-02, B1-RC-04
**排除的假设**: B1-RC-02 (证据见 red_herrings), B1-RC-04 (检查 `work_mem` 配置为4MB，对于此查询的排序量可能不足，但这是次要因素，主要矛盾是输入数据量过大)

### 根因确认 [T+25m]

为了确认查询计划，DBA 对问题查询执行 `EXPLAIN (ANALYZE, BUFFERS) SELECT ...`。执行计划清晰显示了对 `t_order` 表（约5000万行）进行了 `Seq Scan`（全表扫描），并在 `Sort` 节点产生了 `Temp File: 10240 KB` 的磁盘排序。检查表 `t_order` 的索引：`gsql -c "\d+ t_order"`，发现仅有主键 `id` 的索引，而业务高频查询条件 `user_id` 和排序字段 `create_time` 上均无索引。这导致每个查询都需要扫描全表并做磁盘排序，产生大量临时文件。高并发下，临时文件堆积导致磁盘空间告警。

**确认根因**: B1-RC-01
**证据**: 1. `EXPLAIN` 计划显示对 `t_order` 进行了 `Seq Scan` 和 `Disk Sort`。2. `\d+ t_order` 命令输出确认 `user_id` 和 `create_time` 字段上缺少索引。3. 高并发执行此类查询时，`pg_tmp` 目录空间使用率与告警时间线吻合。

### 修复措施

1. 短期：在业务低峰期，为 `t_order` 表创建复合索引：`CREATE INDEX CONCURRENTLY idx_order_user_create ON t_order(user_id, create_time);`。2. 中期：清理临时文件目录（重启实例或等待当前事务结束可自动清理）。3. 长期：建立索引设计评审流程，对上线前的高频查询SQL进行执行计划审核。

**修复操作**:

- CREATE INDEX CONCURRENTLY idx_order_user_create ON t_order(user_id, create_time);
- 监控 `pg_tmp` 目录大小直至恢复正常
- 制定SQL审核规范
