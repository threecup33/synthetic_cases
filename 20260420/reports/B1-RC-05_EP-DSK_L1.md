# 核心交易表索引膨胀导致磁盘空间告警

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `B1-RC-05_EP-DSK_L1` |
| 生成模式 | direct |
| 根因 | B1-RC-05 — 索引长期未REINDEX维护 |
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
  - `autovacuum` = `on`
  - `maintenance_work_mem` = `1GB`
  - `data_directory` = `/gaussdb/data/dn1`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| B1-RC-05 | RC | 索引长期未REINDEX维护 | root_cause |
| OB-027 | OB | pg_database_size突增 | intermediate |
| OB-024 | OB | 磁盘使用率超过阈值 | surface |

### 因果边

- **B1-RC-05** → **OB-027**: 核心业务表上的B树索引因长期未REINDEX维护，内部产生大量死元组和页面碎片（索引膨胀），导致索引物理文件大小（pg_relation_size）远超其逻辑数据量，使得数据库整体占用空间（pg_database_size）异常增长。
- **OB-027** → **OB-024**: 数据库文件（特别是膨胀的索引文件）的持续异常增长，最终耗尽了数据目录所在分区的磁盘空间，触发磁盘使用率告警。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发告警，显示数据库主节点（Primary）数据目录所在磁盘分区使用率超过95%阈值。告警信息显示分区剩余空间不足5GB。

**观察到的现象**: OB-024

### 排查过程 [T+10m]

DBA登录主节点，首先检查数据库总体大小和表空间使用情况，以确定空间增长的主要来源。

**观察到的现象**: OB-027

**执行的命令**:

```sql
df -h /gaussdb/data
```

```sql
gsql -d postgres -c "SELECT pg_database.datname, pg_size_pretty(pg_database_size(pg_database.datname)) AS size FROM pg_database WHERE datname NOT LIKE 'template%';"
```

```sql
gsql -d mydb -c "SELECT schemaname, tablename, pg_size_pretty(pg_total_relation_size(schemaname||'.'||tablename)) AS total_size, pg_size_pretty(pg_relation_size(schemaname||'.'||tablename)) AS table_size, pg_size_pretty(pg_total_relation_size(schemaname||'.'||tablename) - pg_relation_size(schemaname||'.'||tablename)) AS index_size FROM dbe_perf.tables WHERE schemaname NOT IN ('pg_catalog', 'dbe_perf') ORDER BY pg_total_relation_size(schemaname||'.'||tablename) DESC LIMIT 10;"
```

**关键发现**: 1. `/gaussdb/data` 分区使用率确认为96%。2. 业务数据库 `mydb` 的总大小异常，达到800GB，远超预期。3. 空间占用TOP1的表是核心交易表 `t_order`，其总大小约750GB，其中索引部分 (`index_size`) 高达650GB，而表数据部分 (`table_size`) 仅约100GB。索引大小是表数据的6.5倍，极不正常。

**考虑的假设**: C3-RC-03, C3-RC-05
**排除的假设**: C3-RC-03 (表/索引膨胀致空间持续增长)：已确认是索引膨胀，但需进一步确认是autovacuum问题还是索引维护问题。, C3-RC-05 (日志文件无限增长)：检查 `pg_log` 和 `pg_xlog` 目录大小正常，排除此原因。

### 根因确认 [T+30m]

深入分析 `t_order` 表上索引的具体膨胀情况，并检查autovacuum和索引维护历史。

**确认根因**: B1-RC-05
**证据**: 1. 执行 `gsql -d mydb -c "SELECT indexrelid::regclass AS index_name, pg_size_pretty(pg_relation_size(indexrelid)) AS index_size, (pg_stat_get_dead_tuples(indexrelid)) AS dead_tuples, (pg_stat_get_live_tuples(indexrelid)) AS live_tuples FROM pg_stat_user_indexes WHERE relid = 't_order'::regclass;"`，发现主键索引 `t_order_pkey` 大小约400GB，死元组数 (`dead_tuples`) 高达数千万，与活元组 (`live_tuples`) 数量级相当，说明索引内部存在大量无效条目未被回收。2. 查询 `dbe_perf.stat_user_tables` 确认 `t_order` 表的 `last_autovacuum` 和 `last_autoanalyze` 时间均为近期，说明autovacuum在运行。但autovacuum主要清理表死元组，对B树索引内部死元组的清理能力有限，特别是对于高更新频率的字段（如状态字段）上的索引。3. 查询运维记录，确认该表自上线以来从未执行过 `REINDEX` 操作。综合判断，根因是核心交易表上的索引因长期高并发DML（尤其是UPDATE）导致严重膨胀，且长期未进行 `REINDEX` 维护，无效空间无法被有效回收，最终导致数据库文件异常膨胀并耗尽磁盘空间。

### 修复措施

在业务低峰期，对膨胀最严重的索引执行在线重建，并规划定期索引维护任务。

**修复操作**:

- 1. 业务低峰期，使用 `gsql -d mydb -c 'REINDEX INDEX CONCURRENTLY t_order_pkey;'` 在线重建主键索引，避免锁表。
- 2. 依次对 `t_order` 表其他膨胀严重的二级索引执行 `REINDEX INDEX CONCURRENTLY`。
- 3. 重建后，`t_order` 表总大小从750GB下降至约150GB，释放大量磁盘空间。
- 4. 将关键业务表的 `REINDEX` 操作纳入月度维护计划，根据 `pg_stat_user_indexes` 中的死元组比例触发。
