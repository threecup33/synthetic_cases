# 因表膨胀导致数据盘满引发的备份失败

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `C3-RC-03_EP-BKP_L3` |
| 生成模式 | direct |
| 根因 | C3-RC-03 — 表/索引膨胀致空间持续增长 |
| 表象入口 | OB-050 — 备份进程退出码非0 |
| 入口组 | EP-BKP |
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
  - `data_directory` = `/gaussdb/data/dn1`
  - `archive_mode` = `on`
  - `archive_command` = `cp %p /archive/%f`
  - `autovacuum` = `on`
  - `autovacuum_vacuum_scale_factor` = `0.2`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| C3-RC-03 | RC | 表/索引膨胀致空间持续增长 | root_cause |
| OB-027 | OB | pg_database_size突增 | intermediate |
| OB-024 | OB | 磁盘使用率超过阈值 | intermediate |
| OB-051 | OB | 备份目标路径剩余空间不足 | intermediate |
| OB-053 | OB | 备份文件大小异常（过小或为空） | intermediate |
| OB-050 | OB | 备份进程退出码非0 | surface |

### 因果边

- **C3-RC-03** → **OB-027**: 由于核心业务表存在大量UPDATE/DELETE操作，且autovacuum清理不及时，导致死元组堆积，表和索引物理文件持续膨胀，使得数据库整体占用空间快速增长。
- **OB-027** → **OB-024**: 数据库数据文件（pg_database_size）的持续增长，直接占用了数据目录所在磁盘分区的空间，导致磁盘使用率不断攀升并最终超过告警阈值（如90%）。
- **OB-024** → **OB-051**: 数据盘空间已满，导致备份工具（gs_basebackup）在创建备份文件时，无法在指定的本地临时目录或目标路径写入足够的数据，因为目标路径的剩余空间已不足。
- **OB-051** → **OB-053**: 由于磁盘空间不足，备份进程在写入过程中遭遇“No space left on device”错误，导致备份文件写入不完整，最终生成的备份文件大小远小于预期或为空文件。
- **OB-053** → **OB-050**: 备份工具（gs_basebackup）在检测到文件写入失败或生成的文件大小异常后，以非零退出码（如1）终止进程，表示备份任务失败。

## 误导假设

### 假设 1: C3-RC-01 — 归档进程长期阻塞致WAL无法释放

- 支持该假设的 OB: OB-024, OB-025
- 排除证据: DBA检查了WAL归档状态和目录大小。使用 `gsql -c "SELECT * FROM pg_stat_archiver;"` 发现 `last_failed_time` 为空，`last_archived_time` 与当前时间接近，归档进程正常。检查 `pg_xlog` (或 `pg_wal`) 目录大小 `du -sh $PGDATA/pg_xlog`，发现其大小稳定在正常范围内（几个GB），并未异常增长。这表明WAL日志可以被正常归档和清理，并非导致磁盘满的主要原因。

## 诊断过程

### 告警触发 [T+0m]

夜间定时备份任务告警，备份脚本日志显示gs_basebackup命令执行失败，退出码为1。监控系统同时触发数据盘使用率超过95%的告警。

**观察到的现象**: OB-050, OB-024

### 排查过程 [T+10m]

登录主节点，首先检查备份失败的具体原因和磁盘空间详情。初步怀疑是WAL归档失败导致空间无法释放。

**观察到的现象**: OB-051, OB-053, OB-025

**执行的命令**:

```sql
tail -100 /var/log/backup.log
```

```sql
df -h /gaussdb/data
```

```sql
gsql -p 26000 -c "SELECT * FROM pg_stat_archiver;"
```

```sql
du -sh /gaussdb/data/dn1/pg_xlog
```

```sql
find /gaussdb/data/dn1/pg_xlog -type f -name '*.backup' | wc -l
```

**关键发现**: 备份日志显示错误信息：'could not write to file \"/backup/gs_basebackup_temp/...\": No space left on device'。数据盘使用率100%。但WAL归档状态正常，last_archived_wal持续更新，pg_xlog目录大小仅3GB，未发现大量积压的.ready文件或过期的WAL段。

**考虑的假设**: C3-RC-01
**排除的假设**: C3-RC-01 — 归档命令执行正常，WAL目录大小稳定，排除了因归档阻塞导致WAL堆积占满磁盘的可能性。

### 根因确认 [T+30m]

排除归档问题后，聚焦于数据文件本身的增长。检查数据库总体大小及表级空间使用情况，定位空间消耗最大的对象。

**执行的命令**:

```sql
gsql -p 26000 -c "SELECT datname, pg_database_size(datname) FROM pg_database ORDER BY 2 DESC;"
```

```sql
gsql -p 26000 -c "SELECT schemaname, tablename, pg_relation_size(relid) as table_size, pg_total_relation_size(relid) as total_size, n_live_tup, n_dead_tup FROM dbe_perf.user_tables WHERE schemaname NOT IN ('pg_catalog', 'dbe_perf') ORDER BY total_size DESC LIMIT 10;"
```

```sql
gsql -p 26000 -c "SELECT schemaname, tablename, indexname, pg_relation_size(indexrelid) as index_size FROM dbe_perf.user_indexes WHERE schemaname NOT IN ('pg_catalog', 'dbe_perf') ORDER BY index_size DESC LIMIT 10;"
```

```sql
gsql -p 26000 -c "SELECT schemaname, tablename, last_autovacuum, last_autoanalyze FROM dbe_perf.user_tables WHERE tablename = 'core_order';"
```

**确认根因**: C3-RC-03
**证据**: 发现数据库总大小异常巨大。核心业务表 `core_order` 的 `total_size` 高达 800GB，但其 `n_live_tup`（活元组）仅为 1亿条，`n_dead_tup`（死元组）却高达 4亿条。该表的 `last_autovacuum` 时间远在两周以前。同时，该表上的多个索引大小也异常庞大。这表明由于高频率的UPDATE/DELETE操作，且autovacuum未能有效清理死元组，导致表和索引严重膨胀，是数据文件体积暴增、占满磁盘的根本原因。

### 修复措施

紧急清理磁盘空间并处理表膨胀问题。

**修复操作**:

- 1. 临时清理部分非关键日志文件，释放少量空间使备份任务可临时运行。
- 2. 在业务低峰期，对 `core_order` 表执行手动VACUUM FULL：`gsql -p 26000 -c \"VACUUM FULL VERBOSE core_order;\"`。
- 3. 对相关膨胀索引执行REINDEX：`gsql -p 26000 -c \"REINDEX TABLE core_order;\"`。
- 4. 调整该表的autovacuum参数，降低触发阈值：`ALTER TABLE core_order SET (autovacuum_vacuum_scale_factor = 0.05, autovacuum_vacuum_cost_limit = 2000);`。
- 5. 验证备份任务恢复正常，并监控磁盘使用率下降。
