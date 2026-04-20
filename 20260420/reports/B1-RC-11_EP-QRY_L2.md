# 统计信息采样偏差导致关键业务查询从索引扫描突变为全表扫描

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `B1-RC-11_EP-QRY_L2` |
| 生成模式 | direct |
| 根因 | B1-RC-11 — 统计信息采样偏差致数据分布判断失真 |
| 表象入口 | OB-004 — 查询响应时间异常升高 |
| 入口组 | EP-QRY |
| 复杂度等级 | L2 (score=5) |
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
  - `default_statistics_target` = `100`
  - `maintenance_work_mem` = `1GB`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| B1-RC-11 | RC | 统计信息采样偏差致数据分布判断失真 | root_cause |
| OB-003 | OB | 执行计划发生突变 | intermediate |
| OB-001 | OB | 全表扫描（Seq Scan） | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | surface |

### 因果边

- **B1-RC-11** → **OB-003**: 由于统计信息采样率不足或数据分布不均，导致优化器对特定列（如状态列）的选择性估计严重偏低，误判为高选择性，从而选择了错误的执行计划，例如从高效的索引扫描切换为低效的全表扫描。
- **OB-003** → **OB-001**: 错误的执行计划决策导致优化器放弃了原本高效的索引扫描路径，转而选择对整张大表进行顺序扫描，以获取满足查询条件的数据。
- **OB-001** → **OB-004**: 对大表进行全表扫描需要读取大量数据页，产生极高的物理I/O和CPU开销，导致单个查询的响应时间从毫秒级骤增至分钟级，引发应用超时和用户投诉。

## 诊断过程

### 告警触发 [T+0m]

收到业务方投诉，核心交易系统中的订单状态查询接口响应时间从平时的10-50ms飙升至30秒以上，大量请求超时。通过监控系统查看数据库主节点，发现该时段内数据库平均响应时间（avg_query_time）指标异常升高。

**观察到的现象**: OB-004

### 排查过程 [T+5m]

登录主库，使用gsql连接数据库，首先检查当前活跃会话，定位到执行缓慢的SQL语句。发现是`SELECT * FROM orders WHERE status = 'PROCESSING' AND create_time > now() - interval '1 day';` 这条语句执行时间过长。该表`orders`有数千万行数据，且在`status`和`create_time`上建有复合索引。

**观察到的现象**: OB-001, OB-003

**执行的命令**:

```sql
gsql -d mydb -c "SELECT pid, query_start, state, query FROM pg_stat_activity WHERE state = 'active' AND query NOT LIKE '%pg_stat_activity%' ORDER BY query_start;"
```

```sql
gsql -d mydb -c "EXPLAIN (ANALYZE, BUFFERS) SELECT * FROM orders WHERE status = 'PROCESSING' AND create_time > now() - interval '1 day';"
```

**关键发现**: 执行计划显示，优化器选择了对`orders`表进行`Seq Scan`（全表扫描），过滤条件为`Filter: ((status = 'PROCESSING'::text) AND (create_time > (now() - '1 day'::interval)))`。执行时间分析显示，该查询扫描了数千万行，耗时约28秒。而历史执行计划（通过`pg_stat_statements`或历史监控）显示，该查询通常使用`Index Scan`，耗时在20ms以内。

**考虑的假设**: B1-RC-01, B1-RC-02, B1-RC-11
**排除的假设**: B, 1, -, R, C, -, 0, 1, （, 缺, 少, 必, 要, 索, 引, ）, ：, 检, 查, 表, 结, 构, 确, 认, `, (, s, t, a, t, u, s, ,,  , c, r, e, a, t, e, _, t, i, m, e, ), `, 索, 引, 存, 在, 且, 未, 被, 删, 除, 。, 
, B, 1, -, R, C, -, 0, 2, （, a, u, t, o, a, n, a, l, y, z, e, 未, 执, 行, ）, ：, 检, 查, `, p, g, _, s, t, a, t, _, a, l, l, _, t, a, b, l, e, s, `, ，, 发, 现, `, o, r, d, e, r, s, `, 表, 的, `, l, a, s, t, _, a, u, t, o, a, n, a, l, y, z, e, `, 时, 间, 就, 在, 几, 小, 时, 前, ，, a, u, t, o, a, n, a, l, y, z, e, 工, 作, 正, 常, 。

### 根因确认 [T+25m]

怀疑是统计信息不准确导致优化器误判。进一步检查`orders`表的统计信息，特别是`status`列的分布。发现`status`列的值分布极不均匀，'PROCESSING'状态的行数实际占比不到0.1%，但统计信息显示其`n_distinct`值异常，且直方图边界未能准确反映其低频特性。

**确认根因**: B1-RC-11
**证据**: 执行以下命令验证：
1. `SELECT count(*) FROM orders WHERE status = 'PROCESSING';` 返回约5万行。
2. `SELECT count(*) FROM orders;` 返回约8000万行。
3. `SELECT tablename, attname, n_distinct, most_common_vals, most_common_freqs FROM pg_stats WHERE tablename = 'orders' AND attname = 'status';`
结果显示，`n_distinct`估计值严重偏离，且高频值列表`most_common_vals`中未包含'PROCESSING'，导致优化器严重低估了条件`status = 'PROCESSING'`的选择性，误以为会返回大量数据，因此认为全表扫描成本更低，放弃了索引扫描。根本原因是最近一次`ANALYZE`采样时，恰好没有采集到足够多的'PROCESSING'状态样本，导致数据分布判断失真。

### 修复措施

手动收集更准确的统计信息，并考虑调整采样率。

**修复操作**:

- 在业务低峰期，使用增大采样比例的方式手动执行ANALYZE：`gsql -d mydb -c "ANALYZE VERBOSE orders;"`。
- 观察执行计划是否恢复为索引扫描：`gsql -d mydb -c "EXPLAIN SELECT * FROM orders WHERE status = 'PROCESSING' AND create_time > now() - interval '1 day';"`，确认计划已切换回`Index Scan`。
- 考虑对于此类数据分布极不均匀的关键表，适当提高`default_statistics_target`或对该列单独设置`ALTER TABLE orders ALTER COLUMN status SET STATISTICS 500;`，以收集更详细的统计信息。
- 监控修复后查询的响应时间，确认已恢复正常。
