# 因表膨胀导致磁盘空间耗尽引发的全量备份失败

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `C3-RC-03_EP-BKP_L2` |
| 生成模式 | direct |
| 根因 | C3-RC-03 — 表/索引膨胀致空间持续增长 |
| 表象入口 | OB-050 — 备份进程退出码非0 |
| 入口组 | EP-BKP |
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
  - `autovacuum_analyze_scale_factor` = `0.1`
  - `maintenance_work_mem` = `1GB`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| C3-RC-03 | RC | 表/索引膨胀致空间持续增长 | root_cause |
| OB-027 | OB | pg_database_size突增 | intermediate |
| OB-024 | OB | 磁盘使用率超过阈值 | intermediate |
| OB-050 | OB | 备份进程退出码非0 | surface |

### 因果边

- **C3-RC-03** → **OB-027**: 由于表/索引膨胀，大量死元组和索引碎片未被清理，导致数据文件物理尺寸持续增大，反映为数据库整体占用空间（pg_database_size）的异常增长。
- **OB-027** → **OB-024**: 数据库数据文件（pg_database_size）的持续增长，直接占用了数据目录所在磁盘分区的存储空间，导致磁盘使用率不断攀升并最终超过预设的告警阈值（如90%）。
- **OB-024** → **OB-050**: 当磁盘使用率超过阈值，剩余空间不足时，gs_basebackup等备份工具在尝试创建备份文件时会因磁盘空间不足而失败，进程以非0退出码退出，并通常在日志中报告“No space left on device”等错误。

## 诊断过程

### 告警触发 [T+0m]

凌晨定时任务执行数据库全量备份（使用gs_basebackup）失败，监控系统收到备份进程退出码非0的告警。检查备份日志发现错误信息为“could not write to file "/backup/gs_basebackup/base.tar.part_00000": No space left on device”。

**观察到的现象**: OB-050

### 排查过程 [T+10m]

登录主库节点，首先检查备份目标路径和数据库数据目录所在磁盘的空间使用情况。

**观察到的现象**: OB-024

**执行的命令**:

```sql
df -h /data /backup
```

```sql
du -sh /data/gaussdb/data/base/* | sort -rh | head -20
```

**关键发现**: 发现数据目录（/data）所在分区使用率已达98%，备份目录（/backup）所在分区使用率正常。初步判断是数据库自身数据增长导致磁盘空间不足。

**考虑的假设**: C3-RC-02, C3-RC-05, C3-RC-03
**排除的假设**: C3-RC-02（大量临时文件未清理）：检查pg_stat_database和pg_stat_bgwriter，未发现近期有大量临时文件生成（temp_files计数正常）。同时检查$PGDATA/pg_tblspc和$PGDATA/base/*/pgsql_tmp目录，未发现大量残留临时文件。, C3-RC-05（日志文件无限增长）：检查pg_log目录大小，其占用空间在正常范围内，且日志轮转策略配置正常，非主要空间占用者。

### 根因确认 [T+30m]

进一步分析数据库内部空间占用，确认是数据表膨胀导致。

**执行的命令**:

```sql
gsql -d postgres -c "SELECT pg_database_size('业务库名')/1024/1024/1024 as db_size_gb;"
```

```sql
gsql -d 业务库名 -c "SELECT schemaname, tablename, pg_relation_size(quote_ident(schemaname)||'.'||quote_ident(tablename)) as table_size, pg_total_relation_size(quote_ident(schemaname)||'.'||quote_ident(tablename)) as total_size, n_live_tup, n_dead_tup, (n_dead_tup::float/(case when n_live_tup+n_dead_tup=0 then 1 else n_live_tup+n_dead_tup end)) as dead_ratio FROM pg_stat_user_tables WHERE n_dead_tup > 0 ORDER BY total_size DESC LIMIT 10;"
```

```sql
gsql -d 业务库名 -c "SELECT schemaname, tablename, indexname, pg_relation_size(quote_ident(schemaname)||'.'||quote_ident(indexname)) as index_size FROM pg_stat_user_indexes WHERE schemaname not like 'pg_%' ORDER BY index_size DESC LIMIT 10;"
```

**确认根因**: C3-RC-03
**证据**: 1. 数据库总大小（pg_database_size）在过去一个月内增长了近一倍，远超业务数据逻辑增长量。2. 发现核心交易表`t_order`的`n_dead_tup`高达数千万，`dead_ratio`超过40%，但其`pg_total_relation_size`巨大，表明存在严重表膨胀。3. 该表上的多个索引尺寸也异常巨大。4. 检查`pg_stat_all_tables`发现该表的`last_autovacuum`时间在一周前，但`n_dead_tup`清理速度远跟不上高频UPDATE/DELETE操作产生死元组的速度，导致膨胀持续累积。

### 修复措施

紧急清理磁盘空间并处理表膨胀问题。

**修复操作**:

- 1. 临时清理部分非关键历史日志文件，释放少量空间使备份任务可临时运行。
- 2. 在业务低峰期，对膨胀最严重的`t_order`表执行手动VACUUM FULL操作：`gsql -d 业务库名 -c "VACUUM FULL VERBOSE ANALYZE t_order;"`。
- 3. 对相关大索引执行REINDEX：`gsql -d 业务库名 -c "REINDEX INDEX CONCURRENTLY idx_order_created;"`。
- 4. 调整该表的autovacuum相关参数，降低触发阈值，加快清理频率：`ALTER TABLE t_order SET (autovacuum_vacuum_scale_factor = 0.05, autovacuum_vacuum_cost_delay = 10);`。
- 5. 监控磁盘使用率恢复正常，重新执行全量备份任务成功。
