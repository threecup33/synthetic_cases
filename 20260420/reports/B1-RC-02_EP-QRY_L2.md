# 因autoanalyze阈值过高导致统计信息滞后，引发核心交易查询性能突降

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `B1-RC-02_EP-QRY_L2` |
| 生成模式 | direct |
| 根因 | B1-RC-02 — autoanalyze被禁用或阈值过高致analyze长期未执行 |
| 表象入口 | OB-004 — 查询响应时间异常升高 |
| 入口组 | EP-QRY |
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
  - `autovacuum_analyze_threshold` = `1000000`
  - `autovacuum_analyze_scale_factor` = `0.2`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| B1-RC-02 | RC | autoanalyze被禁用或阈值过高致analyze长期未执行 | root_cause |
| OB-006 | OB | 统计信息严重滞后 | intermediate |
| OB-003 | OB | 执行计划发生突变 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | surface |

### 因果边

- **B1-RC-02** → **OB-006**: 由于autoanalyze被禁用，或者其触发阈值（如autovacuum_analyze_threshold）设置过高，导致表的统计信息在数据发生大量变更后无法被自动更新，统计信息严重滞后于实际数据分布。
- **OB-006** → **OB-003**: 优化器基于过时、不准确的统计信息（如行数、数据分布）进行代价估算，导致其选择了错误的执行计划，例如本应使用索引扫描的查询错误地选择了全表扫描，或者连接顺序、连接方式发生突变。
- **OB-003** → **OB-004**: 错误的执行计划（如全表扫描替代索引扫描）导致查询需要扫描和处理的数据量远大于预期，消耗大量CPU和I/O资源，最终表现为查询响应时间异常升高，甚至超时。

## 诊断过程

### 告警触发 [T+0m]

DBA收到应用告警，核心交易系统的多个关键查询响应时间从平时的毫秒级突增至数十秒，部分查询触发应用侧超时，用户投诉交易缓慢。通过gsql连接到数据库，在dbe_perf.statement_history中确认了相关SQL的执行时间异常升高。

**观察到的现象**: OB-004

### 排查过程 [T+15m]

首先检查是否存在资源瓶颈。使用top命令查看数据库节点CPU和I/O使用率，均在正常范围内，排除OB-016和OB-028。接着，针对响应时间变慢的SQL，使用gsql的EXPLAIN ANALYZE命令分析其当前执行计划，并与历史正常时期的计划（如有记录）进行对比。发现关键交易表`t_order`上的一个查询，执行计划从之前的`Index Scan using idx_order_user on t_order`变成了`Seq Scan on t_order`。

**观察到的现象**: OB-003

**执行的命令**:

```sql
gsql -d postgres -c "SELECT query, total_time FROM dbe_perf.statement_history WHERE query LIKE '%t_order%' ORDER BY start_time DESC LIMIT 10;"
```

```sql
gsql -d postgres -c "EXPLAIN ANALYZE SELECT * FROM t_order WHERE user_id = 12345 AND status = 'PAID';"
```

**关键发现**: 1. 系统资源（CPU, I/O）无瓶颈。2. 关键查询的执行计划确实从索引扫描变成了全表扫描（OB-003）。

**考虑的假设**: B1-RC-01, B1-RC-02
**排除的假设**: B1-RC-01：检查`t_order`表，`user_id`和`status`字段上的复合索引`idx_order_user`确实存在，且未被失效或删除，因此‘缺少必要索引’的假设不成立。

### 根因确认 [T+30m]

执行计划突变通常与统计信息有关。检查`t_order`表的统计信息。发现该表在最近一次批量数据迁移后，数据量从10万行激增至150万行，但`last_analyze`时间远在数据迁移之前。进一步检查数据库的autoanalyze相关配置。

**确认根因**: B1-RC-02
**证据**: 1. 查询`pg_stat_all_tables`：`SELECT schemaname, relname, n_tup_ins, n_tup_upd, n_tup_del, n_live_tup, last_analyze FROM pg_stat_all_tables WHERE relname = 't_order';` 结果显示`last_analyze`为7天前，`n_live_tup`为150万，自上次analyze后的`n_tup_ins`、`n_tup_upd`等变更总数已超过100万。
2. 查询autoanalyze配置：`gsql -d postgres -c "SHOW autovacuum_analyze_threshold; SHOW autovacuum_analyze_scale_factor;"` 结果显示`autovacuum_analyze_threshold`为1000000，`autovacuum_analyze_scale_factor`为0.2。触发analyze的阈值为 `1000000 + 0.2 * 1500000 = 1300000`。虽然变更总数超过100万，但未达到130万的触发阈值，因此autoanalyze未被触发，统计信息严重滞后（OB-006）。过时的统计信息误导优化器，选择了低效的全表扫描计划。

### 修复措施

立即手动更新统计信息以快速恢复业务，并调整长期配置以防止复发。

**修复操作**:

- 1. 对关键表执行手动ANALYZE：`gsql -d postgres -c "ANALYZE VERBOSE t_order;"`
- 2. 验证执行计划：手动ANALYZE后，原查询的执行计划恢复为索引扫描，响应时间恢复正常。
- 3. 调整autoanalyze阈值：根据业务数据增长模式，将`autovacuum_analyze_threshold`从1000000调整为100000，以更敏感地触发统计信息更新。`gsql -d postgres -c "ALTER SYSTEM SET autovacuum_analyze_threshold TO 100000;"` 并执行`gs_ctl reload`使配置生效。
- 4. 建议对核心表在业务低峰期建立定期的统计信息收集作业。
