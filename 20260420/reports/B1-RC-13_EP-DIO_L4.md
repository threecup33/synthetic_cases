# 绑定变量偏斜与Checkpoint叠加导致磁盘I/O饱和

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `B1-RC-13_EP-DIO_L4` |
| 生成模式 | direct |
| 根因 | B1-RC-13 — 绑定变量偏斜（bind peeking） |
| 表象入口 | OB-028 — 磁盘I/O等待率高（await持续高） |
| 入口组 | EP-DIO |
| 复杂度等级 | L3 (score=11) |
| 链路深度 | 5 |
| 涉及 OB 数 | 7 |
| 误导假设数 | 2 |
| 根因汇聚数 | 2 |

## 环境信息

- 集群类型: 主备
- 节点数: 3
- 数据库版本: openGauss 5.0.0
- 关键配置:
  - `work_mem` = `64MB`
  - `shared_buffers` = `32GB`
  - `checkpoint_timeout` = `5min`
  - `max_connections` = `1000`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| B1-RC-13 | RC | 绑定变量偏斜（bind peeking） | root_cause |
| C4-RC-02 | RC | checkpoint期间full_page_writes致I/O突发 | root_cause |
| OB-003 | OB | 执行计划发生突变 | intermediate |
| OB-001 | OB | 全表扫描（Seq Scan） | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | intermediate |
| OB-018 | OB | pg_stat_activity显示大量active查询 | intermediate |
| OB-021 | OB | checkpoint频率异常高 | intermediate |
| OB-002 | OB | 磁盘排序/Hash溢出（temp files生成） | intermediate |
| OB-028 | OB | 磁盘I/O等待率高（await持续高） | surface |

### 因果边

- **B1-RC-13** → **OB-003**: 应用使用绑定变量查询，首次执行时优化器根据传入的特定参数值（如高选择性条件）生成了索引扫描计划并缓存。后续传入低选择性参数时，由于绑定变量窥探，优化器仍使用缓存的计划，导致执行计划不适合当前参数。
- **OB-003** → **OB-001**: 对于低选择性的查询参数，错误的索引扫描计划效率极低，优化器在子计划执行时可能退化为全表扫描，或计划本身错误地选择了全表扫描路径。
- **OB-001** → **OB-004**: 全表扫描需要读取大量数据页，导致单个查询的响应时间显著增加。
- **OB-004** → **OB-018**: 大量慢查询（全表扫描）长时间运行，占用了数据库连接和线程，导致pg_stat_activity中显示大量active状态的会话。
- **OB-018** → **OB-028**: 大量并发的全表扫描操作产生密集的随机磁盘I/O读请求，导致磁盘队列堆积，I/O等待时间（await）持续升高。
- **C4-RC-02** → **OB-021**: 由于业务写入量增加，WAL日志生成速度加快，触发了更频繁的checkpoint以推进WAL回收点。
- **OB-021** → **OB-002**: 频繁的checkpoint期间，后台写进程（bgwriter, checkpointer）需要将大量脏页刷盘，挤占了本已紧张的I/O带宽，导致用户查询产生的临时文件（如排序溢出文件）写入延迟激增，表现为temp files生成和清理变慢。
- **OB-002** → **OB-028**: checkpoint的集中刷盘I/O与大量全表扫描的读I/O、以及临时文件的写I/O叠加，使得存储设备的I/O队列饱和，await指标持续处于高位。

## 误导假设

### 假设 1: B1-RC-01 — 缺少必要索引

- 支持该假设的 OB: OB-001, OB-004
- 排除证据: 使用gsql连接数据库，对问题表执行 `\d+ schema.table_name` 和 `SELECT indexname, indexdef FROM pg_indexes WHERE tablename = 'table_name';` 确认相关查询字段上已存在索引。通过 `EXPLAIN (ANALYZE, BUFFERS) SELECT ...` 对慢查询进行分析，发现执行计划中确实显示了索引扫描，但预估行数与实际行数偏差巨大，说明不是缺少索引，而是计划选择错误。

### 假设 2: B1-RC-02 — autoanalyze被禁用或阈值过高致analyze长期未执行

- 支持该假设的 OB: OB-003, OB-001
- 排除证据: 查询 `SELECT name, setting FROM pg_settings WHERE name LIKE '%autovacuum%' OR name LIKE '%analyze%';` 确认 `autovacuum` 和 `autovacuum_analyze_threshold` 等参数已启用且配置合理。检查系统表 `pg_stat_all_tables`：`SELECT schemaname, relname, last_autoanalyze, last_analyze FROM pg_stat_all_tables WHERE relname = 'table_name';`，发现该表在近期有自动分析记录。进一步查询 `pg_stats` 视图确认统计信息是最新的，排除了统计信息滞后的可能。

## 诊断过程

### 告警触发 [T+0m]

监控平台触发磁盘I/O等待时间（await）持续超过100ms的告警，主要影响数据库主节点数据盘。同时，业务侧反馈多个核心查询响应变慢，部分前端请求超时。

**观察到的现象**: OB-028

### 排查过程 [T+10m]

登录主节点，使用iostat确认磁盘await持续高位，%util接近100%。使用gsql连接数据库，首先检查当前活动会话。

**观察到的现象**: OB-028, OB-018, OB-001

**执行的命令**:

```sql
iostat -x 1 5
```

```sql
gsql -d postgres -c "SELECT datname, usename, state, query, query_start FROM pg_stat_activity WHERE state = 'active' ORDER BY query_start;"
```

```sql
gsql -d postgres -c "SELECT schemaname, relname, seq_scan, seq_tup_read, idx_scan FROM pg_stat_user_tables WHERE seq_tup_read > 1000000 ORDER BY seq_tup_read DESC LIMIT 5;"
```

**关键发现**: iostat显示磁盘await在150ms左右波动。pg_stat_activity显示大量active状态的查询，查询语句模式相似（使用WHERE col = $1）。pg_stat_user_tables发现某张业务表seq_tup_read值异常高，但idx_scan计数也很高，矛盾。

**考虑的假设**: B1-RC-01, B1-RC-02
**排除的假设**: B1-RC-01 (通过检查索引定义和EXPLAIN计划排除), B1-RC-02 (通过检查autovacuum配置和统计信息时间排除)

### 排查过程 [T+30m]

深入分析慢查询。抓取一个具体的慢查询SQL，获取其执行计划。同时检查数据库内部状态，了解是否有其他因素加剧I/O压力。

**观察到的现象**: OB-003, OB-004, OB-021

**执行的命令**:

```sql
gsql -d postgres -c "SELECT pg_stat_get_backend_idset() AS backend_id, pg_stat_get_backend_activity(backend_id) AS query FROM (SELECT unnest(pg_stat_get_backend_idset()) AS backend_id) s WHERE pg_stat_get_backend_activity(backend_id) LIKE '%key_table_name%' LIMIT 1;"
```

```sql
gsql -d postgres -c "EXPLAIN (ANALYZE, BUFFERS, VERBOSE) /* 粘贴抓取到的具体查询SQL */"
```

```sql
gsql -d postgres -c "SELECT checkpoints_timed, checkpoints_req, buffers_checkpoint, buffers_clean FROM pg_stat_bgwriter;"
```

**关键发现**: 执行计划显示，该查询使用了索引扫描，但优化器预估返回1行，实际返回了50万行（全表的大部分）。计划缓存显示为‘Generic Plan’。pg_stat_bgwriter显示近期checkpoints_req（请求的检查点）数量显著上升，buffers_checkpoint值很大。

**考虑的假设**: B1-RC-13, C4-RC-02

### 根因确认 [T+50m]

确认绑定变量偏斜是主要慢查询根因，同时频繁的checkpoint加剧了I/O竞争。

**确认根因**: B1-RC-13, C4-RC-02
**证据**: 1. 绑定变量偏斜：查询 `pg_prepared_statements` 或通过应用日志确认，该查询模板首次执行时传入的参数值具有高选择性（返回少量行），导致生成的通用计划偏好索引扫描。当传入低选择性参数时，计划不变，引发低效扫描。通过对比不同参数值下的 `EXPLAIN` 输出，确认了计划选择错误。2. Checkpoint频繁：对比历史 `pg_stat_bgwriter` 数据，确认因业务高峰写入量增加，`checkpoint_timeout` 内生成的WAL量常触发提前检查点（checkpoints_req激增），full_page_writes机制导致刷盘数据量倍增。两者叠加导致磁盘I/O子系统完全饱和。

### 修复措施

采取短期缓解和长期优化措施。

**修复操作**:

- 短期：在业务低峰期，对问题查询语句执行 `DEALLOCATE ALL;` 或重启应用连接池，清空有问题的缓存计划。对于该特定查询，在应用层根据参数选择性使用不同的SQL模板（如添加hint）。
- 调整检查点相关参数：`gs_guc reload -Z datanode -N all -I all -c "checkpoint_completion_target=0.9"` 以平滑I/O。评估并可能增加 `checkpoint_timeout`。
- 长期：考虑使用 `plan_cache_mode` 参数进行调优（如设置为 ‘force_custom_plan’ 避免此类通用计划），或对表进行更细粒度的统计信息收集（如扩展统计信息）。优化应用逻辑，避免将差异巨大的查询参数使用同一个绑定变量模板。
