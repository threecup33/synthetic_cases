# 业务表膨胀导致磁盘空间告警及查询性能劣化

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `C3-RC-03_EP-DSK_L2` |
| 生成模式 | direct |
| 根因 | C3-RC-03 — 表/索引膨胀致空间持续增长 |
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
  - `autovacuum` = `on`
  - `autovacuum_vacuum_scale_factor` = `0.2`
  - `autovacuum_analyze_scale_factor` = `0.1`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| C3-RC-03 | RC | 表/索引膨胀致空间持续增长 | root_cause |
| OB-027 | OB | pg_database_size突增 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | intermediate |
| OB-024 | OB | 磁盘使用率超过阈值 | surface |

### 因果边

- **C3-RC-03** → **OB-027**: 由于业务存在大量UPDATE/DELETE操作，且autovacuum配置不当，导致表和索引中积累了大量的死元组和无效索引条目，物理文件持续膨胀，使得数据库整体大小（pg_database_size）快速增长。
- **OB-027** → **OB-004**: 表和索引的物理膨胀导致查询时需要扫描更多的数据页（包括死元组），增加了I/O开销和CPU处理时间，同时膨胀的索引也降低了索引扫描的效率，最终表现为查询响应时间显著升高。
- **OB-004** → **OB-024**: 查询响应时间升高，导致业务端重试或积压更多并发请求，数据库负载增加，持续产生新的数据变更和WAL日志，进一步消耗磁盘空间，最终触发磁盘使用率告警。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发告警，显示数据库主节点数据盘使用率超过90%阈值。

**观察到的现象**: OB-024

### 排查过程 [T+10m]

登录主节点，首先检查数据库整体大小和表空间使用情况，排除WAL日志、临时文件等其他因素。

**观察到的现象**: OB-027

**执行的命令**:

```sql
df -h /gaussdb/data
```

```sql
gsql -d postgres -c "SELECT datname, pg_database_size(datname)/1024/1024/1024 AS size_gb FROM pg_database ORDER BY size_gb DESC;"
```

```sql
gsql -d postgres -c "SELECT spcname, pg_tablespace_size(spcname)/1024/1024/1024 AS size_gb FROM pg_tablespace;"
```

```sql
du -sh /gaussdb/data/pg_xlog
```

**关键发现**: 数据目录占用最大，其中pg_xlog目录大小正常。数据库`postgres`库大小在过去一周内增长了约200GB，远超业务数据增量预期。

**考虑的假设**: C3-RC-01, C3-RC-02, C3-RC-03
**排除的假设**: C3-RC-01: 检查归档日志和WAL发送状态，`gs_ctl query`显示WAL发送正常，归档目录无积压。, C3-RC-02: 检查`pg_stat_activity`和临时文件目录，未发现大量运行中的排序/哈希操作，`temp_files`目录占用很小。

### 排查过程 [T+30m]

进一步分析具体是哪些表或索引占用了异常空间。同时，业务方反馈核心交易查询响应时间从平均50ms上升至500ms。

**观察到的现象**: OB-004, OB-007

**执行的命令**:

```sql
gsql -d postgres -c "SELECT schemaname, tablename, pg_relation_size(schemaname||'.'||tablename)/1024/1024/1024 AS table_size_gb, pg_total_relation_size(schemaname||'.'||tablename)/1024/1024/1024 AS total_size_gb FROM pg_tables WHERE schemaname NOT IN ('pg_catalog', 'information_schema') ORDER BY total_size_gb DESC LIMIT 10;"
```

```sql
gsql -d postgres -c "SELECT schemaname, relname, n_live_tup, n_dead_tup, round(n_dead_tup::float/(n_live_tup+n_dead_tup), 4) AS dead_ratio FROM pg_stat_user_tables WHERE n_live_tup > 0 ORDER BY dead_ratio DESC LIMIT 5;"
```

```sql
gsql -d postgres -c "SELECT schemaname, tablename, indexname, pg_relation_size(schemaname||'.'||indexname)/1024/1024/1024 AS index_size_gb FROM pg_indexes WHERE schemaname NOT IN ('pg_catalog', 'information_schema') ORDER BY index_size_gb DESC LIMIT 5;"
```

**关键发现**: 发现业务核心表`t_order`及其主键索引`t_order_pkey`的`total_size_gb`异常巨大，达到150GB。同时，`pg_stat_user_tables`显示该表的`dead_ratio`（死元组比例）高达0.65，远超autovacuum触发阈值（0.2）。其索引大小也异常膨胀。业务慢查询日志确认大量全表扫描和索引扫描该表的语句变慢。

**考虑的假设**: C3-RC-03, B1-RC-03

### 根因确认 [T+60m]

综合空间分析和性能数据，确认根因。

**确认根因**: C3-RC-03
**证据**: 1. `t_order`表死元组比例(0.65)远超autovacuum触发阈值(0.2)，说明autovacuum未能及时清理。2. 该表及其索引的物理大小（150GB）远超其逻辑数据量（估算约50GB），存在严重膨胀。3. 空间增长趋势与业务UPDATE/DELETE频率吻合。根本原因是高并发UPDATE/DELETE业务下，autovacuum清理速度跟不上死元组产生速度，导致表和索引物理文件持续膨胀，不仅占用大量磁盘空间，也严重劣化了查询性能。

### 修复措施

实施紧急空间回收和优化autovacuum配置。

**修复操作**:

- 业务低峰期，对`t_order`表执行手动VACUUM FULL并REINDEX其主键索引，以立即回收空间。命令：`gsql -d postgres -c "VACUUM FULL VERBOSE ANALYZE schema1.t_order;"` 和 `gsql -d postgres -c "REINDEX TABLE schema1.t_order;"`
- 调整该表的autovacuum参数，降低触发阈值，提高清理效率：`gsql -d postgres -c "ALTER TABLE schema1.t_order SET (autovacuum_vacuum_scale_factor = 0.05, autovacuum_vacuum_cost_limit = 2000);"`
- 清理后监控磁盘使用率下降至70%，核心查询响应时间恢复至正常水平。
