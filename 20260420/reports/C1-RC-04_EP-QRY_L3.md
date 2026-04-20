# 因并行度配置过高导致CPU饱和引发的查询性能雪崩

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `C1-RC-04_EP-QRY_L3` |
| 生成模式 | direct |
| 根因 | C1-RC-04 — 不合理并行查询配置 |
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
  - `max_connections` = `500`
  - `thread_pool_attr` = `'16,128,(allbind)'`
  - `max_parallel_workers` = `64`
  - `max_parallel_workers_per_gather` = `8`
  - `work_mem` = `64MB`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| C1-RC-04 | RC | 不合理并行查询配置 | root_cause |
| OB-016 | OB | CPU使用率持续超过90% | intermediate |
| OB-017 | OB | load average超过CPU核数 | intermediate |
| OB-014 | OB | 线程池队列积压 | intermediate |
| OB-005 | OB | 语句长时间running无进展 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | surface |

### 因果边

- **C1-RC-04** → **OB-016**: 多个复杂查询被配置为高并行度（max_parallel_workers_per_gather=8），每个查询启动多个并行工作进程，导致系统总CPU消耗急剧增加。
- **OB-016** → **OB-017**: 高CPU使用率导致大量进程处于可运行状态，操作系统调度队列变长，系统负载平均值（load average）显著上升，超过物理CPU核心数。
- **OB-017** → **OB-014**: 高系统负载和CPU饱和导致数据库线程池中的工作线程处理速度变慢，新到达的查询请求无法立即分配到线程，在队列中积压。
- **OB-014** → **OB-005**: 查询请求在队列中等待分配线程的时间变长，从应用角度看，查询长时间处于‘running’状态但实际未开始执行或执行极慢。
- **OB-005** → **OB-004**: 查询执行前的排队延迟加上执行时因CPU资源争抢导致的缓慢，共同导致最终响应时间（从发送到收到结果）异常升高，触发应用超时告警。

## 误导假设

### 假设 1: C1-RC-01 — 大量并发全表扫描

- 支持该假设的 OB: OB-016, OB-017
- 排除证据: 通过查询 dbe_perf.statement 和 pg_stat_statements，发现高CPU消耗的TOP SQL均为分析型复杂查询（多表JOIN、聚合），且执行计划显示使用了并行扫描（Parallel Seq Scan）和并行哈希连接，并非简单的全表扫描。同时，检查 pg_stat_user_tables 未发现近期有大量 seq_scan 激增的表。

## 诊断过程

### 告警触发 [T+0m]

上午业务高峰时段，DBA收到应用监控告警，多个关键报表查询超时（响应时间从平时的秒级升至分钟级），同时有用户投诉系统卡顿。

**观察到的现象**: OB-004

### 排查过程 [T+5m]

DBA首先登录其中一个CN节点，检查数据库整体状态和活跃会话。

**观察到的现象**: OB-018, OB-016, OB-017

**执行的命令**:

```sql
gsql -d postgres -c "SELECT count(*), state FROM dbe_perf.session GROUP BY state;"
```

```sql
gsql -d postgres -c "SELECT datname, pid, usename, application_name, client_addr, state, query FROM dbe_perf.session WHERE state = 'active' ORDER BY query_start LIMIT 20;"
```

**关键发现**: 发现大量会话状态为‘active’，且执行时间已远超平时。同时，通过操作系统命令 top 发现该CN节点的CPU使用率持续在95%以上，load average达到48（机器为32核）。

**考虑的假设**: C1-RC-01, C1-RC-04
**排除的假设**: C1-RC-01 (证据见上方refutation_evidence)

### 根因确认 [T+25m]

排除全表扫描后，DBA聚焦于分析正在执行的SQL及其资源消耗模式。通过检查执行计划和线程池状态，定位问题根源。

**执行的命令**:

```sql
gsql -d postgres -c "SELECT pid, queryid, query, total_time, cpu_time FROM dbe_perf.statement ORDER BY cpu_time DESC LIMIT 10;"
```

```sql
gsql -d postgres -c "EXPLAIN (ANALYZE, VERBOSE) <其中一条高CPU消耗的查询>"
```

```sql
gsql -d postgres -c "SELECT * FROM dbe_perf.threadpool_status;"
```

**确认根因**: C1-RC-04
**证据**: 1. 高CPU消耗的TOP SQL均为涉及大表关联和聚合的分析查询。2. 其执行计划显示，每个查询的 Gather 节点下启动了8个并行工作进程（Workers Planned: 8, Workers Launched: 8）。3. 由于此类查询并发执行数较多（约10个），瞬间产生的并行工作进程数（10*8=80）远超系统实际CPU核心数（32）。4. 检查线程池状态，发现‘waiting_thread_count’很高，而‘pooler_statistics’显示大量请求在队列中等待。这证实了过高的并行度配置导致CPU资源被过度分割和争抢，引发系统级饱和，进而拖慢所有查询。

### 修复措施

临时降低并行度以快速恢复业务，长期优化查询与资源配置。

**修复操作**:

- 在业务低峰期，通过 gsql 连接数据库，使用 SET 命令在会话级别为问题查询设置较低的 max_parallel_workers_per_gather（如2或4）。
- 评估业务负载和硬件资源，在 postgresql.conf 中全局调整 max_parallel_workers_per_gather 从8降至4，并重启CN实例使配置生效。
- 对特定超大型表，考虑使用 ALTER TABLE ... SET (parallel_workers = N) 进行表级并行度控制。
- 建议业务方对部分极其复杂的查询进行拆分或优化，减少单次查询的计算复杂度。
