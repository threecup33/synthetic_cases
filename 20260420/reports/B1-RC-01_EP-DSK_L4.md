# 核心交易表索引缺失与表膨胀共同导致磁盘空间告警

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `B1-RC-01_EP-DSK_L4` |
| 生成模式 | direct |
| 根因 | B1-RC-01 — 缺少必要索引 |
| 表象入口 | OB-024 — 磁盘使用率超过阈值 |
| 入口组 | EP-DSK |
| 复杂度等级 | L3 (score=11) |
| 链路深度 | 5 |
| 涉及 OB 数 | 7 |
| 误导假设数 | 2 |
| 根因汇聚数 | 2 |

## 环境信息

- 集群类型: 主备
- 节点数: 2
- 数据库版本: openGauss 5.0.0
- 关键配置:
  - `shared_buffers` = `32GB`
  - `work_mem` = `64MB`
  - `autovacuum` = `on`
  - `autovacuum_max_workers` = `3`
  - `maintenance_work_mem` = `2GB`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| B1-RC-01 | RC | 缺少必要索引 | root_cause |
| C3-RC-03 | RC | 表/索引膨胀致空间持续增长 | root_cause |
| OB-001 | OB | 全表扫描（Seq Scan） | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | intermediate |
| OB-016 | OB | CPU使用率持续超过90% | intermediate |
| OB-028 | OB | 磁盘I/O等待率高（await持续高） | intermediate |
| OB-007 | OB | 死元组比例超过阈值 | intermediate |
| OB-027 | OB | pg_database_size突增 | intermediate |
| OB-024 | OB | 磁盘使用率超过阈值 | surface |

### 因果边

- **B1-RC-01** → **OB-001**: 由于核心业务表缺少WHERE条件字段的索引，优化器无法选择索引扫描，只能选择全表扫描来执行查询。
- **OB-001** → **OB-004**: 全表扫描需要读取大量数据页，导致单个查询的物理I/O和CPU处理时间显著增加，从而拉长了查询响应时间。
- **OB-004** → **OB-016**: 大量并发查询因响应时间变慢而长时间占用CPU进行计算，导致CPU使用率持续处于高位。
- **OB-016** → **OB-028**: 高CPU使用率导致系统处理I/O中断和调度I/O请求的能力下降，I/O请求在队列中等待时间变长，表现为磁盘await指标升高。
- **OB-028** → **OB-024**: 磁盘I/O等待率高，意味着大量I/O操作在排队，系统整体吞吐量下降，但数据写入和WAL写入仍在持续，导致磁盘空间消耗速度超过预期，最终触发使用率阈值告警。
- **C3-RC-03** → **OB-007**: 业务表存在大量UPDATE/DELETE操作，产生了大量死元组，但表空间并未及时回收。
- **OB-007** → **OB-027**: 死元组占据的物理空间未被释放，导致表的物理文件大小持续增长，进而使得整个数据库的占用空间（pg_database_size）突增。
- **OB-027** → **OB-024**: 数据库数据文件本身的物理大小持续快速增长，直接占用了大量磁盘空间，是导致磁盘使用率超过阈值的主要原因之一。

## 误导假设

### 假设 1: B1-RC-02 — autoanalyze被禁用或阈值过高致analyze长期未执行

- 支持该假设的 OB: OB-001, OB-004
- 排除证据: 通过 gsql 连接数据库，查询 `pg_catalog.pg_stat_all_tables`，发现核心业务表的 `last_analyze` 和 `last_autoanalyze` 时间均为最近几小时，且 `n_mod_since_analyze` 值不高。同时检查 `postgresql.conf`，确认 `autovacuum_analyze_threshold` 和 `autovacuum_analyze_scale_factor` 为默认值，`autovacuum` 功能开启。统计信息是新鲜的，因此排除此假设。

### 假设 2: B1-RC-03 — autovacuum被禁用或配置不当

- 支持该假设的 OB: OB-007
- 排除证据: 检查 `postgresql.conf`，确认 `autovacuum = on`。查询 `dbe_perf.stat_all_tables`，看到 `last_autovacuum` 时间正常，且存在活跃的 `autovacuum worker` 进程（`pg_stat_activity` 中可见）。进一步检查 `autovacuum_vacuum_cost_limit` 和 `autovacuum_vacuum_cost_delay` 配置合理。问题不在于 autovacuum 未工作，而在于其清理速度（即使在工作）赶不上业务产生死元组的速度，且表膨胀严重。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发磁盘使用率告警，显示数据库主节点 `/data` 分区使用率超过 90% 阈值。告警信息显示过去24小时内空间消耗速度异常加快。

**观察到的现象**: OB-024

### 排查过程 [T+15m]

DBA 首先登录服务器，使用 `df -h` 和 `du -sh /data/gaussdb/data/pg_log /data/gaussdb/data/pg_xlog /data/gaussdb/data/base/*` 等命令初步定位空间占用大户。发现 `base` 目录下的数据库数据文件增长最快。随后连接数据库，使用 gsql 检查数据库总体大小和表级空间使用情况。

**观察到的现象**: OB-027, OB-016, OB-028, OB-004, OB-018

**执行的命令**:

```sql
df -h /data
```

```sql
du -sh /data/gaussdb/data/base/* | sort -rh | head -10
```

```sql
gsql -d postgres -c "SELECT datname, pg_database_size(datname) FROM pg_catalog.pg_database ORDER BY 2 DESC;"
```

```sql
gsql -d mydb -c "SELECT schemaname, tablename, pg_relation_size('"' || schemaname || '"."' || tablename || '"') as size, pg_total_relation_size('"' || schemaname || '"."' || tablename || '"') as total_size FROM pg_catalog.pg_tables WHERE schemaname NOT IN ('pg_catalog', 'information_schema') ORDER BY total_size DESC LIMIT 5;"
```

**关键发现**: 数据库 `mydb` 总体大小在过去一周增长了约 300GB。其中，业务核心表 `t_order` 和 `t_transaction` 的物理文件 (`pg_total_relation_size`) 异常巨大，远超其逻辑数据量估算。同时，`pg_stat_activity` 显示大量活跃查询，且 `vmstat` 和 `iostat` 显示系统 CPU 使用率和磁盘 await 很高。

**考虑的假设**: B1-RC-02, B1-RC-03, B1-RC-01, C3-RC-03
**排除的假设**: B1-RC-02, B1-RC-03

### 根因确认 [T+60m]

在排除统计信息和 autovacuum 配置问题后，DBA 深入分析大表的访问模式。首先检查 `t_order` 表的索引情况，并分析慢查询日志中捕获的典型查询语句的执行计划。同时，检查表的膨胀情况。

**确认根因**: B1-RC-01, C3-RC-03
**证据**: 1. 执行 `\d+ t_order` 发现该表在 `user_id` 和 `create_time` 字段上缺少复合索引，而业务高频查询条件为 `WHERE user_id=? AND create_time>?`。通过 `gsql -d mydb -c "EXPLAIN (ANALYZE, BUFFERS) SELECT * FROM t_order WHERE user_id=12345 AND create_time > '2024-01-01';"` 确认执行计划为 Seq Scan，扫描行数巨大。
2. 执行 `gsql -d mydb -c "SELECT schemaname, relname, n_live_tup, n_dead_tup, (n_dead_tup::float/(n_live_tup+n_dead_tup)) as dead_ratio FROM pg_stat_all_tables WHERE relname IN ('t_order', 't_transaction');"` 发现 `t_order` 表的死元组比例 (`dead_ratio`) 高达 40%。
3. 执行 `gsql -d mydb -c "SELECT pg_size_pretty(pg_relation_size('t_order')), pg_size_pretty(pg_total_relation_size('t_order') - pg_relation_size('t_order') - pg_relation_size('t_order'::regclass, 'vm') - pg_relation_size('t_order'::regclass, 'fsm'));"` 估算出表膨胀空间超过 150GB。两个根因共同作用：缺少索引导致全表扫描加剧CPU和I/O负载，表膨胀直接占用大量磁盘空间。

### 修复措施

采取短期和长期措施解决空间问题和性能问题。

**修复操作**:

- 短期（业务低峰期）：在 `t_order(user_id, create_time)` 和 `t_transaction` 相关查询字段上创建必要索引。
- 中期：对 `t_order` 和 `t_transaction` 表执行 `VACUUM FULL`（需安排停机窗口）以回收空间，或使用 `CREATE TABLE ... AS SELECT * FROM ...` 重建表。
- 长期：调整 `autovacuum_vacuum_scale_factor` 为更小的值（如 0.05）并适当增加 `autovacuum_max_workers`，使 autovacuum 对频繁更新的表更积极。建立定期监控表膨胀和索引使用率的机制。
