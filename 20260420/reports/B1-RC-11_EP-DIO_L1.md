# 统计信息采样偏差引发全表扫描风暴，导致磁盘I/O饱和

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `B1-RC-11_EP-DIO_L1` |
| 生成模式 | direct |
| 根因 | B1-RC-11 — 统计信息采样偏差致数据分布判断失真 |
| 表象入口 | OB-028 — 磁盘I/O等待率高（await持续高） |
| 入口组 | EP-DIO |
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
  - `work_mem` = `64MB`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| B1-RC-11 | RC | 统计信息采样偏差致数据分布判断失真 | root_cause |
| OB-001 | OB | 全表扫描（Seq Scan） | intermediate |
| OB-028 | OB | 磁盘I/O等待率高（await持续高） | surface |

### 因果边

- **B1-RC-11** → **OB-001**: 由于统计信息采样偏差，优化器严重低估了特定条件（如 `status = 'ACTIVE'`）下的数据行数，误判索引扫描成本高于全表扫描，从而为大量查询生成了全表扫描的执行计划。
- **OB-001** → **OB-028**: 大量并发查询执行全表扫描，需要从磁盘读取大量数据页，导致磁盘I/O请求队列积压，`iostat` 命令显示 `await` 指标持续处于高位，系统整体I/O等待时间显著增加。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发磁盘I/O延迟告警。登录主机后，使用 `iostat -x 1` 命令观察到数据库数据盘 `await` 指标持续超过 200ms，`%util` 接近 100%，表明磁盘I/O严重饱和。

**观察到的现象**: OB-028

### 排查过程 [T+5m]

首先怀疑是业务高峰或异常查询导致。使用 gsql 连接数据库，查询 `dbe_perf.session_stat_activity` 视图，发现大量活跃会话正在执行对同一张核心业务表 `t_order` 的查询，且状态为 `active`。通过 `EXPLAIN (ANALYZE, BUFFERS)` 分析其中一个慢查询，发现其执行计划选择了全表扫描（Seq Scan），而非预期的索引扫描。

**观察到的现象**: OB-001, OB-028

**执行的命令**:

```sql
iostat -x 1
```

```sql
gsql -d postgres -p 5432 -c "SELECT query, state, application_name FROM dbe_perf.session_stat_activity WHERE state = 'active' AND query LIKE '%t_order%';"
```

```sql
gsql -d postgres -p 5432 -c "EXPLAIN (ANALYZE, BUFFERS) SELECT * FROM t_order WHERE status = 'ACTIVE' AND create_time > '2024-01-01';"
```

**关键发现**: 1. 磁盘 `await` 持续高位。2. 大量会话在执行 `t_order` 表的查询。3. 关键查询的执行计划显示为 Seq Scan，读取了大量数据块（buffers）。

**考虑的假设**: B1-RC-01, B1-RC-02
**排除的假设**: B1-RC-01（缺少必要索引）：检查表结构，确认 `t_order` 表在 `status` 和 `create_time` 字段上存在复合索引 `idx_order_status_time`。, B1-RC-02（autoanalyze未执行）：查询 `pg_stat_all_tables`，确认 `t_order` 表的 `last_analyze` 和 `last_autoanalyze` 时间均为近期，表明统计信息收集正常执行。

### 根因确认 [T+20m]

既然索引存在且统计信息已收集，怀疑是统计信息本身不准确。进一步检查 `t_order` 表的数据分布和统计信息详情。发现 `status` 字段的值分布极不均匀，`'ACTIVE'` 状态记录实际占比超过 70%，但 `pg_stats` 中该值的 `n_distinct` 估算和频率（`most_common_vals` / `most_common_freqs`）存在严重偏差，导致优化器严重低估了 `status = 'ACTIVE'` 条件下的行数，错误选择了全表扫描。

**确认根因**: B1-RC-11
**证据**: 1. 执行 `SELECT count(*), status FROM t_order GROUP BY status;` 确认 `'ACTIVE'` 状态真实占比约 75%。2. 执行 `SELECT attname, n_distinct, most_common_vals, most_common_freqs FROM pg_stats WHERE tablename = 't_order' AND attname = 'status';` 发现统计信息中 `'ACTIVE'` 的估算频率远低于真实值，且 `n_distinct` 估算错误。结合执行计划选择 Seq Scan，确认为统计信息采样偏差导致优化器误判。

### 修复措施

手动收集更准确的统计信息，并考虑调整采样率。

**修复操作**:

- 在业务低峰期，使用 `ANALYZE t_order;` 命令重新收集全表统计信息。
- 由于表较大且数据分布关键，后续将 `t_order` 表的 `STATISTICS` 目标值调高：`ALTER TABLE t_order ALTER COLUMN status SET STATISTICS 500;`，然后再次执行 `ANALYZE t_order;`。
- 观察执行计划，确认关键查询已正确使用索引 `idx_order_status_time`，磁盘 I/O 等待指标 `await` 恢复正常。
