# 并行度配置过高引发CPU持续高负载与查询性能劣化

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `C1-RC-04_EP-CPU_L3` |
| 生成模式 | direct |
| 根因 | C1-RC-04 — 不合理并行查询配置 |
| 表象入口 | OB-016 — CPU使用率持续超过90% |
| 入口组 | EP-CPU |
| 复杂度等级 | L2 (score=7) |
| 链路深度 | 4 |
| 涉及 OB 数 | 5 |
| 误导假设数 | 1 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 分布式
- 节点数: 3
- 数据库版本: openGauss 5.0.0
- 关键配置:
  - `max_connections` = `1000`
  - `shared_buffers` = `32GB`
  - `work_mem` = `64MB`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| C1-RC-04 | RC | 不合理并行查询配置 | root_cause |
| OB-001 | OB | 全表扫描（Seq Scan） | intermediate |
| OB-018 | OB | pg_stat_activity显示大量active查询 | intermediate |
| OB-017 | OB | load average超过CPU核数 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | intermediate |
| OB-016 | OB | CPU使用率持续超过90% | surface |

### 因果边

- **C1-RC-04** → **OB-001**: max_parallel_workers_per_gather 参数被错误设置为 8，导致优化器为大量本应走索引或小表扫描的查询生成了并行计划。并行计划的第一步通常是并行全表扫描（Parallel Seq Scan），以将数据分发给多个工作进程。
- **OB-001** → **OB-018**: 大量并发执行的并行查询，每个查询都会产生一个协调者进程和多个工作进程（worker），这些进程状态均为 active，导致 pg_stat_activity 中显示的活跃会话数激增。
- **OB-018** → **OB-017**: 大量活跃的数据库进程（协调者+工作进程）争抢 CPU 资源，导致系统负载队列长度（load average）迅速超过物理 CPU 核心数，进程在运行队列中等待调度。
- **OB-017** → **OB-004**: 高系统负载导致每个进程获得的时间片减少，查询执行过程中的 CPU 密集型操作（如并行扫描、聚合）变慢，整体查询响应时间显著升高。
- **OB-004** → **OB-016**: 大量查询响应时间变长，意味着它们占用 CPU 进行计算的时间也同步延长。并发的大量并行进程持续进行全表扫描和聚合计算，使得 CPU 使用率持续维持在 90% 以上的高位。

## 误导假设

### 假设 1: C1-RC-01 — 大量并发全表扫描

- 支持该假设的 OB: OB-001, OB-016, OB-017
- 排除证据: 通过检查 pg_stat_user_tables，发现相关大表的 seq_scan 计数在告警期间确实有增长，但 seq_tup_read 与表总行数的比值不高。进一步分析执行计划（EXPLAIN ANALYZE），发现导致全表扫描的查询都带有 ‘Gather’ 节点，说明是并行查询计划，而非简单的并发全表扫描。检查慢查询日志，也确认了执行计划中出现了 ‘Workers Planned: 8’。因此，全表扫描是并行查询配置不当引发的结果，而非独立的业务行为根因。

## 诊断过程

### 告警触发 [T+0m]

监控平台触发 CPU 使用率告警，显示某业务 CN 节点 CPU 使用率持续超过 95%，持续时间超过 10 分钟。同时，业务侧反馈部分报表查询响应时间从平时的秒级变为分钟级。

**观察到的现象**: OB-016, OB-004

### 排查过程 [T+5m]

DBA 登录告警 CN 节点进行排查。首先使用操作系统命令 top 确认是数据库进程 gaussdb 导致 CPU 高。然后连接数据库，检查当前活动会话和负载情况。

**观察到的现象**: OB-017, OB-018

**执行的命令**:

```sql
top -c -u omm
```

```sql
gsql -p 25308 -d postgres -c "SELECT count(*), state FROM dbe_perf.session_stat_activity WHERE application_name != 'JobScheduler' GROUP BY state;"
```

```sql
gsql -p 25308 -d postgres -c "SELECT datname, usename, application_name, query, query_start FROM dbe_perf.session_stat_activity WHERE state = 'active' ORDER BY query_start LIMIT 10;"
```

**关键发现**: 1. top 显示 load average 达到 48（该节点 CPU 核数为 16）。2. pg_stat_activity 显示有超过 60 个活跃（active）查询，且查询内容多为涉及大表的报表分析 SQL。

**考虑的假设**: C1-RC-01, C1-RC-04
**排除的假设**: C1-RC-01 (排除原因见 red_herrings 部分)

### 根因确认 [T+25m]

为了确认查询执行计划，DBA 捕获了一个正在运行的慢查询，并分析其执行计划。同时，检查了数据库的并行查询相关参数。

**确认根因**: C1-RC-04
**证据**: 1. 对典型慢查询执行 `EXPLAIN (ANALYZE, VERBOSE) ...`，发现其执行计划包含 `Gather` 节点，且 `Workers Planned: 8`。该查询访问的表仅有 100 万行，且查询条件本应走索引，但优化器选择了并行全表扫描。2. 检查参数 `SHOW max_parallel_workers_per_gather;` 返回值为 8。而该节点 `SHOW max_parallel_workers;` 返回 16。3. 进一步检查 `pg_stat_user_tables`，发现这些表最近因批量数据导入，统计信息是新的，但 `max_parallel_workers_per_gather` 的全局高设置导致优化器过度倾向于并行计划。大量中等规模的查询并发执行，每个都启动 8 个工作进程，瞬间耗尽了所有并行工作进程并导致 CPU 过载。

### 修复措施

临时降低并行度以快速恢复，长期优化并行策略。

**修复操作**:

- 1. 会话级调整：对当前受影响的业务连接，执行 `SET max_parallel_workers_per_gather = 2;`。
- 2. 全局调整：在业务低峰期，使用 gsql 连接数据库，执行 `ALTER SYSTEM SET max_parallel_workers_per_gather TO 2;` 并 `SELECT pg_reload_conf();` 使配置生效。
- 3. 优化建议：建议业务对特定非常复杂的查询在语句级使用 `SET` 调整并行度，并为关键表创建更合适的索引，引导优化器选择更优计划。
