# 主库autovacuum进程CPU占用过高导致系统负载和CPU使用率告警

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `C1-RC-03_EP-CPU_L1` |
| 生成模式 | direct |
| 根因 | C1-RC-03 — autovacuum进程CPU占用过高 |
| 表象入口 | OB-016 — CPU使用率持续超过90% |
| 入口组 | EP-CPU |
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
  - `autovacuum_max_workers` = `10`
  - `autovacuum_vacuum_cost_limit` = `2000`
  - `maintenance_work_mem` = `1GB`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| C1-RC-03 | RC | autovacuum进程CPU占用过高 | root_cause |
| OB-017 | OB | load average超过CPU核数 | intermediate |
| OB-016 | OB | CPU使用率持续超过90% | surface |

### 因果边

- **C1-RC-03** → **OB-017**: 多个autovacuum worker进程被触发，持续进行高强度的元组扫描、清理和索引重建，这些计算密集型操作导致系统负载急剧上升，load average超过CPU物理核数。
- **OB-017** → **OB-016**: 高系统负载意味着大量进程（主要是autovacuum worker）处于可运行状态，争抢CPU时间片，导致CPU使用率持续处于高位（超过90%），用户态和系统态CPU时间均被大量消耗。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发CPU使用率告警，显示数据库主节点CPU使用率持续超过95%，已持续15分钟。同时，系统负载（load average）也显示异常升高。

**观察到的现象**: OB-016

### 排查过程 [T+5m]

DBA登录主节点，首先使用top命令确认CPU使用情况，发现多个名为`gaussdb: autovacuum worker`的进程CPU占用率很高。随后连接到数据库，检查当前活动会话和系统负载。

**观察到的现象**: OB-017

**执行的命令**:

```sql
top -c -u omm
```

```sql
gsql -p 5432 -d postgres -c "SELECT pid, usename, application_name, state, query FROM pg_stat_activity WHERE backend_type = 'autovacuum worker' OR query LIKE '%vacuum%';"
```

```sql
gsql -p 5432 -d postgres -c "SELECT schemaname, relname, n_dead_tup, last_autovacuum, last_autoanalyze FROM pg_stat_all_tables WHERE n_dead_tup > 1000 ORDER BY n_dead_tup DESC LIMIT 10;"
```

```sql
gsql -p 5432 -d postgres -c "SELECT name, setting FROM pg_settings WHERE name LIKE '%autovacuum%' OR name = 'maintenance_work_mem';"
```

**关键发现**: 1. top命令显示，系统负载（load average 1/5/15分钟）分别为 12.5, 11.8, 10.2，远超服务器8个物理核。2. pg_stat_activity显示有8个活跃的autovacuum worker进程，状态为`active`，正在对不同的表执行VACUUM操作。3. pg_stat_all_tables显示多个核心业务表的死元组数量（n_dead_tup）异常高，均超过百万级别，且last_autovacuum时间较久远。4. 配置显示autovacuum_max_workers=10，maintenance_work_mem=1GB。

**考虑的假设**: C1-RC-01, C1-RC-02, C1-RC-03
**排除的假设**: C1-RC-01：未发现大量并发全表扫描的慢查询。, C1-RC-02：活跃会话中业务查询数量正常，且多为短时查询，CPU占用不高。

### 根因确认 [T+20m]

结合观察到的现象，确认根因为autovacuum进程CPU占用过高。进一步分析触发原因。

**确认根因**: C1-RC-03
**证据**: 1. 多个autovacuum worker进程（达到max_workers上限附近）同时处于活跃状态，是CPU的主要消耗者。2. 这些worker正在清理多个死元组比例极高的表，清理过程涉及全表扫描、标记死元组、更新索引等CPU密集型操作。3. 由于maintenance_work_mem配置较大（1GB），每个worker可以一次性在内存中处理更多死元组，减少了I/O但增加了单次CPU计算强度。4. 历史数据表明，前一日有批量数据删除作业，产生了海量死元组，触发了autovacuum的激进清理。

### 修复措施

临时降低autovacuum进程的CPU影响，并规划长期优化。

**修复操作**:

- 1. 动态调整参数，降低单个autovacuum worker的资源消耗和并发度：`gsql -c \"SET autovacuum_vacuum_cost_delay = 20;\"` (增加延迟) 和 `gsql -c \"SET autovacuum_vacuum_cost_limit = 500;\"` (降低单次工作量)。
- 2. 对死元组最多、最影响业务的1-2张表，在业务低峰期手动执行VACUUM ANALYZE，加速清理。
- 3. 建议业务侧优化批量删除逻辑，改为分批删除，避免一次性产生过多死元组。
- 4. 长期监控pg_stat_all_tables的死元组增长情况，考虑调整autovacuum的触发阈值（autovacuum_vacuum_scale_factor/threshold）。
