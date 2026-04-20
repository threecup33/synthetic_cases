# Autovacuum进程CPU占用过高导致线程池队列积压

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `C1-RC-03_EP-THR_L3` |
| 生成模式 | direct |
| 根因 | C1-RC-03 — autovacuum进程CPU占用过高 |
| 表象入口 | OB-014 — 线程池队列积压 |
| 入口组 | EP-THR |
| 复杂度等级 | L2 (score=7) |
| 链路深度 | 4 |
| 涉及 OB 数 | 5 |
| 误导假设数 | 1 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 主备
- 节点数: 3
- 数据库版本: openGauss 5.0.0
- 关键配置:
  - `max_connections` = `1000`
  - `thread_pool_workers` = `64`
  - `autovacuum` = `on`
  - `autovacuum_max_workers` = `6`
  - `autovacuum_vacuum_cost_limit` = `200`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| C1-RC-03 | RC | autovacuum进程CPU占用过高 | root_cause |
| OB-016 | OB | CPU使用率持续超过90% | intermediate |
| OB-017 | OB | load average超过CPU核数 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | intermediate |
| OB-005 | OB | 语句长时间running无进展 | intermediate |
| OB-014 | OB | 线程池队列积压 | surface |

### 因果边

- **C1-RC-03** → **OB-016**: autovacuum worker进程持续高CPU扫描死元组、更新索引和清理页面，导致系统整体CPU使用率持续高位。
- **OB-016** → **OB-017**: CPU资源被autovacuum进程大量占用，导致系统负载队列中等待CPU调度的进程数增加，load average指标超过物理CPU核数。
- **OB-017** → **OB-004**: 高系统负载导致用户查询进程的CPU时间片被严重挤占，查询执行速度变慢，响应时间（RT）异常升高。
- **OB-004** → **OB-005**: 查询响应时间变慢导致单个查询执行时间变长，在pg_stat_activity视图中表现为大量查询长时间处于‘active’状态，看似无进展。
- **OB-005** → **OB-014**: 大量活跃查询长时间占用线程池中的工作线程，导致新到达的客户端连接请求无法立即分配到工作线程，只能在队列中等待，形成积压。

## 误导假设

### 假设 1: C1-RC-01 — 大量并发全表扫描

- 支持该假设的 OB: OB-016, OB-017, OB-004
- 排除证据: 通过gsql连接数据库，查询dbe_perf.session_stat视图，发现当前活跃会话中执行计划类型为‘Seq Scan’的会话占比很低。同时，查询pg_stat_statements（若启用）或dbe_perf.statement，未发现大量消耗IO的扫描语句。结合操作系统监控，高CPU进程主要为postgres子进程，而非大量用户查询进程，因此排除业务SQL全表扫描导致CPU高的假设。

## 诊断过程

### 告警触发 [T+0m]

监控系统告警显示数据库主节点线程池队列积压超过阈值，大量应用连接请求超时或被拒绝。通过gsql尝试连接，响应缓慢。

**观察到的现象**: OB-014

### 排查过程 [T+5m]

登录数据库主节点，首先检查系统资源状态和数据库活跃会话。

**观察到的现象**: OB-016, OB-017, OB-005

**执行的命令**:

```sql
top -c -u omm
```

```sql
gsql -p 26000 -d postgres -c "SELECT count(*), state FROM dbe_perf.session_stat WHERE pid != pg_backend_pid() GROUP BY state;"
```

```sql
gsql -p 26000 -d postgres -c "SELECT datname, usename, application_name, state, query FROM dbe_perf.session_stat WHERE state = 'active' ORDER BY query_start LIMIT 10;"
```

**关键发现**: 1. top命令显示多个postgres进程CPU使用率合计超过95%，load average达到16（机器为8核）。2. 数据库内大量会话状态为‘active’，但查询的SQL多为简单查询，执行时间却很长。3. 观察到有多个会话的query字段显示为‘autovacuum: VACUUM ...’。

**考虑的假设**: C1-RC-01, C1-RC-03
**排除的假设**: C1-RC-01 - 通过检查活跃会话的查询语句和执行计划，未发现大量并发全表扫描的证据。高CPU进程主要为autovacuum worker。

### 根因确认 [T+20m]

深入分析autovacuum活动，确认其是CPU高消耗的源头，并追溯其触发原因。

**确认根因**: C1-RC-03
**证据**: 1. 查询dbe_perf.autovacuum视图，发现多个表（特别是几个频繁更新的大表）正在同时被autovacuum处理，且已运行超过1小时。2. 查询这些表的死元组情况：`SELECT schemaname, relname, n_live_tup, n_dead_tup, last_autovacuum FROM pg_stat_all_tables WHERE n_dead_tup > 10000 ORDER BY n_dead_tup DESC;` 结果显示死元比例极高（超过50%）。3. 检查参数：`show autovacuum_vacuum_cost_limit;` 值为200（默认值）。在CPU资源充足但I/O能力一般的环境下，此限制值过低，导致autovacuum进程为避免超过I/O成本限制，采取‘休眠-工作’模式，但因其计算和内存操作（如索引清理）不受此限制，在休眠间隙仍持续消耗CPU进行逻辑处理，形成了‘低效但高CPU占用’的清理模式，长时间无法完成清理任务，持续霸占CPU。

### 修复措施

临时缓解线程池压力并调整autovacuum参数，长期需优化业务写入模式。

**修复操作**:

- 1. 临时措施：在业务低峰期，通过gsql手动执行`VACUUM (VERBOSE, ANALYZE) <问题最严重的表名>;`，快速清理部分死元组，减轻autovacuum压力。
- 2. 参数调整：使用gs_guc reload动态调整`autovacuum_vacuum_cost_limit`至2000，允许autovacuum进程更高效地利用I/O，从而缩短其运行时间，降低总体CPU占用。
- 3. 监控调整后autovacuum进程CPU使用率下降，线程池队列积压逐渐缓解。
- 4. 建议业务方优化批量更新逻辑，避免产生过多死元组，并考虑定期在维护窗口对核心大表进行手动VACUUM FULL。
