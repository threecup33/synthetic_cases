# 高并发查询因缺少索引触发全表扫描，导致数据库节点CPU持续告警

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `B1-RC-01_EP-CPU_L1` |
| 生成模式 | direct |
| 根因 | B1-RC-01 — 缺少必要索引 |
| 表象入口 | OB-016 — CPU使用率持续超过90% |
| 入口组 | EP-CPU |
| 复杂度等级 | L2 (score=3) |
| 链路深度 | 2 |
| 涉及 OB 数 | 2 |
| 误导假设数 | 0 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 分布式
- 节点数: 3
- 数据库版本: GaussDB 6.0
- 关键配置:
  - `max_connections` = `1000`
  - `shared_buffers` = `8GB`
  - `work_mem` = `64MB`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| B1-RC-01 | RC | 缺少必要索引 | root_cause |
| OB-001 | OB | 全表扫描（Seq Scan） | intermediate |
| OB-016 | OB | CPU使用率持续超过90% | surface |

### 因果边

- **B1-RC-01** → **OB-001**: 由于表 `t_order` 缺少 `user_id` 字段上的索引，当应用频繁执行基于 `user_id` 的查询时，优化器无法使用索引扫描，只能选择代价更高的全表扫描来定位数据行。
- **OB-001** → **OB-016**: 高并发场景下，大量查询同时进行全表扫描，需要遍历并处理表中的所有数据页。这个过程是CPU密集型操作，导致数据库进程的CPU使用率持续处于高位，超过了90%的告警阈值。

## 诊断过程

### 告警触发 [T+0m]

监控平台触发CPU使用率告警，显示业务数据库主DN节点（dn_6001）的CPU使用率持续超过95%，持续时间超过10分钟。告警期间，业务侧反馈部分查询响应变慢。

**观察到的现象**: OB-016

### 排查过程 [T+5m]

DBA登录告警节点，首先检查当前活跃会话和资源消耗情况，以定位消耗CPU的源头。

**观察到的现象**: OB-004, OB-018

**执行的命令**:

```sql
gsql -p 26000 -d postgres -c "SELECT pid, query, state, application_name, now()-query_start AS duration FROM dbe_perf.session WHERE state='active' ORDER BY duration DESC LIMIT 10;"
```

```sql
gsql -p 26000 -d postgres -c "SELECT datname, usename, client_addr, count(*) FROM dbe_perf.session GROUP BY 1,2,3 ORDER BY count DESC LIMIT 5;"
```

```sql
gsql -p 26000 -d postgres -c "SELECT query, calls, total_time, mean_time, rows FROM dbe_perf.statement ORDER BY total_time DESC LIMIT 5;"
```

**关键发现**: 发现大量活跃会话（超过200个）都在执行同一条查询：`SELECT * FROM t_order WHERE user_id = $1`。`dbe_perf.statement` 视图显示该语句调用次数极高，平均执行时间（mean_time）从平时的几毫秒上升到了几百毫秒，总耗时（total_time）排名第一。

**考虑的假设**: C1-RC-02, B1-RC-10
**排除的假设**: C1-RC-02 (高并发短查询CPU争抢)：虽然并发高，但查询已从‘短查询’变为‘慢查询’，平均耗时显著增加，不符合典型短查询特征。, B1-RC-10 (连接数过高致资源争抢)：连接数未达到配置上限（max_connections=1000），且问题集中在特定查询上，非全局资源争抢。

### 根因确认 [T+15m]

针对消耗最高的SQL语句，分析其执行计划，以确定性能瓶颈的根本原因。

**确认根因**: B1-RC-01
**证据**: 使用 `EXPLAIN (ANALYZE, BUFFERS)` 分析问题查询，发现执行计划为 `Seq Scan on t_order`，过滤条件 `Filter: (user_id = $1)`。检查表 `t_order` 的索引定义，确认 `user_id` 字段上没有创建任何索引。`dbe_perf.statement` 中该语句的 `shared_blks_hit` 与 `shared_blks_read` 比值极低，表明发生了大量物理读，这正是全表扫描的典型特征。

### 修复措施

为高频查询条件创建索引，消除全表扫描，并观察系统负载变化。

**修复操作**:

- 在业务低峰期，使用 gsql 连接数据库：`gsql -p 26000 -d mydb -c "CREATE INDEX CONCURRENTLY idx_t_order_user_id ON t_order(user_id);"`
- 创建索引后，再次执行 `EXPLAIN ANALYZE SELECT * FROM t_order WHERE user_id = 12345;`，确认执行计划已变为 `Index Scan using idx_t_order_user_id on t_order`。
- 观察监控平台，CPU使用率在索引创建完成后10分钟内从95%以上逐渐回落至正常水平（30%以下）。
