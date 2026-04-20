# 核心业务表膨胀导致磁盘空间告警及查询性能劣化

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `C3-RC-03_EP-QRY_L2` |
| 生成模式 | direct |
| 根因 | C3-RC-03 — 表/索引膨胀致空间持续增长 |
| 表象入口 | OB-004 — 查询响应时间异常升高 |
| 入口组 | EP-QRY |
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
  - `autovacuum` = `on`
  - `autovacuum_vacuum_scale_factor` = `0.2`
  - `maintenance_work_mem` = `1GB`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| C3-RC-03 | RC | 表/索引膨胀致空间持续增长 | root_cause |
| OB-027 | OB | pg_database_size突增 | intermediate |
| OB-024 | OB | 磁盘使用率超过阈值 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | surface |

### 因果边

- **C3-RC-03** → **OB-027**: 由于表上存在大量UPDATE/DELETE操作，且autovacuum清理不及时，导致死元组堆积，表和索引物理文件持续膨胀，使得数据库整体占用空间（pg_database_size）快速增长。
- **OB-027** → **OB-024**: 数据库文件（包括膨胀的表和索引）的持续增长，直接占用了数据盘的大量空间，导致磁盘使用率不断攀升并最终超过预设的告警阈值（如85%）。
- **OB-024** → **OB-004**: 磁盘空间接近耗尽时，文件系统可能进入只读模式或I/O性能急剧下降。同时，数据库在进行数据写入、扩展文件或执行需要临时空间的查询时，会因磁盘空间不足而遭遇I/O错误或严重延迟，导致查询响应时间异常升高甚至超时。

## 诊断过程

### 告警触发 [T+0m]

DBA收到应用团队反馈，核心交易系统的多个查询接口响应时间从平时的毫秒级飙升至数秒甚至数十秒，部分请求超时。同时，监控系统发出磁盘使用率超过85%的告警。

**观察到的现象**: OB-004, OB-024

### 排查过程 [T+10m]

DBA首先登录主库，检查数据库整体状态和空间使用情况，排除因锁等待、CPU/内存瓶颈导致的性能问题。

**观察到的现象**: OB-027, OB-024

**执行的命令**:

```sql
gsql -d postgres -c "SELECT datname, pg_size_pretty(pg_database_size(datname)) FROM pg_database ORDER BY pg_database_size(datname) DESC LIMIT 5;"
```

```sql
gsql -d postgres -c "SELECT schemaname, tablename, pg_size_pretty(pg_total_relation_size(schemaname||'.'||tablename)) as total_size, n_live_tup, n_dead_tup FROM pg_stat_user_tables WHERE n_dead_tup > 0 ORDER BY n_dead_tup DESC LIMIT 10;"
```

```sql
df -h /gaussdb/data
```

**关键发现**: 1. 业务数据库大小在过去一周内增长了约200GB，远超日常增量。2. 发现核心交易表 `t_order` 的死元组数量（n_dead_tup）高达数千万，其物理大小（total_size）异常巨大。3. 数据目录所在磁盘使用率已达92%。

**考虑的假设**: C3-RC-02, C3-RC-05, C3-RC-03
**排除的假设**: C3-RC-02：检查 `pg_stat_activity` 和 `pg_stat_statements`，未发现大量生成临时文件的查询。`temp_files` 目录大小正常。, C3-RC-05：检查 `pg_log` 和 `gs_profile` 目录，日志轮转策略正常，日志文件总大小可控，非主要空间占用源。

### 根因确认 [T+30m]

DBA深入分析问题表，确认空间膨胀是根本原因。

**确认根因**: C3-RC-03
**证据**: 对表 `t_order` 执行详细的空间分析：`gsql -d mydb -c "SELECT schemaname, tablename, pg_size_pretty(pg_relation_size(schemaname||'.'||tablename)) as table_size, pg_size_pretty(pg_indexes_size(schemaname||'.'||tablename)) as index_size, pg_size_pretty(pg_total_relation_size(schemaname||'.'||tablename)) as total_size, n_live_tup, n_dead_tup, (n_dead_tup::float/(n_live_tup+n_dead_tup)) as dead_ratio FROM pg_stat_user_tables WHERE tablename = 't_order';"`。结果显示，该表死元组比例（dead_ratio）超过40%，索引大小与表数据大小比例失调，表明表和索引均存在严重膨胀。结合业务确认，该表近期有高频的UPDATE状态操作，但 `autovacuum_vacuum_scale_factor` 设置为0.2，触发阈值过高，导致清理不及时。

### 修复措施

紧急清理膨胀空间并优化维护策略。

**修复操作**:

- 1. 在业务低峰期，对表 `t_order` 执行 `VACUUM FULL` 以回收空间（`gsql -d mydb -c "VACUUM FULL VERBOSE ANALYZE t_order;"`）。操作后，该表物理空间释放超过150GB。
- 2. 调整该表的自动清理参数，降低触发阈值：`gsql -d mydb -c "ALTER TABLE t_order SET (autovacuum_vacuum_scale_factor = 0.05);"`。
- 3. 监控磁盘使用率回落至正常水平，应用查询响应时间恢复。
- 4. 制定计划，对类似模式的其他大表进行空间健康度巡检和参数优化。
