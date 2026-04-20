# 因autoanalyze配置不当导致统计信息滞后，引发全表扫描风暴及磁盘空间告警

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `B1-RC-02_EP-DSK_L3` |
| 生成模式 | direct |
| 根因 | B1-RC-02 — autoanalyze被禁用或阈值过高致analyze长期未执行 |
| 表象入口 | OB-024 — 磁盘使用率超过阈值 |
| 入口组 | EP-DSK |
| 复杂度等级 | L2 (score=7) |
| 链路深度 | 4 |
| 涉及 OB 数 | 5 |
| 误导假设数 | 1 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 主备
- 节点数: 2
- 数据库版本: openGauss 5.0.0
- 关键配置:
  - `autovacuum` = `on`
  - `autovacuum_max_workers` = `3`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| B1-RC-02 | RC | autoanalyze被禁用或阈值过高致analyze长期未执行 | root_cause |
| OB-006 | OB | 统计信息严重滞后 | intermediate |
| OB-003 | OB | 执行计划发生突变 | intermediate |
| OB-001 | OB | 全表扫描（Seq Scan） | intermediate |
| OB-027 | OB | pg_database_size突增 | intermediate |
| OB-024 | OB | 磁盘使用率超过阈值 | surface |

### 因果边

- **B1-RC-02** → **OB-006**: autoanalyze被禁用或触发阈值过高，导致表的统计信息（如行数、数据分布）长期未更新，无法反映真实数据状态。
- **OB-006** → **OB-003**: 优化器基于过时、不准确的统计信息进行成本估算，导致其选择了错误的执行计划，例如本该走索引的查询选择了全表扫描。
- **OB-003** → **OB-001**: 错误的执行计划导致大量本该使用索引的查询转为低效的全表扫描操作，大幅增加了对数据页的读取量。
- **OB-001** → **OB-027**: 大量全表扫描操作需要读取并加载大量数据页到共享缓冲区，导致数据库进程的内存使用量（特别是进程私有内存）激增，进而使得数据库文件（数据文件、WAL日志等）的总体大小（pg_database_size）因活跃数据被频繁访问和WAL生成而异常增长。
- **OB-027** → **OB-024**: 数据库文件（数据文件、WAL日志）的持续异常增长，最终占满了数据目录所在磁盘分区的可用空间，触发磁盘使用率告警。

## 误导假设

### 假设 1: B1-RC-01 — 缺少必要索引

- 支持该假设的 OB: OB-001, OB-003
- 排除证据: DBA通过 `gsql -d postgres -c "\di+ public.orders;"` 检查了频繁出现全表扫描的表（orders），发现其主键和业务查询字段上均存在索引。进一步使用 `gsql -d postgres -c "EXPLAIN (ANALYZE, BUFFERS) SELECT * FROM orders WHERE order_date > '2024-01-01';"` 发现，即使强制使用索引（如 `SET enable_seqscan=off;`），优化器估算的索引扫描成本仍然高于全表扫描，这表明问题根源在于成本估算错误，而非索引缺失。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发告警，显示数据库主节点（Primary）数据目录所在磁盘使用率超过95%阈值。

**观察到的现象**: OB-024

### 排查过程 [T+15m]

DBA登录主节点，首先检查磁盘空间占用详情，发现数据目录（`/gaussdb/data/dn1`）下数据文件（`base/`）和WAL日志（`pg_xlog/`）目录占用巨大。同时，业务方反馈核心订单查询接口响应时间从毫秒级骤升至数十秒。

**观察到的现象**: OB-027, OB-006, OB-004

**执行的命令**:

```sql
df -h /gaussdb/data
```

```sql
du -sh /gaussdb/data/dn1/* | sort -rh
```

```sql
gsql -d postgres -c "SELECT pg_database_size('postgres');"
```

```sql
gsql -d postgres -c "SELECT schemaname, relname, n_live_tup, n_dead_tup, last_autovacuum, last_autoanalyze FROM pg_stat_all_tables WHERE schemaname NOT LIKE 'pg_%' ORDER BY n_dead_tup DESC LIMIT 10;"
```

**关键发现**: 1. 数据库总大小（pg_database_size）相比一周前增长超过200GB，远超业务数据增量预期。2. `pg_stat_all_tables` 显示核心业务表 `orders` 的 `last_autoanalyze` 时间戳是两周前，而该表每日有数十万次DML操作。3. 同时观察到大量活跃会话在执行 `SELECT` 查询。

**考虑的假设**: B1-RC-01, B1-RC-02
**排除的假设**: B1-RC-01 (排除原因见 red_herrings)

### 根因确认 [T+45m]

聚焦于统计信息滞后问题，深入检查autoanalyze相关配置。

**确认根因**: B1-RC-02
**证据**: 执行 `gsql -d postgres -c "SHOW autovacuum; SHOW autovacuum_analyze_threshold; SHOW autovacuum_analyze_scale_factor;"` 发现 `autovacuum=on`，但 `autovacuum_analyze_threshold` 被设置为 `10000`，`autovacuum_analyze_scale_factor` 为 `0.5`。对于 `orders` 表（当前约5000万行），触发analyze需要变更的行数达到 `10000 + 0.5 * 50000000 = 2500万行`，这是一个极高的、不合理的阈值，导致该表自达到当前数据量后，analyze从未被自动触发。进一步检查 `pg_stat_all_tables` 确认，该表自上次analyze后，`n_mod_since_analyze`（GaussDB/openGauss中可通过计算获得）已远超阈值但未触发analyze。

### 修复措施

调整autoanalyze配置，手动更新统计信息，并清理临时空间。

**修复操作**:

- 1. 紧急调整表级analyze阈值：`gsql -d postgres -c "ALTER TABLE orders SET (autovacuum_analyze_threshold=50000, autovacuum_analyze_scale_factor=0.01);"`
- 2. 立即对关键表手动执行analyze以快速纠正统计信息：`gsql -d postgres -c "ANALYZE VERBOSE orders;"`
- 3. 观察执行计划，确认核心查询恢复索引扫描。
- 4. 制定计划，在业务低峰期全局调整 `autovacuum_analyze_scale_factor` 至合理值（如0.05）。
- 5. 清理因异常查询产生的临时文件（如有）并扩容磁盘。
