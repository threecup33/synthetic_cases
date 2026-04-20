# 并行查询配置不当引发CPU饱和与查询性能退化

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `B1-RC-09_EP-CPU_L3` |
| 生成模式 | direct |
| 根因 | B1-RC-09 — 并行查询配置不当 |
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
- 数据库版本: GaussDB 6.0
- 关键配置:
  - `max_connections` = `1000`
  - `shared_buffers` = `32GB`
  - `work_mem` = `64MB`
  - `max_parallel_workers_per_gather` = `8`
  - `max_parallel_workers` = `16`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| B1-RC-09 | RC | 并行查询配置不当 | root_cause |
| OB-003 | OB | 执行计划发生突变 | intermediate |
| OB-001 | OB | 全表扫描（Seq Scan） | intermediate |
| OB-017 | OB | load average超过CPU核数 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | intermediate |
| OB-016 | OB | CPU使用率持续超过90% | surface |

### 因果边

- **B1-RC-09** → **OB-003**: 全局参数 `max_parallel_workers_per_gather` 被错误地从默认值0设置为8，导致优化器在生成执行计划时，倾向于为原本适合串行执行的大表全表扫描查询生成并行计划。
- **OB-003** → **OB-001**: 并行计划的核心是并行全表扫描（Parallel Seq Scan），多个工作进程（worker）会同时扫描表的不同数据块，这本质上仍然是全表扫描，只是并发进行。
- **OB-001** → **OB-017**: 多个并行工作进程同时进行全表扫描，每个进程都需要消耗CPU资源来读取和处理数据页，导致系统上活跃的进程数（包括主进程和并行工作进程）远超CPU物理核心数，Load Average急剧上升。
- **OB-017** → **OB-004**: 由于CPU资源被大量并行工作进程争抢，每个进程获得的CPU时间片减少，导致单个查询的整体执行时间（包括协调进程等待工作进程完成的时间）反而比串行执行更长，查询响应时间升高。
- **OB-004** → **OB-016**: 大量并发执行的、响应时间变长的并行查询持续占用CPU，导致系统CPU使用率持续处于高位，触发监控告警。

## 误导假设

### 假设 1: B1-RC-01 — 缺少必要索引

- 支持该假设的 OB: OB-001, OB-004
- 排除证据: DBA通过 `gsql -d postgres -c "\d+ sales_fact_2023"` 检查表结构，发现该大表在常用查询字段 `product_id` 和 `sale_date` 上已建有复合索引。进一步使用 `EXPLAIN (ANALYZE, BUFFERS) SELECT ... FROM sales_fact_2023 WHERE product_id = 100 AND sale_date > '2023-06-01';` 验证，发现执行计划确实使用了该索引进行索引扫描（Index Scan），而非全表扫描，排除了因缺少索引导致全表扫描的假设。当前观察到的全表扫描（OB-001）是由并行计划（Parallel Seq Scan）引起的。

## 诊断过程

### 告警触发 [T+0m]

DBA收到监控平台告警，显示生产集群中一个数据节点（DN1）的CPU使用率持续超过95%，且Load Average达到48（该节点物理核心为16）。同时，业务侧反馈部分报表查询响应时间从平时的秒级增长到分钟级。

**观察到的现象**: OB-016, OB-017, OB-004

### 排查过程 [T+5m]

DBA登录问题节点，首先使用 `top` 命令确认CPU和Load情况。然后连接到数据库，使用 `gsql` 检查当前活跃会话。

**观察到的现象**: OB-018, OB-004, OB-001

**执行的命令**:

```sql
gsql -d postgres -p 40000 -c "SELECT pid, query, state, wait_event_type, wait_event FROM dbe_perf.session WHERE state = 'active' ORDER BY query_start;"
```

```sql
gsql -d postgres -p 40000 -c "SELECT datname, pid, usename, application_name, client_addr, state, query FROM pg_stat_activity WHERE state = 'active' AND query NOT LIKE '%pg_stat_activity%';"
```

```sql
gsql -d postgres -p 40000 -c "SELECT query, calls, total_time, mean_time, rows FROM dbe_perf.statement ORDER BY total_time DESC LIMIT 10;"
```

**关键发现**: 发现大量会话正在执行同一个涉及大表 `sales_fact_2023` 的聚合查询，状态为 `active`。`dbe_perf.statement` 视图显示该查询的平均执行时间（mean_time）比历史基线高出10倍。观察到多个会话的查询计划显示为 `Parallel Seq Scan`。

**考虑的假设**: B1-RC-01
**排除的假设**: B1-RC-01 (排除原因见 red_herrings)

### 根因确认 [T+20m]

在排除索引缺失后，DBA聚焦于执行计划突变。检查该查询的当前执行计划与历史计划（通过 `dbe_perf.plan_history` 或手动保存的基线对比），并检查相关并行查询参数。

**执行的命令**:

```sql
gsql -d postgres -p 40000 -c "EXPLAIN (ANALYZE, VERBOSE) SELECT product_category, SUM(sale_amount) FROM sales_fact_2023 WHERE sale_date BETWEEN '2023-01-01' AND '2023-12-31' GROUP BY product_category;"
```

```sql
gsql -d postgres -p 40000 -c "SHOW max_parallel_workers_per_gather;"
```

```sql
gsql -d postgres -p 40000 -c "SHOW max_parallel_workers;"
```

```sql
gsql -d postgres -p 40000 -c "SELECT name, setting, source FROM pg_settings WHERE name LIKE '%parallel%' AND source != 'default';"
```

**确认根因**: B1-RC-09
**证据**: 1. `EXPLAIN` 输出明确显示执行计划为 `Gather` 节点下包含多个 `Parallel Seq Scan on sales_fact_2023`，使用了8个并行工作进程。2. `SHOW max_parallel_workers_per_gather` 返回值为 `8`，而历史配置记录和同集群其他正常节点该参数为 `0` 或 `2`。3. 查询 `pg_settings` 发现该参数在问题DN上的 `source` 为 `configuration file`，确认是人为修改了 `postgresql.conf`。该表数据量虽大（约5亿行），但过滤条件 `sale_date` 范围覆盖全年，选择性不高，并行全表扫描产生了大量不必要的CPU和IO开销，且协调进程聚合数据带来额外开销，导致整体性能退化并耗尽CPU资源。

### 修复措施

临时规避与永久修复。

**修复操作**:

- 1. 在业务低峰期，通过 `gsql` 动态调整参数：`ALTER SYSTEM SET max_parallel_workers_per_gather = 2;` （根据该节点实际负载和核心数调整为更合理的值）。
- 2. 通知业务方重启应用连接，使新参数生效。观察CPU使用率和查询响应时间逐渐恢复正常。
- 3. 修改该DN的 `postgresql.conf` 配置文件，将 `max_parallel_workers_per_gather` 永久设置为 `2`，并同步检查其他并行相关参数（`max_parallel_workers`, `parallel_setup_cost`, `parallel_tuple_cost`）的合理性。
- 4. 建立配置变更评审流程，禁止在未进行性能测试的情况下随意调整核心优化器参数。
