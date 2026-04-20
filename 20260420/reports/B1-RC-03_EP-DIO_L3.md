# 因autovacuum配置不当导致统计信息滞后与表膨胀，引发全表扫描风暴及磁盘I/O饱和

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `B1-RC-03_EP-DIO_L3` |
| 生成模式 | direct |
| 根因 | B1-RC-03 — autovacuum被禁用或配置不当 |
| 表象入口 | OB-028 — 磁盘I/O等待率高（await持续高） |
| 入口组 | EP-DIO |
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
  - `max_connections` = `500`
  - `shared_buffers` = `16GB`
  - `work_mem` = `64MB`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| B1-RC-03 | RC | autovacuum被禁用或配置不当 | root_cause |
| OB-006 | OB | 统计信息严重滞后 | intermediate |
| OB-001 | OB | 全表扫描（Seq Scan） | intermediate |
| OB-007 | OB | 死元组比例超过阈值 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | intermediate |
| OB-028 | OB | 磁盘I/O等待率高（await持续高） | surface |

### 因果边

- **B1-RC-03** → **OB-006**: autovacuum进程负责自动执行ANALYZE以更新统计信息。当autovacuum被禁用或配置不当（如autovacuum_naptime过长、autovacuum_analyze_threshold过高）时，ANALYZE操作无法及时触发，导致表的统计信息严重滞后于实际数据分布。
- **B1-RC-03** → **OB-007**: autovacuum进程负责清理UPDATE/DELETE操作产生的死元组。当autovacuum被禁用或配置不当（如autovacuum_vacuum_cost_delay过高、autovacuum_max_workers过少）时，清理速度跟不上死元组的产生速度，导致死元组比例持续累积并超过阈值。
- **OB-006** → **OB-001**: 优化器依赖准确的统计信息（如行数、数据分布）来生成高效的执行计划。当统计信息严重滞后时，优化器可能误判索引扫描的成本，错误地选择全表扫描作为执行计划。
- **OB-007** → **OB-001**: 高比例的死元组增加了表的物理大小，使得即使使用索引扫描也需要读取更多的数据页。这进一步推高了索引扫描的预估成本，使得优化器更倾向于选择（错误的）全表扫描。
- **OB-001** → **OB-004**: 全表扫描需要顺序读取表中的所有数据页，当表数据量巨大时，会产生大量的物理I/O操作。相比于高效的索引扫描，全表扫描的执行时间显著增加，导致查询响应时间异常升高。
- **OB-004** → **OB-028**: 大量并发执行的、响应时间异常升高的全表扫描查询，持续向磁盘子系统发起高强度的顺序读I/O请求。当I/O请求速率超过磁盘的处理能力时，I/O队列开始堆积，导致每个I/O请求的平均等待时间（await）持续升高。

## 误导假设

### 假设 1: B1-RC-01 — 缺少必要索引

- 支持该假设的 OB: OB-001, OB-004
- 排除证据: DBA通过gsql连接到数据库，使用`\d+`命令检查了响应慢的核心业务表，发现表上已存在与WHERE条件匹配的B-tree索引。进一步使用`EXPLAIN (ANALYZE, BUFFERS)`分析慢查询，发现执行计划中确实显示了索引的存在，但优化器仍然选择了'Seq Scan'。这表明索引本身是存在的，问题在于优化器没有选择它，从而排除了'缺少必要索引'的假设。

## 诊断过程

### 告警触发 [T+0m]

监控平台触发告警，显示数据库主节点磁盘I/O等待时间（await）持续超过100ms，且磁盘使用率（util%）接近100%。同时，业务侧反馈多个核心查询接口响应时间从平时的毫秒级飙升到数秒甚至数十秒。

**观察到的现象**: OB-028, OB-004

### 排查过程 [T+10m]

DBA首先登录主节点，使用`iostat -x 1`确认磁盘await指标异常。随后通过gsql连接数据库，查询`dbe_perf.session_stat_activity`视图，发现大量状态为'active'的查询，其执行时间远超正常范围。选取其中一个慢查询进行深入分析。

**观察到的现象**: OB-018, OB-005, OB-001

**执行的命令**:

```sql
iostat -x 1
```

```sql
gsql -d postgres -c "SELECT datname, usename, query, state, to_char(now() - query_start, 'HH24:MI:SS') as duration FROM dbe_perf.session_stat_activity WHERE state = 'active' ORDER BY duration DESC LIMIT 10;"
```

**关键发现**: 发现大量长时间运行的查询，其执行计划（通过后续EXPLAIN分析）均显示为对某几张核心业务表的全表扫描（Seq Scan）。

**考虑的假设**: B1-RC-01
**排除的假设**: B1-RC-01 (缺少必要索引)：检查表结构后发现相关索引已存在，但优化器未使用。

### 根因确认 [T+30m]

DBA怀疑是统计信息或表膨胀问题导致优化器误判。首先检查表的统计信息和膨胀情况。然后检查autovacuum相关配置和运行状态。

**确认根因**: B1-RC-03
**证据**: 1. 执行`SELECT schemaname, relname, n_live_tup, n_dead_tup, round(n_dead_tup::numeric/(n_live_tup+n_dead_tup), 4) as dead_ratio, last_autovacuum, last_autoanalyze FROM pg_stat_user_tables WHERE relname IN ('core_table1', 'core_table2');` 发现核心表的死元组比例(dead_ratio)超过40%，且`last_autoanalyze`时间在24小时之前。
2. 执行`SHOW autovacuum;` 返回`on`。
3. 执行`SHOW autovacuum_analyze_threshold; SHOW autovacuum_analyze_scale_factor; SHOW autovacuum_vacuum_scale_factor; SHOW autovacuum_vacuum_cost_delay;` 发现`autovacuum_vacuum_cost_delay`被设置为`100ms`（默认应为20ms），且`autovacuum_analyze_threshold`被设置为`10000`（过高）。
4. 查询`dbe_perf.autovacuum`视图，发现几乎没有正在运行的autovacuum worker。综合证据表明，由于autovacuum成本延迟配置过高且分析阈值设置不当，导致autovacuum进程既不及时清理死元组（造成表膨胀），也不及时更新统计信息，最终引发优化器选择全表扫描。

### 修复措施

临时缓解与根本解决。

**修复操作**:

- 1. 临时措施：在业务低峰期，对核心业务表手动执行`ANALYZE VERBOSE core_table1, core_table2;` 以立即更新统计信息。同时，对死元组比例极高的表执行`VACUUM (VERBOSE, ANALYZE) core_table1;`。
2. 根本解决：通过gsql动态调整参数（需评估影响）：`ALTER SYSTEM SET autovacuum_vacuum_cost_delay = '20ms'; ALTER SYSTEM SET autovacuum_analyze_threshold = '500';`。然后执行`SELECT pg_reload_conf();` 使配置生效。
3. 长期规划：建议将`autovacuum_analyze_threshold`和`autovacuum_vacuum_scale_factor`根据表大小进行更精细化的表级别设置，并加强对此类配置的变更审核与监控。
