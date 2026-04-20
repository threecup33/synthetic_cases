# 表膨胀引发磁盘空间告警并导致主备复制延迟

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `C3-RC-03_EP-REP_L2` |
| 生成模式 | direct |
| 根因 | C3-RC-03 — 表/索引膨胀致空间持续增长 |
| 表象入口 | OB-034 — 主备复制延迟持续升高 |
| 入口组 | EP-REP |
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
  - `wal_keep_segments` = `1024`
  - `archive_mode` = `on`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| C3-RC-03 | RC | 表/索引膨胀致空间持续增长 | root_cause |
| OB-027 | OB | pg_database_size突增 | intermediate |
| OB-024 | OB | 磁盘使用率超过阈值 | intermediate |
| OB-034 | OB | 主备复制延迟持续升高 | surface |

### 因果边

- **C3-RC-03** → **OB-027**: 由于核心业务表上的频繁UPDATE/DELETE操作，且autovacuum清理速率不足，导致表内死元组堆积，表文件物理尺寸（pg_relation_size）持续增长，进而使得整个数据库的物理大小（pg_database_size）出现异常突增。
- **OB-027** → **OB-024**: 数据库物理文件（数据文件、WAL日志等）的持续增长，直接占用了数据盘的大量存储空间。当数据盘总容量固定时，数据库文件占用空间的快速增长会导致磁盘使用率迅速攀升并超过预设的告警阈值（如85%）。
- **OB-024** → **OB-034**: 主库数据盘空间不足，导致WAL日志写入和归档操作变慢。备库的WAL接收进程（WAL receiver）虽然能收到日志，但主库的WAL发送进程（WAL sender）可能因I/O等待或归档命令执行缓慢而延迟发送新的WAL段。同时，备库在应用（replay）WAL时，也可能因I/O性能下降而变慢，最终表现为备库的replay_lsn持续落后于主库的sent_lsn，复制延迟不断升高。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发告警，显示生产环境GaussDB主备集群的复制延迟持续升高，已超过5分钟，且延迟值仍在增长。同时收到备库日志中关于流复制延迟的警告信息。

**观察到的现象**: OB-034

### 排查过程 [T+10m]

登录主库，首先检查复制状态和网络。使用gsql连接数据库，查询复制状态和备库延迟。发现备库replay位置确实落后。检查主库WAL发送进程状态和网络连接，均正常。随后检查系统资源，发现主库数据盘使用率已高达92%。

**观察到的现象**: OB-034, OB-024, OB-027

**执行的命令**:

```sql
gsql -d postgres -c "SELECT pid, application_name, client_addr, state, sync_state, sent_lsn, write_lsn, flush_lsn, replay_lsn FROM pg_stat_replication;"
```

```sql
df -h /gaussdb/data
```

```sql
gsql -d postgres -c "SELECT pg_size_pretty(pg_database_size('业务库名'));"
```

```sql
gsql -d 业务库名 -c "SELECT schemaname, relname, n_live_tup, n_dead_tup, round(n_dead_tup::numeric/(n_live_tup+n_dead_tup), 4) as dead_ratio FROM pg_stat_user_tables WHERE n_dead_tup > 0 ORDER BY dead_ratio DESC LIMIT 5;"
```

**关键发现**: 1. 备库replay_lsn落后sent_lsn约1GB。2. 主库数据目录所在磁盘使用率92%。3. 数据库总大小相比一周前增长了约40%。4. 核心订单表`t_order`的死元组比例高达35%。

**考虑的假设**: E1-RC-01, E1-RC-02, C3-RC-06
**排除的假设**: E1-RC-01 (网络带宽不足)：主备间网络监控显示带宽使用率正常，无丢包。, E1-RC-02 (备库I/O能力不足)：检查备库磁盘I/O监控，await和utilization均处于健康范围。, C3-RC-06 (主备延迟致WAL无法回收)：查询`pg_stat_archiver`显示最近归档成功，且`pg_ls_waldir()`显示未归档的WAL段数量在`wal_keep_segments`限制内，并非WAL堆积导致空间满。

### 根因确认 [T+30m]

聚焦于磁盘空间被谁占用。进一步分析数据库内各对象的大小和增长情况，确认空间占用的主要来源。

**确认根因**: C3-RC-03
**证据**: 执行命令 `gsql -d 业务库名 -c "SELECT schemaname, relname, pg_size_pretty(pg_relation_size(oid)) as size, pg_size_pretty(pg_total_relation_size(oid)) as total_size FROM pg_class WHERE relkind IN ('r', 't') AND relnamespace NOT IN (SELECT oid FROM pg_namespace WHERE nspname IN ('pg_catalog', 'information_schema')) ORDER BY pg_total_relation_size(oid) DESC LIMIT 10;"` 发现，表`t_order`及其索引的总物理大小异常巨大，远超根据表记录数估算的合理大小。结合之前查出的高死元组比例，确认该表因autovacuum清理不及时（`autovacuum_vacuum_scale_factor=0.2`对于亿级表来说阈值过高），发生了严重的表膨胀，是导致数据库文件体积暴增和磁盘空间告警的直接原因。磁盘空间不足进而影响了WAL相关I/O效率，最终表现为复制延迟。

### 修复措施

紧急清理磁盘空间并实施长效优化。

**修复操作**:

- 1. 紧急清理：在主库业务低峰期，对膨胀最严重的`t_order`表执行`VACUUM FULL`（或`ALTER TABLE t_order SET (autovacuum_enabled = on); VACUUM (VERBOSE, ANALYZE) t_order;` 若允许锁表时间较短）。
- 2. 参数调优：针对大表，调整其单独的autovacuum参数：`ALTER TABLE t_order SET (autovacuum_vacuum_scale_factor = 0.01, autovacuum_vacuum_cost_delay = 10);`
- 3. 空间监控：加强针对单表物理大小和死元组比例的监控告警。
- 4. 归档检查：确保归档目录有足够空间，避免因归档失败引发连锁问题。
