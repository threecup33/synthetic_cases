# 核心业务表死元组堆积导致磁盘空间告警

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `B1-RC-06_EP-DSK_L1` |
| 生成模式 | direct |
| 根因 | B1-RC-06 — autovacuum清理速率追不上写入产生死元组速率 |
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
  - `autovacuum_max_workers` = `3`
  - `autovacuum_vacuum_cost_limit` = `200`
  - `autovacuum_vacuum_scale_factor` = `0.2`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| B1-RC-06 | RC | autovacuum清理速率追不上写入产生死元组速率 | root_cause |
| OB-007 | OB | 死元组比例超过阈值 | intermediate |
| OB-024 | OB | 磁盘使用率超过阈值 | surface |

### 因果边

- **B1-RC-06** → **OB-007**: 业务高峰期对核心表进行大批量UPDATE/DELETE操作，产生了大量死元组。由于autovacuum的清理速度（受限于autovacuum_vacuum_cost_limit和autovacuum_max_workers配置）远低于死元组的产生速度，导致死元组在表中持续累积，比例远超autovacuum触发阈值。
- **OB-007** → **OB-024**: 表中堆积的大量死元组未被及时清理，导致表文件（包括主表和索引）物理尺寸持续膨胀，占用了大量磁盘空间。由于表膨胀是物理文件增长，直接导致pg_database_size()函数返回的数据库总大小不断攀升，最终触发磁盘使用率告警。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发磁盘使用率告警，显示数据库主节点数据目录所在分区的使用率已达到95%，超过90%的告警阈值。告警信息显示过去24小时内磁盘使用率呈线性增长趋势。

**观察到的现象**: OB-024

### 排查过程 [T+10m]

登录主节点，首先检查数据库总体大小和表空间使用情况，确认是数据库文件本身增长导致。然后排查大表，并检查其膨胀情况。

**观察到的现象**: OB-007, OB-027

**执行的命令**:

```sql
df -h /gaussdb/data
```

```sql
gsql -d postgres -c "SELECT pg_database_size('业务库名')/1024/1024/1024 as db_size_gb;"
```

```sql
gsql -d 业务库名 -c "SELECT schemaname, tablename, pg_relation_size(schemaname||'.'||tablename)/1024/1024/1024 as size_gb FROM pg_tables WHERE schemaname NOT IN ('pg_catalog', 'information_schema') ORDER BY size_gb DESC LIMIT 10;"
```

```sql
gsql -d 业务库名 -c "SELECT schemaname, relname, n_live_tup, n_dead_tup, round(n_dead_tup::numeric/(n_live_tup+n_dead_tup), 4) as dead_ratio FROM pg_stat_user_tables WHERE n_dead_tup > 0 ORDER BY dead_ratio DESC LIMIT 5;"
```

**关键发现**: 数据库总体大小在过去24小时增长了约200GB。发现核心业务表`t_order`的物理大小最大，且其`n_dead_tup`（死元组数）高达1.2亿，`n_live_tup`（活元组数）为8000万，死元组比例(`dead_ratio`)达到60%，远超autovacuum默认触发阈值（20%）。

**考虑的假设**: C3-RC-03, B1-RC-06
**排除的假设**: C3-RC-03：表/索引膨胀致空间持续增长。虽然现象符合，但此RC是结果而非根本原因。需要进一步探究为何autovacuum没有及时清理死元组以阻止膨胀。

### 根因确认 [T+30m]

深入检查autovacuum的运行状态和配置，并与业务写入模式进行比对。

**确认根因**: B1-RC-06
**证据**: 1. 查询`dbe_perf.stat_user_tables`确认`t_order`表的`last_autovacuum`时间在一天前，而当前死元组比例高达60%，说明autovacuum触发后未能有效清理。
2. 检查`pg_stat_activity`发现有几个autovacuum worker进程长时间处于`active`状态，但进展缓慢。
3. 分析业务日志发现，在告警时段内，有一个定时的批量数据归档任务，对`t_order`表执行了高频的`UPDATE status`和`DELETE`操作，每分钟产生约50万死元组。
4. 计算得出：当前autovacuum配置下，单个worker的清理速率约为每分钟10万元组。即使3个worker全用于清理该表，清理速率(30万/分钟)也远低于死元组的产生速率(50万/分钟)，导致净死元组数持续增加，表持续膨胀。

### 修复措施

临时增加清理能力并优化业务操作，长期调整autovacuum策略。

**修复操作**:

- 临时措施：在业务低峰期，手动执行`VACUUM (VERBOSE, ANALYZE) t_order;`以快速回收空间。
- 参数调整：动态调整`autovacuum_vacuum_cost_limit`从200提高到1000，并增加`autovacuum_max_workers`从3到5，以提升整体清理吞吐量。
- 业务优化：与开发团队协调，将批量归档任务由每分钟执行改为每小时执行，并分批提交，降低死元组的瞬时产生速率。
- 监控加固：对核心表的死元组比例(`n_dead_tup/(n_live_tup+n_dead_tup)`)设置监控告警，阈值设为30%，早于空间告警发现问题。
