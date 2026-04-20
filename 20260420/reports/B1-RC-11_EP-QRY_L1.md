# 统计信息采样偏差导致关键查询计划突变，响应时间从毫秒级恶化至分钟级

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `B1-RC-11_EP-QRY_L1` |
| 生成模式 | direct |
| 根因 | B1-RC-11 — 统计信息采样偏差致数据分布判断失真 |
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
  - `default_statistics_target` = `100`
  - `autovacuum` = `on`
  - `autovacuum_analyze_threshold` = `50`
  - `autovacuum_analyze_scale_factor` = `0.1`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| B1-RC-11 | RC | 统计信息采样偏差致数据分布判断失真 | root_cause |
| OB-003 | OB | 执行计划发生突变 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | surface |

### 因果边

- **B1-RC-11** → **OB-003**: 由于统计信息采样率不足或数据分布不均，导致优化器对`user_id`列的选择性估计严重失真（从实际的1%误判为50%），错误地选择了全表扫描而非高效的索引扫描。
- **OB-003** → **OB-004**: 错误的执行计划（Seq Scan）导致需要扫描数千万行数据，而原本的索引扫描仅需访问数万行。查询执行时间从毫秒级骤升至分钟级，引发应用超时和用户投诉。

## 诊断过程

### 告警触发 [T+0m]

DBA收到应用告警，核心业务中一个根据`user_id`查询用户详情的接口出现大面积超时。该接口平时响应时间稳定在10ms以内，当前超过90%的请求耗时超过30秒，部分达到60秒并触发应用超时。

**观察到的现象**: OB-004

### 排查过程 [T+5m]

DBA登录主库，使用gsql连接数据库，首先检查当前正在运行的慢查询。发现大量相同模式的查询处于活跃状态，执行时间已超过30秒。通过`EXPLAIN (ANALYZE, BUFFERS)`分析其中一个查询的执行计划，发现优化器选择了对`user_info`大表（约5000万行）进行全表扫描（Seq Scan），而该表在`user_id`列上存在B-tree索引。

**观察到的现象**: OB-003, OB-004

**执行的命令**:

```sql
gsql -d mydb -p 5432 -c "SELECT pid, query, state, now() - query_start AS duration FROM pg_stat_activity WHERE query LIKE '%SELECT * FROM user_info WHERE user_id = %' AND state = 'active';"
```

```sql
gsql -d mydb -p 5432 -c "EXPLAIN (ANALYZE, BUFFERS) SELECT * FROM user_info WHERE user_id = 123456789;"
```

**关键发现**: 执行计划显示为`Seq Scan on user_info`，预估行数（rows）约为2500万（即表总行数的一半），与实际返回的1行数据严重不符。而历史正常的执行计划应为`Index Scan using idx_user_id on user_info`。

**考虑的假设**: B1-RC-01, B1-RC-02, B1-RC-11
**排除的假设**: B1-RC-01 (缺少必要索引)：检查确认`idx_user_id`索引存在且状态正常，排除此原因。, B1-RC-02 (autoanalyze未执行)：检查`pg_stat_all_tables`，发现`user_info`表的`last_analyze`时间就在几小时前，autoanalyze工作正常，排除此原因。

### 根因确认 [T+25m]

怀疑是统计信息不准确导致优化器误判。进一步检查`user_info`表在`user_id`列上的数据分布和统计信息详情。发现该列数据分布极度倾斜，大部分`user_id`值集中在早期导入的批次，新增的`user_id`值（如投诉查询中的值）是近期高频插入的，但只占总行数的约1%。然而，统计信息显示该列的不同值数量（n_distinct）和直方图边界未能准确反映这种新出现的密集值。

**确认根因**: B1-RC-11
**证据**: 1. 查询`pg_stats`视图：`SELECT attname, n_distinct, most_common_vals, most_common_freqs FROM pg_stats WHERE tablename = 'user_info' AND attname = 'user_id';` 发现`most_common_vals`中未包含近期高频插入的`user_id`值段。
2. 手动计算选择性：`SELECT COUNT(*) FROM user_info WHERE user_id = 123456789;` 返回约5万行，实际选择性为0.1%。`SELECT COUNT(*) FROM user_info;` 返回5000万行。优化器基于陈旧的统计信息，估计`user_id=123456789`会匹配50%的行（2500万），因此错误地放弃了索引扫描。根本原因是默认的`default_statistics_target`（100）和采样方法，未能捕捉到数据插入模式变化后新形成的密集值分布。

### 修复措施

针对该表立即更新统计信息，并考虑调整统计信息采集策略。

**修复操作**:

- 使用`ANALYZE VERBOSE user_info;`命令，以更高的采样率（默认配置）立即收集该表的统计信息。
- 收集后再次检查`pg_stats`，确认新的`most_common_vals`已包含近期高频`user_id`值。
- 重新执行问题查询，执行计划恢复为`Index Scan`，响应时间恢复至毫秒级。
- 长期措施：对于数据插入模式已知会发生变化且对查询性能关键的表，考虑定期在业务低峰期对该表执行`ANALYZE`，或对特定列设置更高的`STATISTICS`值：`ALTER TABLE user_info ALTER COLUMN user_id SET STATISTICS 500;`
