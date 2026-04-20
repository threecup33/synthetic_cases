# 绑定变量偏斜与高并发短查询共同导致CPU饱和

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `B1-RC-13_EP-CPU_L4` |
| 生成模式 | direct |
| 根因 | B1-RC-13 — 绑定变量偏斜（bind peeking） |
| 表象入口 | OB-016 — CPU使用率持续超过90% |
| 入口组 | EP-CPU |
| 复杂度等级 | L3 (score=11) |
| 链路深度 | 5 |
| 涉及 OB 数 | 7 |
| 误导假设数 | 2 |
| 根因汇聚数 | 2 |

## 环境信息

- 集群类型: 主备
- 节点数: 3
- 数据库版本: openGauss 5.0.0
- 关键配置:
  - `work_mem` = `64MB`
  - `shared_buffers` = `32GB`
  - `max_connections` = `1000`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| B1-RC-13 | RC | 绑定变量偏斜（bind peeking） | root_cause |
| C1-RC-02 | RC | 高并发短查询CPU争抢 | root_cause |
| OB-003 | OB | 执行计划发生突变 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | intermediate |
| OB-001 | OB | 全表扫描（Seq Scan） | intermediate |
| OB-028 | OB | 磁盘I/O等待率高（await持续高） | intermediate |
| OB-017 | OB | load average超过CPU核数 | intermediate |
| OB-018 | OB | pg_stat_activity显示大量active查询 | intermediate |
| OB-016 | OB | CPU使用率持续超过90% | surface |

### 因果边

- **B1-RC-13** → **OB-003**: 应用使用绑定变量查询，首次执行时优化器根据传入的变量值（如高选择性值）生成了索引扫描计划。后续传入低选择性值时，由于绑定变量计划缓存，仍使用原计划，导致执行计划与数据分布不匹配，表现为计划突变（从高效索引扫描变为低效索引扫描）。
- **OB-003** → **OB-004**: 对于低选择性值的查询，使用为高选择性值生成的索引扫描计划，导致大量不必要的随机I/O和回表操作，单条查询响应时间显著增加。
- **OB-004** → **OB-018**: 查询响应时间变慢，导致单位时间内完成的事务减少，大量查询堆积在数据库中，pg_stat_activity视图显示大量状态为‘active’的会话。
- **OB-018** → **OB-016**: 大量并发活跃查询同时执行，争抢CPU资源，导致数据库进程的CPU使用率持续处于高位。
- **C1-RC-02** → **OB-001**: 业务高峰期间，并发执行大量未经优化的短查询（如不带索引条件的点查），这些查询在表上执行全表扫描。
- **OB-001** → **OB-028**: 大量并发全表扫描产生密集的顺序读I/O请求，超出底层存储的IOPS处理能力，导致I/O请求排队，磁盘await指标持续升高。
- **OB-028** → **OB-017**: 高I/O等待导致大量进程处于不可中断睡眠（D状态），这些进程计入系统负载，使得load average值超过CPU物理核数。
- **OB-017** → **OB-016**: 高系统负载意味着大量任务（包括数据库工作线程）等待被调度执行，CPU调度器繁忙，同时数据库进程在获得CPU时间片后需要处理积压的查询，综合表现为CPU使用率持续超过90%。

## 误导假设

### 假设 1: B1-RC-01 — 缺少必要索引

- 支持该假设的 OB: OB-001, OB-004
- 排除证据: DBA检查了慢查询涉及的表，使用 `\d+ table_name` 命令确认相关查询字段上已存在B-tree索引。通过 `explain (analyze, buffers) SELECT ...` 对问题SQL进行分析，发现执行计划确实使用了索引扫描（Index Scan），而非全表扫描，排除了缺少索引的可能性。

### 假设 2: B1-RC-02 — autoanalyze被禁用或阈值过高致analyze长期未执行

- 支持该假设的 OB: OB-003, OB-004
- 排除证据: DBA连接到数据库，使用 `SELECT name, setting FROM pg_settings WHERE name LIKE '%autovacuum%' OR name LIKE '%analyze%';` 检查参数，确认 `autovacuum` 和 `autovacuum_analyze_threshold` 等参数配置正常。进一步查询 `pg_stat_user_tables`，使用 `SELECT schemaname, relname, last_autoanalyze, last_analyze FROM pg_stat_user_tables WHERE relname = 'problem_table';` 发现目标表的 `last_autoanalyze` 时间就在几小时前，统计信息是最新的。

## 诊断过程

### 告警触发 [T+0m]

监控平台触发CPU使用率告警，显示数据库主节点CPU使用率持续超过95%，持续15分钟。同时，业务侧反馈核心交易接口响应缓慢。

**观察到的现象**: OB-016

### 排查过程 [T+5m]

DBA首先登录主节点，使用 `top` 命令确认是 `gaussdb` 进程占用大量CPU。随后通过 `gsql` 连接数据库，检查当前活动会话。

**观察到的现象**: OB-016, OB-017, OB-018

**执行的命令**:

```sql
top -c -u omm
```

```sql
gsql -p 5432 -d postgres -c "SELECT datname, pid, usename, application_name, state, query FROM pg_stat_activity WHERE state = 'active' ORDER BY query_start LIMIT 20;"
```

**关键发现**: 发现大量活跃会话执行同一条带有绑定变量的SELECT语句，状态为‘active’，且已运行较长时间。系统负载（load average）高达48（机器为32核）。

**考虑的假设**: B1-RC-01, B1-RC-02
**排除的假设**: B1-RC-01 (通过检查表索引结构排除), B1-RC-02 (通过检查统计信息收集记录和参数排除)

### 排查过程 [T+20m]

DBA对问题SQL进行执行计划分析，并检查系统I/O状态。同时注意到除了那条绑定变量SQL，还有大量其他简单查询。

**观察到的现象**: OB-003, OB-004, OB-028

**执行的命令**:

```sql
iostat -x 1 5
```

```sql
gsql -p 5432 -d postgres -c "EXPLAIN (ANALYZE, BUFFERS) SELECT * FROM orders WHERE customer_id = $1 AND status = 'PENDING';"
```

```sql
gsql -p 5432 -d postgres -c "SELECT query, calls, total_time, mean_time FROM dbe_perf.statement_history WHERE query LIKE '%orders%customer_id%' ORDER BY total_time DESC LIMIT 5;"
```

**关键发现**: 1. 磁盘 `await` 指标持续在100ms以上，表明I/O等待严重。2. 对问题SQL使用一个典型值执行 `EXPLAIN ANALYZE`，显示使用了索引扫描，但实际行数估算严重偏差（估算几百行，实际返回数十万行），且执行时间很长。3. `statement_history` 显示该SQL的平均执行时间在最近一小时突然飙升。同时，监控日志显示在CPU告警前，业务QPS有显著增长。

### 根因确认 [T+45m]

结合执行计划偏差和SQL特征，怀疑是绑定变量窥探问题。进一步检查计划缓存和绑定变量值的分布。同时，确认高并发短查询是另一个压力来源。

**确认根因**: B1-RC-13, C1-RC-02
**证据**: 1. 查询 `dbe_perf.plan_cache_clean` 和 `pg_prepared_statements`（模拟），并与应用开发确认，该SQL使用Prepared Statement，且 `customer_id` 值分布极不均匀（大部分查询针对少数VIP客户，返回行数少；当前高峰查询的是普通客户群体，返回行数多）。首次执行时可能传入了一个VIP客户ID，生成了高效的索引计划并被缓存。后续传入普通客户ID时，仍使用该计划，效率低下。2. 通过 `pg_stat_activity` 和慢日志分析，确认在高峰时段，除了该问题SQL，还有大量其他基于 `orders` 表的简单查询（如 `SELECT * FROM orders WHERE order_id = ?`）并发执行，这些查询由于缺少索引或写法问题，导致了全表扫描。两者叠加，耗尽了CPU和I/O资源。

### 修复措施

采取短期规避和长期优化结合的策略。

**修复操作**:

- 短期：在业务低峰期，对问题SQL执行 `gsql -c 'DEALLOCATE ALL;'` 或重启对应应用连接池，清空有问题的缓存计划。对于高并发短查询，立即通知业务方暂停非关键批量查询任务。
- 长期：建议开发修改SQL，对于 `customer_id` 选择性变化大的查询，拆分为两条不同SQL或使用 `CASE` 语句引导优化器。为高并发短查询字段创建合适索引。调整数据库参数，如适当增加 `work_mem` 以减少临时文件I/O，并设置 `plan_cache_mode` 为 `force_custom_plan` 针对特定会话禁用计划缓存（需评估影响）。
