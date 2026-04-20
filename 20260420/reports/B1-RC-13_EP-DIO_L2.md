# 绑定变量偏斜引发计划缓存失效，导致大量低效扫描推高磁盘I/O

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `B1-RC-13_EP-DIO_L2` |
| 生成模式 | direct |
| 根因 | B1-RC-13 — 绑定变量偏斜（bind peeking） |
| 表象入口 | OB-028 — 磁盘I/O等待率高（await持续高） |
| 入口组 | EP-DIO |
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
  - `plan_cache_mode` = `auto`
  - `enable_auto_analyze` = `on`
  - `autovacuum` = `on`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| B1-RC-13 | RC | 绑定变量偏斜（bind peeking） | root_cause |
| OB-001 | OB | 全表扫描（Seq Scan） | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | intermediate |
| OB-028 | OB | 磁盘I/O等待率高（await持续高） | surface |

### 因果边

- **B1-RC-13** → **OB-001**: 绑定变量偏斜导致优化器基于首次绑定的参数值（如高选择性值）生成了索引扫描计划，并被缓存。当后续传入低选择性参数值时，缓存的计划仍使用索引扫描，但由于返回大量数据行，实际执行效率远低于全表扫描，等价于执行了低效的索引扫描（其I/O开销与全表扫描相当甚至更高）。
- **OB-001** → **OB-004**: 大量低效的索引扫描（等效于全表扫描）导致需要从磁盘读取大量数据页，单条SQL的执行时间从毫秒级骤增至秒级，表现为查询响应时间异常升高。
- **OB-004** → **OB-028**: 大量并发查询因响应时间升高而长时间运行，持续产生大量物理I/O请求，导致磁盘队列深度增加，I/O等待时间（await）持续处于高位。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发磁盘I/O等待率（await）持续超过50ms的告警，对应主库数据盘。同时，业务侧反馈多个核心查询接口响应时间显著变慢。

**观察到的现象**: OB-028

### 排查过程 [T+10m]

登录主库，首先使用 iostat 确认磁盘 await 指标持续高位。然后连接到数据库，检查当前活跃会话和慢查询。

**观察到的现象**: OB-004, OB-005

**执行的命令**:

```sql
iostat -x 1
```

```sql
gsql -d postgres -c "SELECT pid, query_start, state, query FROM pg_stat_activity WHERE state='active' AND backend_type='client backend' ORDER BY query_start;"
```

```sql
gsql -d postgres -c "SELECT query, calls, total_time, rows, shared_blks_hit, shared_blks_read FROM dbe_perf.statement_history WHERE dbname='prod_db' AND total_time > 1000 ORDER BY total_time DESC LIMIT 10;"
```

**关键发现**: iostat显示数据盘await高达80ms。pg_stat_activity显示大量活跃查询执行时间超过5秒，查询模式相似，均涉及同一张大表（orders）的条件过滤。statement_history显示这些查询的调用次数（calls）高，但平均每次返回行数（rows）差异巨大，且 shared_blks_read（物理读）值异常高。

**考虑的假设**: B1-RC-01, B1-RC-06
**排除的假设**: B1-RC-01（缺少必要索引）：检查表结构发现过滤字段存在索引。, B1-RC-06（autovacuum清理慢）：检查表 pg_stat_user_tables，未发现异常高的死元组比例。

### 根因确认 [T+30m]

针对高物理读的查询，获取其执行计划。发现计划使用了索引扫描，但根据查询条件中的参数值（从应用日志获取），该值的选择性极低（应返回表中80%的数据）。手动使用该参数值执行查询并获取计划，优化器实际推荐的是全表扫描。这表明计划缓存中的计划可能是在参数选择性高时生成的。进一步检查计划缓存和绑定变量。

**执行的命令**:

```sql
gsql -d prod_db -c "EXPLAIN (ANALYZE, BUFFERS) SELECT * FROM orders WHERE status = ?;" -- 使用高选择性参数值
```

```sql
gsql -d prod_db -c "EXPLAIN (ANALYZE, BUFFERS) SELECT * FROM orders WHERE status = ?;" -- 使用低选择性参数值
```

```sql
gsql -d prod_db -c "SELECT query, planid, query_plan FROM dbe_perf.plan_cache WHERE query LIKE '%orders%status%';"
```

```sql
gsql -d prod_db -c "SELECT schemaname, tablename, attname, n_distinct FROM pg_stats WHERE tablename='orders' AND attname='status';"
```

**确认根因**: B1-RC-13
**证据**: 1. 使用高选择性参数值（如'PAID'）生成的计划是高效的索引扫描，且该计划被缓存（plan_cache中存在）。2. 使用低选择性参数值（如'PENDING'）时，执行计划显示仍使用了相同的缓存计划（索引扫描），但实际执行产生了巨大的物理读（shared_blks_read），效率极低。3. 如果清空计划缓存或使用强制重新规划，低选择性参数值会生成全表扫描计划，执行时间反而更短。4. pg_stats显示status列数据分布极不均衡，符合绑定变量偏斜的场景。

### 修复措施

解决绑定变量偏斜导致的计划缓存问题。

**修复操作**:

- 短期：在应用侧对该查询使用Hint（如 `/*+ tablescan(orders) */`）强制低选择性查询走全表扫描，或拆分SQL为两条使用不同绑定变量的语句。
- 长期：评估并调整数据库参数 `plan_cache_mode`。对于该特定查询，可以考虑设置为 `force_custom_plan` 以禁用计划缓存，或使用 `pg_create_plan_guide`（如果版本支持）为不同参数范围绑定不同计划。
- 清理当前有问题的缓存计划：`gsql -d prod_db -c 'SELECT pg_plan_cache_invalidate();'`
