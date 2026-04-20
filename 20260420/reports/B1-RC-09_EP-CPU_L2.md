# 并行度配置过高引发全表扫描风暴导致CPU饱和

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `B1-RC-09_EP-CPU_L2` |
| 生成模式 | direct |
| 根因 | B1-RC-09 — 并行查询配置不当 |
| 表象入口 | OB-016 — CPU使用率持续超过90% |
| 入口组 | EP-CPU |
| 复杂度等级 | L2 (score=4) |
| 链路深度 | 3 |
| 涉及 OB 数 | 3 |
| 误导假设数 | 0 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 主备
- 节点数: 3
- 数据库版本: openGauss 5.0.0
- 关键配置:
  - `max_parallel_workers_per_gather` = `16`
  - `max_connections` = `500`
  - `shared_buffers` = `32GB`
  - `work_mem` = `64MB`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| B1-RC-09 | RC | 并行查询配置不当 | root_cause |
| OB-001 | OB | 全表扫描（Seq Scan） | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | intermediate |
| OB-016 | OB | CPU使用率持续超过90% | surface |

### 因果边

- **B1-RC-09** → **OB-001**: 由于 max_parallel_workers_per_gather 参数被错误地设置为一个较大的值（如16），而实际系统CPU核心数有限，导致优化器为大量本应走索引扫描或小范围扫描的查询生成了并行全表扫描计划，以期望利用并行度加速，但实际执行时因资源争抢和调度开销，反而触发了全表扫描。
- **OB-001** → **OB-004**: 大量并发查询执行并行全表扫描，需要顺序读取整个表的数据页，I/O和CPU消耗巨大，导致单个查询的执行时间显著变长，整体查询响应时间（P95/P99）异常升高。
- **OB-004** → **OB-016**: 大量长时间运行的并行全表扫描查询持续占用CPU资源进行数据解压、过滤、计算和聚合，并发执行导致CPU核心被完全占用，系统负载（load average）飙升，CPU使用率持续超过90%。

## 诊断过程

### 告警触发 [T+0m]

DBA收到监控系统告警，显示数据库主节点CPU使用率持续超过95%，load average达到48（系统为16核）。业务侧反馈多个关键报表查询超时，应用日志显示数据库响应缓慢。

**观察到的现象**: OB-016

### 排查过程 [T+5m]

DBA登录主节点，首先使用gsql连接数据库，检查当前活跃会话和慢查询。

**观察到的现象**: OB-018

**执行的命令**:

```sql
gsql -d postgres -c "SELECT pid, usename, application_name, state, query, now()-query_start as duration FROM pg_stat_activity WHERE state='active' AND query NOT LIKE '%pg_stat_activity%' ORDER BY duration DESC LIMIT 20;"
```

```sql
top -c -u omm
```

```sql
gsql -d postgres -c "SELECT datname, count(*) FROM pg_stat_activity WHERE state='active' GROUP BY 1;"
```

**关键发现**: 发现大量（超过50个）活跃会话执行状态为‘active’，且执行时间超过30秒。top命令显示多个gaussdb进程CPU占用率接近100%。这些慢查询来自不同的业务数据库。

**考虑的假设**: C1-RC-01, C1-RC-02, B1-RC-01
**排除的假设**: C1-RC-01：未观察到大量显式的全表扫描语句（初步看查询文本有where条件）。, C1-RC-02：查询并非简单的短查询，而是复杂的报表查询。, B1-RC-01：检查几个慢查询的表，发现相关字段存在索引。

### 排查过程 [T+15m]

DBA深入分析其中一个典型慢查询的执行计划，以确定其资源消耗点。

**观察到的现象**: OB-001, OB-004

**执行的命令**:

```sql
gsql -d mydb -c "EXPLAIN (ANALYZE, BUFFERS, VERBOSE) SELECT /* 一个典型的报表查询 */ c.customer_id, SUM(o.amount) FROM customers c JOIN orders o ON c.customer_id = o.customer_id WHERE c.region = 'North' AND o.order_date > '2023-01-01' GROUP BY c.customer_id HAVING SUM(o.amount) > 10000;"
```

**关键发现**: 执行计划显示，对`orders`表（数亿行）的扫描类型为`Parallel Seq Scan`，并行度为8。计划预估行数严重偏离实际行数，导致优化器认为并行全表扫描代价更低。实际执行中，该步骤消耗了绝大部分时间和CPU。检查其他几个慢查询，发现普遍存在对中大表的`Parallel Seq Scan`。

**考虑的假设**: B1-RC-11, B1-RC-09
**排除的假设**: B1-RC-11：虽然存在预估偏差，但即使纠正预估，在当前的并行度配置下，优化器仍可能倾向于并行扫描。

### 根因确认 [T+25m]

DBA检查数据库的并行查询相关参数配置，并与系统资源进行比对。

**执行的命令**:

```sql
gsql -d postgres -c "SHOW max_parallel_workers_per_gather;"
```

```sql
gsql -d postgres -c "SHOW max_parallel_workers;"
```

```sql
gsql -d postgres -c "SHOW max_worker_processes;"
```

```sql
nproc
```

**确认根因**: B1-RC-09
**证据**: 参数`max_parallel_workers_per_gather`被设置为16，而数据库服务器仅有16个物理CPU核心。这意味着单个查询理论上可以启动最多16个并行worker。在并发场景下，多个查询同时申请并行worker，导致系统CPU资源被瞬间打满。优化器因为该参数设置较大，对许多中等规模的表（即使有索引）也生成了高并行度的全表扫描计划，期望加速，但实际因资源竞争和调度开销，引发了“并行全表扫描风暴”，成为CPU饱和和查询变慢的根本原因。

### 修复措施

根据业务特性和硬件资源，动态调整并行查询参数，并考虑对特定查询进行优化。

**修复操作**:

- 使用gsql执行：`ALTER SYSTEM SET max_parallel_workers_per_gather = 4;` （将单查询最大并行度降至4，留出资源给并发查询）。
- 使用gsql执行：`SELECT pg_reload_conf();` 重载配置。
- 对于个别非常重要的报表查询，在应用层修改SQL，使用`SET max_parallel_workers_per_gather = 2` 或在查询中使用`/*+ no_parallel(t) */` Hint来覆盖全局设置。
- 安排对相关表进行`ANALYZE`，更新统计信息，帮助优化器做出更准确的代价估算。
- 监控调整后的CPU使用率和查询响应时间，确认问题缓解。
