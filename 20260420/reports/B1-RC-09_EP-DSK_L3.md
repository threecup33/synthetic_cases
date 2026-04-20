# 并行查询配置激进引发临时文件风暴致磁盘空间告警

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `B1-RC-09_EP-DSK_L3` |
| 生成模式 | direct |
| 根因 | B1-RC-09 — 并行查询配置不当 |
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
  - `max_connections` = `1000`
  - `shared_buffers` = `32GB`
  - `work_mem` = `64MB`
  - `max_parallel_workers_per_gather` = `32`
  - `temp_file_limit` = `-1`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| B1-RC-09 | RC | 并行查询配置不当 | root_cause |
| OB-004 | OB | 查询响应时间异常升高 | intermediate |
| OB-002 | OB | 磁盘排序/Hash溢出（temp files生成） | intermediate |
| OB-026 | OB | temp_files目录占用过大 | intermediate |
| OB-027 | OB | pg_database_size突增 | intermediate |
| OB-024 | OB | 磁盘使用率超过阈值 | surface |

### 因果边

- **B1-RC-09** → **OB-004**: 由于 max_parallel_workers_per_gather 被设置为一个过高的值（如32），导致优化器为大量查询生成了并行计划。当这些查询并发执行时，每个并行工作进程都需要独立的 work_mem 内存用于排序和哈希操作。由于系统总内存有限，大量并发并行查询导致每个进程实际可用的 work_mem 被严重稀释，无法在内存中完成排序，从而引发查询性能急剧下降。
- **OB-004** → **OB-002**: 查询响应时间变慢后，DBA或监控系统会观察到大量查询处于运行状态。通过检查 pg_stat_activity 和 dbe_perf.session_memory，发现这些慢查询的排序和哈希操作因 work_mem 不足而频繁溢出到磁盘，在 pg_stat_statements 中观察到 `temp_blks_written` 指标异常增高，并在 pg_log 中看到大量 `temporary file` 相关的日志。
- **OB-002** → **OB-026**: 大量并发查询产生的磁盘排序和哈希溢出，导致在数据库的临时文件目录（如 `base/pgsql_tmp`）下生成海量的临时文件。这些文件在查询结束后可能不会立即被清理（特别是当查询被中断或连接异常断开时），导致临时文件目录的磁盘空间占用持续快速增长。
- **OB-026** → **OB-027**: 临时文件目录位于数据库的数据目录内。`pg_database_size()` 函数计算的是整个数据目录（包括临时文件）的大小。因此，临时文件目录（`pgsql_tmp`）的异常膨胀会直接导致 `pg_database_size` 查询结果出现突增，即使业务表数据量本身没有显著变化。
- **OB-027** → **OB-024**: 数据库数据目录所在的文件系统磁盘使用率，是其上所有文件（包括数据文件、WAL日志、临时文件等）占用空间的总和。`pg_database_size` 的突增，直接反映了数据目录总大小的快速增长。当这种增长持续且未被控制时，最终会触发文件系统级别的磁盘使用率告警阈值（如90%）。

## 误导假设

### 假设 1: B1-RC-01 — 缺少必要索引

- 支持该假设的 OB: OB-004
- 排除证据: DBA首先怀疑是缺少索引导致全表扫描。通过使用 `gsql` 连接数据库，对响应时间最慢的几个查询执行 `EXPLAIN (ANALYZE, BUFFERS)`。分析执行计划发现，慢查询确实使用了并行顺序扫描（Parallel Seq Scan），但扫描前都使用了高效的索引条件过滤（Index Cond），且 `Index Scan` 或 `Index Only Scan` 的成本估算占比很低。进一步查询 `dbe_perf.statement` 视图，确认这些语句在过去一直有合适的索引且执行计划稳定，排除了因缺少索引导致全表扫描的假设。

## 诊断过程

### 告警触发 [T+0m]

监控平台触发告警，显示数据库主节点（Primary）`/data/gaussdb` 目录所在磁盘使用率在2小时内从75%快速上升至92%，超过90%的告警阈值。告警信息包含文件系统路径和当前使用率。

**观察到的现象**: OB-024

### 排查过程 [T+15m]

DBA登录主节点，首先使用 `df -h` 和 `du -sh /data/gaussdb/*` 命令确认是数据目录占用异常。发现 `pgsql_tmp` 目录大小异常，达到数百GB。同时，业务方反馈多个核心报表查询超时。通过 `gsql` 连接数据库，查询 `dbe_perf.session_memory` 和 `pg_stat_activity`，发现大量活跃会话处于 `active` 状态，且 `wait_event` 为 `DataFileRead` 或为空（正在CPU运算），查询已运行数分钟未返回。

**观察到的现象**: OB-005, OB-004, OB-026

**执行的命令**:

```sql
df -h /data
```

```sql
du -sh /data/gaussdb/*
```

```sql
gsql -d postgres -c "SELECT pid, query_start, state, wait_event, query FROM pg_stat_activity WHERE state='active' AND backend_type='client backend' ORDER BY query_start LIMIT 10;"
```

**关键发现**: 1. `/data/gaussdb/pgsql_tmp` 目录异常巨大。2. 大量活跃查询长时间运行。3. 初步排除B1-RC-01（缺少索引）的假设。

**考虑的假设**: B1-RC-01, B1-RC-09, C4-RC-01
**排除的假设**: B1-RC-01 (通过分析执行计划，确认查询使用了索引过滤，并非全表扫描)

### 根因确认 [T+45m]

深入分析慢查询的执行计划。选取一个典型慢查询，使用 `EXPLAIN (ANALYZE, VERBOSE, BUFFERS)` 查看其详细计划。发现计划中包含了 `Gather` 节点，且其 `Workers Planned` 数量高达32。计划显示在 `Sort` 和 `Hash Join` 节点处有大量的 `Temp` 块写入（`Temp Written: xxx kB`）。同时，检查 `pg_stat_statements` 视图，发现这些慢查询的 `temp_blks_written` 值异常高。最后，查询数据库关键参数：`show max_parallel_workers_per_gather;` 显示为32，而 `show work_mem;` 显示为64MB。结合服务器总内存和并发连接数，计算得出在高峰并发下，每个并行工作进程能实际使用的内存远低于 `work_mem` 设置，导致必然的磁盘溢出。

**执行的命令**:

```sql
gsql -d postgres -c "EXPLAIN (ANALYZE, VERBOSE, BUFFERS) <慢查询SQL>;"
```

```sql
gsql -d postgres -c "SELECT queryid, calls, total_time, rows, temp_blks_written FROM dbe_perf.statement ORDER BY temp_blks_written DESC LIMIT 5;"
```

```sql
gsql -d postgres -c "SHOW max_parallel_workers_per_gather; SHOW work_mem;"
```

**确认根因**: B1-RC-09
**证据**: 1. 执行计划显示高并行度（32 workers）。2. 计划中 `Sort`/`Hash` 节点产生大量临时文件写入。3. `pg_stat_statements` 中对应查询的 `temp_blks_written` 指标爆炸性增长。4. 参数 `max_parallel_workers_per_gather=32` 在当前的业务并发和内存配置下过于激进，导致每个并行工作进程内存不足，引发连锁的磁盘排序和临时文件生成。

### 修复措施

采取紧急措施和长期优化。

**修复操作**:

- 1. 紧急干预：在业务低峰期，通过 `gsql` 执行 `ALTER SYSTEM SET max_parallel_workers_per_gather TO 4;` 并 `SELECT pg_reload_conf();` 立即降低并行度。
- 2. 清理空间：重启数据库实例（在维护窗口），以安全清理 `pgsql_tmp` 目录下的残留临时文件。
- 3. 容量评估：根据服务器CPU核数、内存大小和典型业务负载，重新评估并设置合理的 `max_parallel_workers_per_gather` (如设置为CPU核数的一半或更少) 和 `work_mem` 参数。
- 4. 监控加强：将 `pg_stat_statements.temp_blks_written` 和临时文件目录大小纳入日常监控。
