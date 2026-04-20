# 因autovacuum配置不当导致死元组堆积引发的磁盘空间告警

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `B1-RC-03_EP-DSK_L2` |
| 生成模式 | direct |
| 根因 | B1-RC-03 — autovacuum被禁用或配置不当 |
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
  - `autovacuum` = `off`
  - `autovacuum_vacuum_scale_factor` = `0.2`
  - `autovacuum_analyze_scale_factor` = `0.1`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| B1-RC-03 | RC | autovacuum被禁用或配置不当 | root_cause |
| OB-007 | OB | 死元组比例超过阈值 | intermediate |
| OB-027 | OB | pg_database_size突增 | intermediate |
| OB-024 | OB | 磁盘使用率超过阈值 | surface |

### 因果边

- **B1-RC-03** → **OB-007**: autovacuum进程被禁用或配置的触发阈值过高，导致其无法及时启动清理任务。数据库持续进行高频率的UPDATE/DELETE操作，产生大量死元组，这些死元组未被清理，导致死元组比例持续累积并超过健康阈值。
- **OB-007** → **OB-027**: 死元组是逻辑上已删除但物理上仍占据空间的数据。当死元组比例过高且未被autovacuum清理时，表文件的实际物理大小（pg_database_size统计）会持续增长，因为数据库需要为新的数据行分配新的物理空间，而旧空间未被回收复用。
- **OB-027** → **OB-024**: 数据库文件（表、索引等）的物理大小持续异常增长，最终会耗尽数据目录所在分区的可用磁盘空间，导致磁盘使用率监控告警被触发。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发磁盘使用率告警，显示主库数据目录 `/gaussdb/data` 所在分区使用率超过95%。告警信息为磁盘空间即将耗尽。

**观察到的现象**: OB-024

### 排查过程 [T+10m]

DBA登录主库，首先检查数据库总体大小和文件系统使用情况，确认是数据库文件导致的空间增长。

**观察到的现象**: OB-027

**执行的命令**:

```sql
df -h /gaussdb/data
```

```sql
gsql -d postgres -c "SELECT datname, pg_database_size(datname) FROM pg_database ORDER BY 2 DESC;"
```

```sql
gsql -d postgres -c "SELECT schemaname, tablename, pg_relation_size(schemaname||'.'||tablename) FROM pg_tables WHERE schemaname NOT IN ('pg_catalog', 'information_schema') ORDER BY 3 DESC LIMIT 10;"
```

**关键发现**: 文件系统使用率96%。数据库 `prod_db` 大小异常，达到800GB，远超日常基线（约300GB）。几个核心业务表物理尺寸巨大。

**考虑的假设**: C3-RC-03, C3-RC-05
**排除的假设**: C3-RC-05 (日志文件无限增长)：检查 `pg_log` 和 `gs_profile` 目录大小正常，排除了日志膨胀。, C3-RC-03 (表/索引膨胀)：这是一个可能方向，但需要进一步确认膨胀的具体原因。

### 根因确认 [T+30m]

DBA怀疑是表膨胀，进一步检查表的死元组情况和autovacuum状态。

**执行的命令**:

```sql
gsql -d prod_db -c "SELECT schemaname, relname, n_live_tup, n_dead_tup, round(n_dead_tup::numeric/(n_live_tup+n_dead_tup), 4) as dead_ratio FROM pg_stat_user_tables WHERE n_live_tup > 0 ORDER BY dead_ratio DESC LIMIT 10;"
```

```sql
gsql -d postgres -c "SHOW autovacuum;"
```

```sql
gsql -d postgres -c "SELECT name, setting FROM pg_settings WHERE name LIKE 'autovacuum%' AND name NOT LIKE '%max_workers%' ORDER BY name;"
```

```sql
gsql -d prod_db -c "SELECT relname, last_vacuum, last_autovacuum, last_analyze, last_autoanalyze FROM pg_stat_user_tables WHERE relname IN ('order_table', 'user_log_table');"
```

**确认根因**: B1-RC-03
**证据**: 关键发现：1) 多个核心表的死元组比例（dead_ratio）超过40%，远超10%的健康阈值（OB-007）。2) 参数 `autovacuum` 被设置为 `off`。3) `last_autovacuum` 和 `last_autoanalyze` 时间戳显示这些表在过去一周内从未被自动清理或分析过。结合业务存在高频的订单状态更新（UPDATE）和日志清理（DELETE）操作，确认根因为autovacuum被全局禁用，导致死元组无法被自动回收，引起表文件物理空间持续膨胀，最终耗尽磁盘。

### 修复措施

启用autovacuum并执行紧急手动清理以回收空间，后续调整监控和配置。

**修复操作**:

- 在业务低峰期，对死元组比例最高的表执行手动VACUUM FULL：`gsql -d prod_db -c "VACUUM FULL VERBOSE ANALYZE order_table;"` （注：VACUUM FULL会锁表且需要额外空间，需谨慎评估）
- 动态修改参数启用autovacuum：`gsql -d postgres -c "ALTER SYSTEM SET autovacuum = on;"`
- 重新加载配置：`gsql -d postgres -c "SELECT pg_reload_conf();"`
- 将 `autovacuum_vacuum_scale_factor` 从默认的0.2调整为0.05，使autovacuum对死元组更敏感。
- 将autovacuum相关配置固化到 `postgresql.conf` 文件中并重启生效。
- 建立对表死元组比例的定期监控告警。
