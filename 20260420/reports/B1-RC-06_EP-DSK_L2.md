# 业务高峰写入导致死元组堆积，数据库文件膨胀触发磁盘空间告警

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `B1-RC-06_EP-DSK_L2` |
| 生成模式 | direct |
| 根因 | B1-RC-06 — autovacuum清理速率追不上写入产生死元组速率 |
| 表象入口 | OB-024 — 磁盘使用率超过阈值 |
| 入口组 | EP-DSK |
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
  - `autovacuum_max_workers` = `3`
  - `autovacuum_vacuum_cost_limit` = `200`
  - `autovacuum_vacuum_scale_factor` = `0.2`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| B1-RC-06 | RC | autovacuum清理速率追不上写入产生死元组速率 | root_cause |
| OB-007 | OB | 死元组比例超过阈值 | intermediate |
| OB-027 | OB | pg_database_size突增 | intermediate |
| OB-024 | OB | 磁盘使用率超过阈值 | surface |

### 因果边

- **B1-RC-06** → **OB-007**: 由于业务写入量激增，而autovacuum的清理速度（受限于autovacuum_vacuum_cost_limit和autovacuum_max_workers）无法及时清理UPDATE/DELETE操作产生的死元组，导致表内死元组比例持续累积并超过autovacuum触发阈值。
- **OB-007** → **OB-027**: 大量死元组未被清理，导致表和索引物理文件持续膨胀（Bloat），即使数据量未显著增加，数据库文件占用的磁盘空间也会快速增长，表现为pg_database_size()查询结果持续突增。
- **OB-027** → **OB-024**: 数据库文件（数据文件、索引文件）的持续膨胀，最终耗尽了数据目录所在分区的可用空间，触发操作系统级别的磁盘使用率告警。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发告警，显示数据库主节点（Primary）数据目录所在磁盘分区使用率超过90%阈值。

**观察到的现象**: OB-024

### 排查过程 [T+10m]

DBA登录主节点，首先确认磁盘空间使用情况，发现是数据库文件目录（`/gaussdb/data/db1/base`）占用空间巨大。随后检查数据库整体大小和表空间使用情况。

**观察到的现象**: OB-027

**执行的命令**:

```sql
df -h /gaussdb/data
```

```sql
gsql -p 26000 -d postgres -c "SELECT pg_database_size('业务库名')/1024/1024/1024 as db_size_gb;"
```

```sql
gsql -p 26000 -d 业务库名 -c "SELECT schemaname, tablename, pg_total_relation_size(schemaname||'.'||tablename) as size_bytes FROM pg_tables WHERE schemaname NOT IN ('pg_catalog', 'information_schema') ORDER BY size_bytes DESC LIMIT 5;"
```

**关键发现**: 数据库整体大小（约500GB）远超业务估算的数据量（约200GB）。几个核心业务表的大小异常巨大。

**考虑的假设**: C3-RC-03, C3-RC-05
**排除的假设**: C3-RC-05 (日志文件无限增长)：检查pg_log目录大小正常，且日志已配置轮转。, C3-RC-03 (表/索引膨胀致空间持续增长)：此假设与现象相符，需进一步验证。

### 根因确认 [T+45m]

DBA怀疑是表膨胀导致，进一步检查表的死元组比例和autovacuum活动状态。

**确认根因**: B1-RC-06
**证据**: 使用`pg_stat_all_tables`视图查询，发现多个大表的`n_dead_tup`数量极高（数百万），`n_live_tup`比例很低，死元组比例远超`autovacuum_vacuum_scale_factor`（0.2）。同时查询`pg_stat_activity`发现autovacuum worker进程虽然存在，但`pg_stat_progress_vacuum`显示其清理速度缓慢。结合业务侧确认，近期有持续的高频UPDATE业务，产生了大量死元组。计算得出：死元组产生速率 > (autovacuum_max_workers * autovacuum_vacuum_cost_limit) 所能提供的清理能力，导致清理积压。
关键命令与输出：
`gsql -p 26000 -d 业务库名 -c "SELECT schemaname, relname, n_live_tup, n_dead_tup, round(n_dead_tup::numeric/(n_live_tup+n_dead_tup),3) as dead_ratio, last_autovacuum FROM pg_stat_all_tables WHERE n_dead_tup > 0 ORDER BY n_dead_tup DESC LIMIT 10;"`
输出显示核心表dead_ratio高达0.7，但last_autovacuum时间在几小时前，说明清理不彻底或刚清理完又迅速堆积。

### 修复措施

临时扩容磁盘以解燃眉之急，并调整autovacuum参数，对最严重的表执行手动VACUUM FULL以快速回收空间。

**修复操作**:

- 联系基础设施团队临时扩容数据盘。
- 动态调整参数（需评估影响）：`gs_guc reload -Z datanode -N all -I all -c 'autovacuum_vacuum_cost_limit=1000'` 以提高单次清理成本限制。
- 在业务低峰期，对死元组比例最高的1-2张核心表执行手动激进清理：`gsql -p 26000 -d 业务库名 -c 'VACUUM (FULL, VERBOSE) 核心表名;'`
- 与业务研发沟通，评估是否可优化UPDATE逻辑，减少无效更新。
