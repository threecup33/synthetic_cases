# 业务高峰期因死元组膨胀引发全表扫描，导致数据库CPU持续高负载

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `B1-RC-06_EP-CPU_L2` |
| 生成模式 | direct |
| 根因 | B1-RC-06 — autovacuum清理速率追不上写入产生死元组速率 |
| 表象入口 | OB-016 — CPU使用率持续超过90% |
| 入口组 | EP-CPU |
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
  - `autovacuum_vacuum_cost_limit` = `200`
  - `autovacuum_max_workers` = `3`
  - `shared_buffers` = `32GB`
  - `work_mem` = `64MB`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| B1-RC-06 | RC | autovacuum清理速率追不上写入产生死元组速率 | root_cause |
| OB-007 | OB | 死元组比例超过阈值 | intermediate |
| OB-001 | OB | 全表扫描（Seq Scan） | intermediate |
| OB-016 | OB | CPU使用率持续超过90% | surface |

### 因果边

- **B1-RC-06** → **OB-007**: 业务高峰期对核心表进行大批量UPDATE/DELETE操作，产生了大量死元组。由于autovacuum的清理速度（受限于autovacuum_vacuum_cost_limit和autovacuum_max_workers）远低于死元组的产生速度，导致死元组在表中快速累积，比例远超autovacuum触发阈值（默认为20%）。
- **OB-007** → **OB-001**: 表中死元组比例过高，导致优化器基于统计信息计算出的行数估计严重失真。对于需要扫描大部分数据的查询，优化器会认为顺序扫描（Seq Scan）的成本远低于使用索引扫描（因为索引扫描需要回表，而回表会访问大量无效的死元组页面），从而选择了全表扫描的执行计划。
- **OB-001** → **OB-016**: 大量并发查询因死元组问题而被迫采用全表扫描（Seq Scan）的执行计划。全表扫描需要顺序读取表中的所有数据页（包括大量无效的死元组页），并在内存中进行过滤和计算，这是一个CPU密集型的操作。当大量此类查询并发执行时，CPU资源被迅速耗尽，导致系统整体CPU使用率持续超过90%。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发CPU使用率告警，显示数据库主节点CPU使用率持续超过95%，持续时间超过15分钟。通过gsql连接数据库，执行`top`命令确认数据库进程`gaussdb`占用CPU资源极高。

**观察到的现象**: OB-016

### 排查过程 [T+5m]

首先排查当前活跃会话，分析高CPU消耗的源头。然后检查表膨胀情况，确认是否存在死元组堆积。

**观察到的现象**: OB-007, OB-001, OB-018

**执行的命令**:

```sql
gsql -d postgres -c "SELECT pid, query, state, wait_event_type, wait_event FROM dbe_perf.session WHERE state='active' ORDER BY query_start;"
```

```sql
gsql -d postgres -c "SELECT schemaname, relname, n_live_tup, n_dead_tup, round(n_dead_tup::numeric/(n_live_tup+n_dead_tup), 4) as dead_ratio FROM pg_stat_user_tables WHERE n_live_tup > 0 ORDER BY dead_ratio DESC LIMIT 10;"
```

```sql
gsql -d postgres -c "SELECT query, calls, total_time, mean_time, rows FROM dbe_perf.statement_history WHERE query LIKE '%SELECT%' ORDER BY total_time DESC LIMIT 5;"
```

```sql
gsql -d postgres -c "EXPLAIN (ANALYZE, BUFFERS) SELECT * FROM user_orders WHERE create_time > '2023-10-01';"
```

**关键发现**: 1. `pg_stat_user_tables`显示核心业务表`user_orders`的死元组比例(`dead_ratio`)高达65%，远超20%的autovacuum触发阈值。2. `statement_history`和`EXPLAIN`分析显示，大量针对`user_orders`表的查询执行计划为`Seq Scan`，且扫描行数巨大。3. `session`视图显示大量`active`状态的查询正在执行。

**考虑的假设**: C1-RC-01, B1-RC-01
**排除的假设**: C1-RC-01: 高并发全表扫描是现象，不是根本原因。B1-RC-01: 表上存在必要的索引，但执行计划未使用，原因是死元组过多导致优化器误判。

### 根因确认 [T+20m]

深入分析autovacuum工作状态和表更新历史，确认死元组产生与清理的速率失衡。

**确认根因**: B1-RC-06
**证据**: 1. 查询`pg_stat_user_tables`发现`user_orders`表的`n_tup_upd`和`n_tup_del`在最近一小时激增，表明有批量更新/删除作业。2. 查询`pg_stat_activity`发现autovacuum worker进程正在清理该表，但速度缓慢。3. 计算得出：过去1小时产生的死元组约500万，而autovacuum仅清理了约50万。清理速率（受限于`autovacuum_vacuum_cost_limit=200`和`autovacuum_max_workers=3`）远低于业务写入产生死元组的速率，导致堆积。

### 修复措施

临时缓解CPU压力并加速清理死元组，长期优化autovacuum配置。

**修复操作**:

- 1. 业务低峰期，对`user_orders`表执行手动VACUUM FULL以快速回收空间并消除死元组：`gsql -d postgres -c "VACUUM FULL VERBOSE ANALYZE user_orders;"`。
- 2. 临时调高`autovacuum_vacuum_cost_limit`（例如至1000）并增加`autovacuum_max_workers`（例如至5），以加速清理其他表的死元组：`gsql -d postgres -c "ALTER SYSTEM SET autovacuum_vacuum_cost_limit TO 1000; ALTER SYSTEM SET autovacuum_max_workers TO 5; SELECT pg_reload_conf();"`。
- 3. 建议业务方将大批量更新/删除操作拆分为小批次，并在操作后适时执行`COMMIT`，减少单事务产生的死元组量。
- 4. 长期监控核心表的死元组比例，并基于业务负载特点优化`autovacuum_vacuum_scale_factor`和`autovacuum_vacuum_threshold`参数。
