# 核心业务表膨胀导致数据盘空间告警

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `C3-RC-03_EP-DSK_L1` |
| 生成模式 | direct |
| 根因 | C3-RC-03 — 表/索引膨胀致空间持续增长 |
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
  - `autovacuum_vacuum_scale_factor` = `0.2`
  - `autovacuum_vacuum_cost_delay` = `20ms`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| C3-RC-03 | RC | 表/索引膨胀致空间持续增长 | root_cause |
| OB-027 | OB | pg_database_size突增 | intermediate |
| OB-024 | OB | 磁盘使用率超过阈值 | surface |

### 因果边

- **C3-RC-03** → **OB-027**: 由于autovacuum配置不当，对核心业务表的高频UPDATE/DELETE操作产生了大量死元组，且清理速度跟不上，导致表和索引物理文件持续膨胀，数据库整体占用空间快速增长。
- **OB-027** → **OB-024**: 数据库数据文件（pg_database_size）的持续增长，直接消耗了数据盘（/data）的可用空间，最终导致磁盘使用率超过告警阈值（如90%）。

## 诊断过程

### 告警触发 [T+0m]

DBA收到监控系统告警，显示生产数据库主节点（Primary）的数据盘（/data）使用率已达到92%，超过90%的告警阈值。

**观察到的现象**: OB-024

### 排查过程 [T+10m]

DBA首先登录主节点，检查磁盘空间占用详情，并查询数据库整体大小。

**观察到的现象**: OB-027

**执行的命令**:

```sql
df -h /data
```

```sql
gsql -d postgres -c "SELECT pg_database.datname, pg_database_size(pg_database.datname) FROM pg_database ORDER BY 2 DESC;"
```

**关键发现**: 1. `df -h` 确认 /data 分区使用率92%。2. `pg_database_size` 查询显示业务数据库（`prod_db`）大小约为800GB，相比一周前的监控快照（约600GB）增长了200GB，增长异常。

**考虑的假设**: C3-RC-01, C3-RC-02, C3-RC-03, C3-RC-05
**排除的假设**: C3-RC-01: 检查WAL日志目录（`pg_xlog`）大小正常，归档状态正常，无积压。, C3-RC-02: 检查临时文件目录（`pgsql_tmp`）无大量残留文件。, C3-RC-05: 检查数据库日志目录（`pg_log`）大小正常，日志轮转策略生效。

### 根因确认 [T+30m]

DBA聚焦于数据库内部空间使用，分析具体表和索引的膨胀情况。

**确认根因**: C3-RC-03
**证据**: 1. 查询 `dbe_perf.stat_user_tables` 发现核心订单表（`t_order`）的 `n_live_tup`（活元组）约5000万，`n_dead_tup`（死元组）高达约1.2亿，死元组比例异常。2. 查询 `pg_relation_size` 确认 `t_order` 表及其主键索引的物理大小合计超过400GB。3. 检查 `pg_stat_all_tables` 发现该表的 `last_autovacuum` 时间在一天前，但 `autovacuum_count` 很低，表明autovacuum虽然触发但清理效率低下，未能跟上业务UPDATE/DELETE的速率，导致死元组堆积和物理文件膨胀。

### 修复措施

采取紧急空间回收和优化autovacuum策略。

**修复操作**:

- 1. 在业务低峰期，对 `t_order` 表执行 `VACUUM FULL` 以回收空间（此操作会锁表）。
- 2. 调整该表的autovacuum参数，降低触发阈值并提高清理速度：`ALTER TABLE t_order SET (autovacuum_vacuum_scale_factor = 0.05, autovacuum_vacuum_cost_limit = 2000);`
- 3. 监控磁盘空间，`VACUUM FULL` 后数据库大小回落至约450GB，/data分区使用率降至65%。
