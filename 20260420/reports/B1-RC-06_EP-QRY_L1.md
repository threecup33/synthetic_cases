# 核心业务表死元组堆积导致查询性能急剧下降

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `B1-RC-06_EP-QRY_L1` |
| 生成模式 | direct |
| 根因 | B1-RC-06 — autovacuum清理速率追不上写入产生死元组速率 |
| 表象入口 | OB-004 — 查询响应时间异常升高 |
| 入口组 | EP-QRY |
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
  - `autovacuum_vacuum_cost_limit` = `200`
  - `autovacuum_vacuum_cost_delay` = `20ms`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| B1-RC-06 | RC | autovacuum清理速率追不上写入产生死元组速率 | root_cause |
| OB-007 | OB | 死元组比例超过阈值 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | surface |

### 因果边

- **B1-RC-06** → **OB-007**: 业务高峰期对核心表进行大批量UPDATE/DELETE操作，产生了大量死元组。由于autovacuum的清理速度（受autovacuum_vacuum_cost_limit和autovacuum_vacuum_cost_delay限制）远低于死元组的产生速度，导致表上的死元组比例持续快速上升，远超设定的vacuum阈值。
- **OB-007** → **OB-004**: 表上堆积的大量死元组导致查询（即使是索引扫描）需要扫描更多的物理数据页来定位有效数据，增加了I/O开销。同时，由于表膨胀，shared_buffers中有效数据的缓存命中率下降，进一步加剧了查询延迟。

## 诊断过程

### 告警触发 [T+0m]

业务监控系统告警，核心交易系统的多个关键查询响应时间从平时的几十毫秒飙升至数秒，应用出现大量超时，用户投诉激增。通过gsql连接到数据库，在dbe_perf.statement_history中确认相关SQL的执行时间确实异常升高。

**观察到的现象**: OB-004

### 排查过程 [T+10m]

初步排查，怀疑是执行计划突变或锁等待。首先检查锁信息和慢SQL执行计划。

**执行的命令**:

```sql
gsql -d postgres -c "SELECT pid, locktype, relation::regclass, mode, granted FROM pg_locks WHERE NOT granted;"
```

```sql
gsql -d postgres -c "SELECT query, query_plan FROM dbe_perf.statement_history WHERE query LIKE '%核心表名%' ORDER BY start_time DESC LIMIT 5;"
```

**关键发现**: 未发现未授权的锁等待（OB-010）。查询执行计划未发生突变（排除OB-003），依然是正常的索引扫描。但注意到查询的物理读（shared_blks_read）指标异常高。

**考虑的假设**: B1-RC-01, B1-RC-03, B1-RC-06
**排除的假设**: B1-RC-01（索引存在且计划使用索引），B1-RC-03（autovacuum进程在运行）

### 根因确认 [T+25m]

怀疑表膨胀导致I/O增加。检查核心表的死元组和膨胀情况。

**确认根因**: B1-RC-06
**证据**: 使用pg_stat_user_tables和pg_catalog.pg_class视图计算核心表的死元组比例。发现该表的n_dead_tup高达数百万，n_live_tup约为千万级，死元组比例超过30%，远超autovacuum触发阈值（20%）。进一步查询pg_stat_all_tables，发现该表的last_autovacuum时间就在几分钟前，但autovacuum_count在过去一小时内仅增加了1次，而n_dead_tup的增长曲线非常陡峭。这表明单次autovacuum的清理量（受cost limit限制）远不足以应对业务高峰期的死元组产生速度，导致死元组持续堆积，表持续膨胀。

### 修复措施

临时调高autovacuum清理速度，并对核心表进行手动VACUUM以快速回收空间。长期优化业务逻辑，将大批量更新拆分为小批次。

**修复操作**:

- gsql -d postgres -c "ALTER TABLE 核心表名 SET (autovacuum_vacuum_cost_limit = 1000);"
- gsql -d postgres -c "VACUUM (VERBOSE, ANALYZE) 核心表名;"
- 监控死元组比例和查询性能，确认恢复正常后，与开发团队评审批量更新逻辑。
