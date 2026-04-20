# 因autovacuum禁用导致表膨胀触发的磁盘空间告警

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `B1-RC-03_EP-DSK_L1` |
| 生成模式 | direct |
| 根因 | B1-RC-03 — autovacuum被禁用或配置不当 |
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
  - `autovacuum` = `off`
  - `autovacuum_max_workers` = `3`
  - `autovacuum_vacuum_cost_delay` = `20ms`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| B1-RC-03 | RC | autovacuum被禁用或配置不当 | root_cause |
| OB-007 | OB | 死元组比例超过阈值 | intermediate |
| OB-024 | OB | 磁盘使用率超过阈值 | surface |

### 因果边

- **B1-RC-03** → **OB-007**: autovacuum进程被全局禁用（autovacuum=off），导致数据库无法自动清理UPDATE/DELETE操作产生的死元组，死元组在表中持续累积，比例远超正常阈值。
- **OB-007** → **OB-024**: 大量死元组未被清理，导致表和索引物理文件持续膨胀，占用的磁盘空间不断增长，最终触发磁盘使用率告警。

## 诊断过程

### 告警触发 [T+0m]

DBA收到监控系统告警，显示数据库主节点（Primary）所在服务器的磁盘使用率超过90%阈值，且仍在持续上升。

**观察到的现象**: OB-024

### 排查过程 [T+10m]

DBA登录主节点，首先检查数据库整体大小和表空间使用情况，发现特定业务数据库（`biz_db`）大小异常增长。随后检查该库中表的死元组比例。

**观察到的现象**: OB-027, OB-007

**执行的命令**:

```sql
gsql -d postgres -c "SELECT datname, pg_database_size(datname) FROM pg_database ORDER BY 2 DESC;"
```

```sql
gsql -d biz_db -c "SELECT schemaname, relname, n_dead_tup, n_live_tup, round(n_dead_tup::numeric/(n_dead_tup+n_live_tup+1)*100,2) as dead_ratio FROM pg_stat_user_tables WHERE n_dead_tup > 0 ORDER BY dead_ratio DESC LIMIT 10;"
```

**关键发现**: 数据库`biz_db`大小超过500GB，远超预期。其中核心交易表`t_order`的死元组比例高达45%，`n_dead_tup`数量超过2亿。其他多个高频更新表也存在类似情况。

**考虑的假设**: C3-RC-03, B1-RC-03
**排除的假设**: C3-RC-03（表/索引膨胀致空间持续增长）：虽然现象符合，但需要先确认膨胀的根本原因。检查发现近期没有异常的大批量数据导入，排除了业务突增导致数据量剧增的可能。

### 根因确认 [T+25m]

DBA怀疑autovacuum清理机制失效，检查数据库的autovacuum相关配置和当前活动。

**确认根因**: B1-RC-03
**证据**: 执行命令 `gsql -d postgres -c 'SHOW autovacuum;'` 返回结果为 `off`。进一步检查`postgresql.conf`配置文件，确认参数`autovacuum`被显式设置为`off`。同时，查询`pg_stat_activity`未发现任何`autovacuum worker`进程在运行。这证实了由于autovacuum被全局禁用，系统无法自动清理死元组，是导致表膨胀和磁盘空间告警的根本原因。

### 修复措施

启用autovacuum并执行手动清理以回收空间。

**修复操作**:

- 1. 在线修改autovacuum参数：`gsql -d postgres -c 'ALTER SYSTEM SET autovacuum TO on;'`
- 2. 重载配置使参数生效：`gsql -d postgres -c 'SELECT pg_reload_conf();'`
- 3. 为避免对业务产生长时间影响，对死元组最严重的`t_order`表在业务低峰期执行手动VACUUM FULL以立即回收空间：`gsql -d biz_db -c 'VACUUM FULL VERBOSE t_order;'`
- 4. 制定计划，对其他高死元组比例的表分批进行手动VACUUM或调整autovacuum相关阈值（如`autovacuum_vacuum_scale_factor`）使其更积极触发。
