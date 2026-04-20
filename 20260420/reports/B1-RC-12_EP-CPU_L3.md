# Hint失效引发全表扫描，导致主库CPU持续高负载

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `B1-RC-12_EP-CPU_L3` |
| 生成模式 | direct |
| 根因 | B1-RC-12 — Hint或Plan guide失效 |
| 表象入口 | OB-016 — CPU使用率持续超过90% |
| 入口组 | EP-CPU |
| 复杂度等级 | L2 (score=7) |
| 链路深度 | 4 |
| 涉及 OB 数 | 5 |
| 误导假设数 | 1 |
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
| B1-RC-12 | RC | Hint或Plan guide失效 | root_cause |
| OB-003 | OB | 执行计划发生突变 | intermediate |
| OB-001 | OB | 全表扫描（Seq Scan） | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | intermediate |
| OB-018 | OB | pg_stat_activity显示大量active查询 | intermediate |
| OB-016 | OB | CPU使用率持续超过90% | surface |

### 因果边

- **B1-RC-12** → **OB-003**: 由于Hint失效，优化器不再使用Hint指定的索引扫描路径，转而生成了新的、效率低下的执行计划。
- **OB-003** → **OB-001**: 新的执行计划错误地选择了对大型表进行全表扫描，而不是使用高效的索引扫描。
- **OB-001** → **OB-004**: 全表扫描需要读取和处理海量数据行，导致单个查询的响应时间从毫秒级骤升至秒级。
- **OB-004** → **OB-018**: 响应时间变慢导致每个查询占用数据库连接的时间变长，在高并发下，大量连接因等待慢查询结果而处于active状态。
- **OB-018** → **OB-016**: 大量并发的全表扫描操作需要CPU进行密集的数据处理（过滤、计算），导致数据库进程CPU使用率持续处于高位。

## 误导假设

### 假设 1: B1-RC-01 — 缺少必要索引

- 支持该假设的 OB: OB-001, OB-004
- 排除证据: 通过 gsql 连接数据库，使用 `\d+ sales_order` 命令检查表结构，确认 `order_date` 和 `customer_id` 字段上已存在复合索引 `idx_order_customer`。使用 `EXPLAIN (ANALYZE, BUFFERS) SELECT ...` 分析问题SQL，发现执行计划中确实列出了该索引，但优化器未选择使用，排除了索引缺失的可能性。

## 诊断过程

### 告警触发 [T+0m]

监控平台触发CPU使用率告警，显示主数据库节点CPU使用率持续超过95%，持续10分钟。同时，业务侧反馈核心订单查询接口响应缓慢。

**观察到的现象**: OB-016

### 排查过程 [T+5m]

DBA登录主节点，首先使用操作系统命令 top 确认是 gaussdb 进程导致CPU高。随后通过 gsql 连接数据库，检查当前活动会话。

**观察到的现象**: OB-018

**执行的命令**:

```sql
top -c -p `pidof gaussdb`
```

```sql
gsql -d postgres -p 5432 -c "SELECT pid, query_start, state, query, application_name FROM dbe_perf.session WHERE state='active' ORDER BY query_start LIMIT 20;"
```

```sql
gsql -d postgres -p 5432 -c "SELECT wait_event_type, wait_event, count(*) FROM dbe_perf.session WHERE state='active' GROUP BY 1,2;"
```

**关键发现**: 发现大量 active 状态的会话都在执行同一条 `SELECT * FROM sales_order WHERE order_date > ? AND customer_id = ? ORDER BY order_date DESC LIMIT 100;` 查询。等待事件主要为 CPU，无锁等待。

**考虑的假设**: B1-RC-01, B1-RC-10
**排除的假设**: B1-RC-10 (连接数过高致资源争抢) 被排除，因为 `show max_connections;` 显示为1000，而 `SELECT count(*) FROM dbe_perf.session WHERE state='active';` 显示活跃连接数仅为85，远未达到上限。

### 根因确认 [T+25m]

针对高频慢SQL进行深入分析。首先检查表结构和索引，然后获取其实际执行计划，并与历史正常时期的计划进行对比。

**确认根因**: B1-RC-12
**证据**: 1. 检查表索引确认存在。2. 捕获当前执行计划：`EXPLAIN (ANALYZE, BUFFERS, VERBOSE) SELECT * FROM sales_order WHERE order_date > '2024-01-01' AND customer_id = 12345 ORDER BY order_date DESC LIMIT 100;`，显示为对 `sales_order` 表的 `Seq Scan`，耗时 2.1 秒。3. 检查SQL文本，发现应用代码中使用了 `/*+ indexscan(sales_order idx_order_customer) */` 的优化器Hint。4. 查询 `pg_catalog.pg_hint_plan` 相关视图（如果启用），并检查数据库日志 `pg_log/postgresql-*.log`，发现近期有日志提示 `"Hint syntax error"` 或 `"Hint is ignored"`。5. 最终确认：由于数据库近期进行过小版本升级（5.0.0 Patch2），优化器对Hint语法的解析逻辑发生细微变化，导致原有的 `/*+ indexscan(...) */` Hint 被静默忽略，从而引发执行计划退化。

### 修复措施

临时规避与根本修复。

**修复操作**:

- 【临时措施】在业务低峰期，使用 `gsql` 对问题SQL执行 `set plan_mode_seed = ...;` 或创建 `pg_catalog.pg_hint_plan` 的 Plan Guide 来强制指定索引，立即恢复性能。
- 【根本解决】联系研发团队，根据新版本文档修正SQL中的Hint语法，将 `/*+ indexscan(...) */` 更新为正确格式 `/*+ IndexScan(sales_order idx_order_customer) */`，并重新部署应用。
- 【预防】建立数据库版本升级前的Hint语法兼容性检查清单，并在测试环境充分验证核心SQL的执行计划。
