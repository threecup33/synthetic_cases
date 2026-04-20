# 并行查询配置不当引发CPU饱和与线程池积压

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `C1-RC-04_EP-CPU_L4` |
| 生成模式 | direct |
| 根因 | C1-RC-04 — 不合理并行查询配置 |
| 表象入口 | OB-016 — CPU使用率持续超过90% |
| 入口组 | EP-CPU |
| 复杂度等级 | L3 (score=11) |
| 链路深度 | 5 |
| 涉及 OB 数 | 7 |
| 误导假设数 | 2 |
| 根因汇聚数 | 2 |

## 环境信息

- 集群类型: 分布式
- 节点数: 3
- 数据库版本: GaussDB 6.0
- 关键配置:
  - `max_connections` = `1000`
  - `max_parallel_workers` = `64`
  - `max_parallel_workers_per_gather` = `16`
  - `parallel_tuple_cost` = `0.0001`
  - `parallel_setup_cost` = `1`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| C1-RC-04 | RC | 不合理并行查询配置 | root_cause |
| B1-RC-09 | RC | 并行查询配置不当 | root_cause |
| OB-001 | OB | 全表扫描（Seq Scan） | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | intermediate |
| OB-005 | OB | 语句长时间running无进展 | intermediate |
| OB-014 | OB | 线程池队列积压 | intermediate |
| OB-015 | OB | 活跃线程数达到配置上限 | intermediate |
| OB-017 | OB | load average超过CPU核数 | intermediate |
| OB-016 | OB | CPU使用率持续超过90% | surface |

### 因果边

- **C1-RC-04** → **OB-001**: max_parallel_workers_per_gather 设置过高，优化器为大量查询生成了并行全表扫描计划，而非使用索引扫描。
- **B1-RC-09** → **OB-001**: parallel_tuple_cost 和 parallel_setup_cost 参数设置不当，导致优化器低估并行查询成本，错误选择并行全表扫描。
- **OB-001** → **OB-004**: 大量并发查询执行并行全表扫描，需要读取和处理大量数据块，导致单个查询的响应时间显著增加。
- **OB-004** → **OB-005**: 查询响应时间变长，使得部分复杂查询在用户感知上表现为长时间运行且无进展。
- **OB-005** → **OB-014**: 长时间运行的查询持续占用数据库工作线程，导致新到达的查询请求在队列中积压，无法立即获得执行资源。
- **OB-014** → **OB-015**: 线程池队列积压，意味着所有配置的工作线程（max_connections）都已被活跃查询占用，达到上限。
- **OB-015** → **OB-017**: 活跃线程数达到上限，大量查询在CPU上争抢调度，导致操作系统负载平均值（load average）持续超过物理CPU核心数。
- **OB-017** → **OB-016**: 高负载平均值意味着大量进程（数据库工作线程）在CPU就绪队列中等待，CPU持续处于高饱和度工作状态，使用率超过90%。

## 误导假设

### 假设 1: C1-RC-01 — 大量并发全表扫描

- 支持该假设的 OB: OB-001, OB-004, OB-016
- 排除证据: 通过检查 pg_stat_statements 和 dbe_perf.statement，发现高CPU消耗的SQL确实在执行全表扫描。但进一步分析执行计划（EXPLAIN ANALYZE）发现，这些全表扫描是并行计划（Gather -> Parallel Seq Scan），且并发数很高。同时检查系统视图 pg_stat_user_tables，未发现因缺少索引而导致的全表扫描激增的表。因此，全表扫描是现象，而非根本原因，其根源在于并行查询配置不当诱发了并行全表扫描。

### 假设 2: C1-RC-02 — 高并发短查询CPU争抢

- 支持该假设的 OB: OB-015, OB-016, OB-017
- 排除证据: 通过查询 dbe_perf.session_info 和 pg_stat_activity，发现活跃会话数确实很高。但分析这些会话的状态和当前查询，发现并非大量简单的点查（如根据主键查询），而是多个复杂分析型查询长时间运行。使用 `top -H -p <gaussdb_pid>` 观察数据库进程的线程级CPU消耗，发现是少数几个工作线程（对应并行查询的worker进程）消耗了极高的CPU，而非大量线程平均消耗CPU。这不符合‘高并发短查询’的特征。

## 诊断过程

### 告警触发 [T+0m]

监控平台触发CPU使用率持续超过95%的告警，持续时间超过15分钟。同时，业务侧反馈部分报表查询超时。

**观察到的现象**: OB-016

### 排查过程 [T+5m]

登录到其中一个CN节点，首先检查系统负载和数据库整体状态。

**观察到的现象**: OB-015, OB-017

**执行的命令**:

```sql
top
```

```sql
uptime
```

```sql
gsql -d postgres -c "SELECT count(*) FROM pg_stat_activity WHERE state='active';"
```

**关键发现**: 系统 load average 达到 48（机器为16核）。数据库活跃会话数达到180，接近 max_connections 配置的1000，但已远超过CPU核数。

**考虑的假设**: C1-RC-01, C1-RC-02
**排除的假设**: C1-RC-01 (通过分析执行计划发现全表扫描是并行执行所致), C1-RC-02 (通过分析会话状态和线程级CPU消耗，排除短查询特征)

### 排查过程 [T+20m]

深入分析具体消耗CPU的SQL语句及其执行计划。

**观察到的现象**: OB-001, OB-004, OB-005, OB-014

**执行的命令**:

```sql
gsql -d postgres -c "SELECT query, calls, total_time, rows FROM dbe_perf.statement ORDER BY total_time DESC LIMIT 5;"
```

```sql
gsql -d postgres -c "EXPLAIN (ANALYZE, VERBOSE) <高消耗SQL示例>;"
```

```sql
gsql -d postgres -c "SHOW max_parallel_workers_per_gather; SHOW parallel_tuple_cost;"
```

**关键发现**: 排名前几的SQL都是涉及大表的分析查询。执行计划显示它们都采用了 `Gather` 节点，并行度为8或16，下层是 `Parallel Seq Scan`。参数显示 `max_parallel_workers_per_gather=16`, `parallel_tuple_cost=0.0001`（极低）。同时，观察到 `dbe_perf.thread_wait_status` 中有大量查询状态为 'active' 但等待事件为 'CPU'，且线程池相关视图显示队列长度很高。

**考虑的假设**: B1-RC-09, C1-RC-04

### 根因确认 [T+35m]

确认根因是不合理的并行查询配置。

**确认根因**: C1-RC-04, B1-RC-09
**证据**: 1. 并行度设置过高：`max_parallel_workers_per_gather=16`，在16核机器上过于激进，导致单个查询就试图启动大量worker，争抢CPU。2. 并行成本参数错误：`parallel_tuple_cost=0.0001` 远低于默认值0.1，严重低估了并行执行的开销，导致优化器过度偏好并行计划，甚至对许多本应使用索引的查询也生成了并行全表扫描。这两个配置共同作用，诱发了大量高并行度的全表扫描查询并发执行，瞬间耗尽CPU和线程资源。

### 修复措施

调整并行查询相关参数，并优化问题SQL。

**修复操作**:

- 在业务低峰期，使用 gsql 连接数据库，动态调整参数：`SET max_parallel_workers_per_gather TO 4;` `SET parallel_tuple_cost TO 0.1;`
- 将上述参数写入 postgresql.conf 文件，使其永久生效：`max_parallel_workers_per_gather = 4` `parallel_tuple_cost = 0.1`
- 对核心报表SQL进行审查，对适合并行的表创建或调整索引，引导优化器选择更优计划。
- 重启GaussDB实例使部分静态参数生效（或在下一个维护窗口进行）。
