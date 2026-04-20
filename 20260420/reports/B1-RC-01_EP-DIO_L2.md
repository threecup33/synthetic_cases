# 高频查询缺少索引导致全表扫描，引发磁盘I/O饱和告警

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `B1-RC-01_EP-DIO_L2` |
| 生成模式 | direct |
| 根因 | B1-RC-01 — 缺少必要索引 |
| 表象入口 | OB-028 — 磁盘I/O等待率高（await持续高） |
| 入口组 | EP-DIO |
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
  - `work_mem` = `64MB`
  - `shared_buffers` = `16GB`
  - `max_connections` = `1000`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| B1-RC-01 | RC | 缺少必要索引 | root_cause |
| OB-001 | OB | 全表扫描（Seq Scan） | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | intermediate |
| OB-028 | OB | 磁盘I/O等待率高（await持续高） | surface |

### 因果边

- **B1-RC-01** → **OB-001**: 由于缺少针对高频查询条件的索引，优化器无法生成高效的索引扫描计划，只能选择全表扫描（Seq Scan）来访问数据。
- **OB-001** → **OB-004**: 全表扫描需要顺序读取表中的所有数据页，当表数据量较大时，I/O操作量巨大，导致查询执行时间显著增加，表现为查询响应时间异常升高。
- **OB-004** → **OB-028**: 大量并发执行的慢查询（全表扫描）持续产生高强度的磁盘读取请求，超过了存储子系统的处理能力，导致I/O请求在队列中等待时间变长，表现为磁盘I/O等待率（await）持续高位。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发磁盘I/O等待率（await）持续超过50ms的告警，告警持续15分钟未恢复。登录主机使用 `iostat -x 1` 观察，发现数据盘（/dev/sdb）的await指标持续在80-120ms高位，%util接近100%。

**观察到的现象**: OB-028

### 排查过程 [T+10m]

首先排查数据库内部活跃会话和慢查询。使用gsql连接主库，查询当前活跃会话和其执行计划。

**观察到的现象**: OB-004, OB-005

**执行的命令**:

```sql
gsql -d postgres -c "SELECT pid, query_start, state, query FROM pg_stat_activity WHERE state='active' AND backend_type='client backend' ORDER BY query_start;"
```

```sql
gsql -d postgres -c "SELECT pg_sleep(1);" -- 用于获取慢查询语句
```

```sql
gsql -d postgres -c "EXPLAIN (ANALYZE, BUFFERS) SELECT * FROM order_detail WHERE user_id = 12345 AND create_date > '2024-01-01';" -- 针对一个频繁出现的慢查询模式
```

**关键发现**: 发现大量活跃会话在执行相似的查询，状态为‘active’，且已运行较长时间。对其中一个典型查询执行EXPLAIN ANALYZE，发现其执行计划为‘Seq Scan on order_detail’，且实际行数（rows）与计划行数（plan rows）相差不大，但执行时间长达数秒，Buffers显示 shared hit 很少，read 很多。

**考虑的假设**: C4-RC-01, C4-RC-02, B1-RC-01
**排除的假设**: C4-RC-01 (随机读负载突增)：检查近期业务变更，无新增大量随机读场景。通过 `dbe_perf.statement` 视图分析SQL模式，未发现新的点查询激增。, C4-RC-02 (checkpoint致I/O突发)：检查 `pg_stat_bgwriter`，checkpoints_timed和checkpoints_req无异常突增，且告警为持续性而非周期性，排除checkpoint影响。

### 根因确认 [T+25m]

深入分析慢查询表结构及索引情况。确认全表扫描的根源。

**确认根因**: B1-RC-01
**证据**: 1. 查询 `order_detail` 表索引：`\d+ order_detail` 显示该表仅有主键索引（在order_id上）。
2. 分析慢查询WHERE条件：高频查询条件为 `user_id` 和 `create_date`。
3. 验证执行计划选择：使用gsql强制关闭Seq Scan (`SET enable_seqscan=off;`) 后再次EXPLAIN，优化器提示“无法生成可行的执行计划”，这直接证明了缺少支持 `user_id` 和 `create_date` 条件的索引是导致全表扫描的唯一原因。
4. 关联影响：统计 `dbe_perf.statement` 中涉及该表且执行时间Top 10的语句，均使用了 `user_id` 或 `create_date` 条件，且总执行次数和总耗时在告警时段内急剧上升。

### 修复措施

为高频查询条件创建复合索引，并观察系统指标变化。

**修复操作**:

- 在业务低峰期，使用gsql执行：`CREATE INDEX CONCURRENTLY idx_order_detail_user_date ON order_detail(user_id, create_date);`
- 索引创建完成后，收集该表统计信息：`ANALYZE order_detail;`
- 观察监控：磁盘await指标在索引创建后10分钟内逐渐下降至正常水平（<10ms）。
- 验证：抽样执行原有慢查询，EXPLAIN ANALYZE显示执行计划变为‘Index Scan using idx_order_detail_user_date’，执行时间从秒级降至毫秒级。
