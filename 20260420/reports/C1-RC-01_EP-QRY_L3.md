# 并发报表查询引发全表扫描导致集群CPU过载与响应延迟

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `C1-RC-01_EP-QRY_L3` |
| 生成模式 | direct |
| 根因 | C1-RC-01 — 大量并发全表扫描 |
| 表象入口 | OB-004 — 查询响应时间异常升高 |
| 入口组 | EP-QRY |
| 复杂度等级 | L2 (score=7) |
| 链路深度 | 4 |
| 涉及 OB 数 | 5 |
| 误导假设数 | 1 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 分布式
- 节点数: 3
- 数据库版本: GaussDB 6.0
- 关键配置:
  - `max_connections` = `1000`
  - `thread_pool_attr` = `'16,128,64'`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| C1-RC-01 | RC | 大量并发全表扫描 | root_cause |
| OB-001 | OB | 全表扫描（Seq Scan） | intermediate |
| OB-016 | OB | CPU使用率持续超过90% | intermediate |
| OB-017 | OB | load average超过CPU核数 | intermediate |
| OB-014 | OB | 线程池队列积压 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | surface |

### 因果边

- **C1-RC-01** → **OB-001**: 应用端多个会话同时执行未走索引的查询，导致数据库执行计划中大量出现全表扫描操作。
- **OB-001** → **OB-016**: 全表扫描需要顺序读取大量数据页并进行处理，是CPU密集型操作。大量并发执行此类操作，导致数据库进程CPU使用率持续处于高位。
- **OB-016** → **OB-017**: 数据库进程持续高CPU占用，导致系统负载队列中等待CPU资源的进程数增加，使得系统平均负载（load average）超过物理CPU核数。
- **OB-017** → **OB-014**: 高系统负载导致操作系统调度延迟增加，数据库线程池中的工作线程处理速度变慢，无法及时处理新到达的请求，导致请求在队列中积压。
- **OB-014** → **OB-004**: 线程池队列积压，导致新提交的查询请求需要长时间排队等待可用工作线程，从用户视角看，查询响应时间显著升高甚至超时。

## 误导假设

### 假设 1: C1-RC-02 — 高并发短查询CPU争抢

- 支持该假设的 OB: OB-016, OB-017
- 排除证据: 通过 `gsql -d postgres -c "SELECT query, state, count(*) FROM dbe_perf.session_stat_activity WHERE state='active' GROUP BY query, state;"` 观察，发现活跃会话执行的并非大量不同的简单查询，而是集中在少数几个复杂查询上。进一步使用 `gsql -d postgres -c "SELECT datname, pid, query_start, query FROM dbe_perf.session_stat_activity WHERE state='active' ORDER BY query_start;"` 查看具体查询文本，确认这些查询都涉及对大表进行无索引条件的过滤或连接，执行计划显示为 Seq Scan，而非大量短小精悍的查询。

## 诊断过程

### 告警触发 [T+0m]

上午10:05，监控平台连续收到多个业务应用的数据库查询超时告警。DBA登录运维平台，发现多个核心报表页面的加载时间从平时的2-3秒飙升到30秒以上，部分请求直接因超时失败。

**观察到的现象**: OB-004

### 排查过程 [T+5m]

DBA首先登录其中一个CN节点，检查数据库整体状态。使用 `top` 命令发现 `gaussdb` 进程CPU使用率接近100%，系统负载（load avg）高达48（该节点为16核CPU）。初步怀疑是CPU资源争抢。

1. 检查活跃会话和等待事件：`gsql -d postgres -c "SELECT datname, pid, state, wait_event_type, wait_event, query FROM dbe_perf.session_stat_activity WHERE state NOT IN ('idle') ORDER BY state_change;"`
   发现大量会话状态为 `active`，且 `wait_event_type` 多为 `CPU`，表明CPU是瓶颈。
2. 检查线程池状态：`gsql -d postgres -c "SELECT * FROM dbe_perf.threadpool_status;"`
   发现 `waiting_task_count` 队列长度持续超过100，`total_thread_count` 中 `pending` 状态线程数很少。
3. 初步假设：可能是大量短查询并发（C1-RC-02）导致CPU争抢和线程池队列积压。
4. 验证假设：执行命令查看具体活跃查询。`gsql -d postgres -c "SELECT left(query, 100), count(*) as cnt FROM dbe_perf.session_stat_activity WHERE state='active' GROUP BY left(query, 100) ORDER BY cnt DESC LIMIT 5;"`
   发现排名前几的查询都是针对 `sales_fact` 和 `customer_dim` 表的复杂关联查询，且模式相同，并非海量不同的短查询。这初步排除了 C1-RC-02。

**观察到的现象**: OB-016, OB-017, OB-014, OB-001

**执行的命令**:

```sql
top
```

```sql
gsql -d postgres -c "SELECT datname, pid, state, wait_event_type, wait_event, query FROM dbe_perf.session_stat_activity WHERE state NOT IN ('idle') ORDER BY state_change;"
```

```sql
gsql -d postgres -c "SELECT * FROM dbe_perf.threadpool_status;"
```

```sql
gsql -d postgres -c "SELECT left(query, 100), count(*) as cnt FROM dbe_perf.session_stat_activity WHERE state='active' GROUP BY left(query, 100) ORDER BY cnt DESC LIMIT 5;"
```

**关键发现**: CPU使用率接近100%，系统负载极高。线程池队列积压严重。活跃会话执行的是少数几个相同的复杂查询，而非大量短查询。

**考虑的假设**: C1-RC-02
**排除的假设**: C1-RC-02：活跃查询模式显示为少数重复的复杂查询，而非海量不同的短查询。

### 根因确认 [T+15m]

DBA决定深入分析这些复杂查询的执行计划。选取一个典型的活跃会话PID，获取其执行计划。同时，检查相关表的索引情况。
1. 获取执行计划：`gsql -d postgres -c "EXPLAIN (ANALYZE, BUFFERS) <从session_stat_activity中获取的具体查询文本>;"`
   执行计划显示，对 `sales_fact` 表（数亿行）的查询由于 `region` 字段上的条件，本应走索引，但实际进行了全表扫描（Seq Scan）。
2. 检查索引：`gsql -d postgres -c "\d+ sales_fact"` 并查看索引列表，确认 `region` 字段上存在索引 `idx_sales_region`。
3. 检查统计信息：`gsql -d postgres -c "SELECT schemaname, tablename, attname, n_distinct, most_common_vals FROM pg_stats WHERE tablename='sales_fact' AND attname='region';"`
   发现 `n_distinct` 值异常低，与实际情况不符。进一步检查 `last_analyze` 时间：`gsql -d postgres -c "SELECT schemaname, relname, last_analyze FROM pg_stat_all_tables WHERE relname='sales_fact';"`，发现 `last_analyze` 是3天前，而该表在最近一天内被批量更新了 `region` 字段的值，导致数据分布发生剧变。
4. 根因确认：由于统计信息严重滞后（OB-006），优化器误判 `region` 条件的选择性，错误地选择了全表扫描而非索引扫描。恰逢多个报表系统定时任务同时启动，并发执行了大量此类查询，每个查询都触发全表扫描，消耗巨量CPU资源。

**确认根因**: C1-RC-01
**证据**: 1. 从 `dbe_perf.session_stat_activity` 确认大量并发相同查询。2. `EXPLAIN` 显示这些查询的执行计划均为对大数据表的全表扫描（Seq Scan）。3. 表上存在相关索引。4. `pg_stat_all_tables` 显示该表统计信息 (`last_analyze`) 严重滞后于数据更新，导致优化器做出错误决策。三者结合，确认为“大量并发全表扫描”。

### 修复措施

采取短期和长期措施。
1. 紧急措施：在业务低峰期，手动对关键表执行 `ANALYZE` 更新统计信息：`gsql -d postgres -c "ANALYZE VERBOSE sales_fact, customer_dim;"`。
2. 优化配置：检查并调优 `autovacuum_analyze_scale_factor` 和 `autovacuum_analyze_threshold` 参数，对于变化频繁的大表，降低阈值，确保统计信息及时更新。
3. 应用侧优化：与开发团队沟通，评估为报表查询增加缓存层或调整查询时间，避免并发峰值。同时，审查查询语句，确保重要的过滤条件字段始终有有效索引。
4. 监控增强：将 `pg_stat_all_tables` 中 `last_analyze` 与当前时间差超过阈值的表纳入日常监控。

**修复操作**:

- 手动执行 ANALYZE 更新滞后表的统计信息。
- 调优 autovacuum 相关参数以适应业务数据变化模式。
- 与业务方协调优化查询调度。
- 增加统计信息滞后监控项。
