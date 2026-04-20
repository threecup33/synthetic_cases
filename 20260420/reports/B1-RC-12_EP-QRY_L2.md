# Hint失效导致关键查询性能急剧退化

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `B1-RC-12_EP-QRY_L2` |
| 生成模式 | direct |
| 根因 | B1-RC-12 — Hint或Plan guide失效 |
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
  - `enable_hint` = `on`
  - `plan_mode_seed` = `0`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| B1-RC-12 | RC | Hint或Plan guide失效 | root_cause |
| OB-003 | OB | 执行计划发生突变 | intermediate |
| OB-001 | OB | 全表扫描（Seq Scan） | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | surface |

### 因果边

- **B1-RC-12** → **OB-003**: 由于Hint或Plan guide失效，优化器不再遵循预设的执行计划规则，导致为同一SQL语句生成了与预期不同的执行计划。
- **OB-003** → **OB-001**: 新生成的执行计划错误地放弃了原本有效的索引扫描路径，选择了对目标表进行全表扫描，导致数据访问路径效率急剧下降。
- **OB-001** → **OB-004**: 全表扫描需要读取表中的所有数据页，I/O开销巨大，导致查询执行时间从毫秒级增长到分钟级，响应时间显著升高。

## 诊断过程

### 告警触发 [T+0m]

DBA收到应用告警，核心交易系统中的一笔关键对账查询超时，应用日志显示该查询响应时间从平时的约50ms突增至超过30秒，导致前端页面超时。

**观察到的现象**: OB-004

### 排查过程 [T+5m]

DBA登录主库，使用gsql连接数据库，首先在dbe_perf.session_history中定位到该慢查询，并获取其query_id。随后，通过查询dbe_perf.statement_history，对比该查询历史执行计划与当前执行计划。

**观察到的现象**: OB-003, OB-001

**执行的命令**:

```sql
gsql -d postgres -p 5432 -c "SELECT query, start_time, duration FROM dbe_perf.session_history WHERE query LIKE '%reconciliation%' AND duration > 10000 ORDER BY start_time DESC LIMIT 5;"
```

```sql
gsql -d postgres -p 5432 -c "SELECT query_plan FROM dbe_perf.statement_history WHERE queryid = '获取到的query_id' ORDER BY start_time DESC LIMIT 2;"
```

**关键发现**: 发现该查询在约1小时前的执行计划使用了高效的“Index Scan using idx_order_date on t_orders”，而当前执行计划变为了“Seq Scan on t_orders”。表t_orders有数千万行数据，全表扫描代价极高。

**考虑的假设**: B1-RC-01, B1-RC-02, B1-RC-11
**排除的假设**: B1-RC-01（缺少必要索引）：检查确认idx_order_date索引状态正常，未被删除。, B1-RC-02（统计信息滞后）：手动执行`ANALYZE t_orders;`后，执行计划未恢复，排除此原因。, B1-RC-11（统计信息采样偏差）：检查pg_statistic中相关列的直方图分布，未发现明显异常，且ANALYZE后问题依旧。

### 根因确认 [T+25m]

DBA回忆起该查询曾因优化器选错索引而添加过Hint。检查应用代码中该SQL的写法，发现其使用了`/*+ IndexScan(t_orders idx_order_date) */` Hint。为了验证Hint是否生效，DBA在gsql中分别执行带Hint和不带Hint的SQL，并查看执行计划。

**确认根因**: B1-RC-12
**证据**: 执行`EXPLAIN (COSTS OFF) /*+ IndexScan(t_orders idx_order_date) */ SELECT ... FROM t_orders WHERE ...;`，输出计划仍为Seq Scan。而执行不带Hint的相同SQL，计划也是Seq Scan。这表明Hint未起作用。进一步检查数据库参数`enable_hint`为on。最终，通过查询内部表`pg_hint_plan`相关视图（如果安装）或检查日志，发现可能由于近期数据库小版本升级或参数`plan_mode_seed`的变动，导致Hint解析或匹配逻辑出现异常，使得优化器忽略了查询中的Hint，从而生成了低效的全表扫描计划。

### 修复措施

由于是Hint失效问题，临时解决方案是使用更强制的方式引导优化器，长期需排查Hint失效的根本原因。

**修复操作**:

- 临时方案：修改SQL，使用`set enable_seqscan=off;`会话参数，或使用更明确的Plan Guide（如openGauss的`pg_plan_guide`功能，若支持）绑定执行计划，强制走索引扫描。
- 根本解决：在测试环境复现，检查数据库升级日志、`plan_mode_seed`参数变更记录，并考虑提交工单或查阅社区，确认是否为已知的Hint兼容性问题。同时，评估是否可以使用其他优化器引导技术。
