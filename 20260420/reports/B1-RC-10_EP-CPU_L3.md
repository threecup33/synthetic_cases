# 应用连接池配置过大导致线程池耗尽与CPU饱和

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `B1-RC-10_EP-CPU_L3` |
| 生成模式 | direct |
| 根因 | B1-RC-10 — 连接数过高致资源争抢 |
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
  - `max_connections` = `800`
  - `thread_pool_size` = `512`
  - `work_mem` = `64MB`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| B1-RC-10 | RC | 连接数过高致资源争抢 | root_cause |
| OB-015 | OB | 活跃线程数达到配置上限 | intermediate |
| OB-014 | OB | 线程池队列积压 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | intermediate |
| OB-017 | OB | load average超过CPU核数 | intermediate |
| OB-016 | OB | CPU使用率持续超过90% | surface |

### 因果边

- **B1-RC-10** → **OB-015**: 应用端连接池配置过大，并发连接请求数超过数据库线程池的`max_connections`或`thread_pool_size`上限，导致所有工作线程被占满。
- **OB-015** → **OB-014**: 所有工作线程被占用后，新的查询请求无法立即获得线程资源，只能在线程池队列中等待，形成积压。
- **OB-014** → **OB-004**: 查询请求在队列中等待线程分配，增加了额外的排队延迟，导致从客户端感知的查询响应时间显著升高。
- **OB-014** → **OB-017**: 大量查询请求在操作系统层面排队等待CPU调度，导致系统负载平均值（Load Average）持续高于CPU物理核心数。
- **OB-017** → **OB-016**: 高负载意味着大量进程（数据库工作线程）处于可运行状态，争抢CPU时间片，导致CPU使用率持续处于高位（超过90%）。

## 误导假设

### 假设 1: B1-RC-01 — 缺少必要索引

- 支持该假设的 OB: OB-004
- 排除证据: 通过`gsql`连接数据库，使用`EXPLAIN (ANALYZE, BUFFERS)`分析几个典型慢查询，发现执行计划中关键查询条件已使用索引扫描（Index Scan），且`dbe_perf.statement`视图中未观察到`OB-001（全表扫描）`现象。同时，检查`dbe_perf.global_stat_all_indexes`确认相关表索引存在且使用率正常。因此排除索引缺失问题。

## 诊断过程

### 告警触发 [T+0m]

监控平台触发CPU使用率告警，显示主库节点CPU使用率持续超过95%，持续时间超过10分钟。同时，业务侧反馈多个应用接口响应缓慢。

**观察到的现象**: OB-016

### 排查过程 [T+5m]

登录主库节点，首先检查操作系统和数据库整体状态。使用`top`命令确认是`gaussdb`进程导致CPU高。然后通过`gsql`连接数据库，检查当前活动会话和资源争用情况。

**观察到的现象**: OB-017, OB-015, OB-004

**执行的命令**:

```sql
top -c -u omm
```

```sql
gsql -p 5432 -d postgres -c "SELECT count(*), state FROM pg_stat_activity WHERE pid <> pg_backend_pid() GROUP BY state;"
```

```sql
gsql -p 5432 -d postgres -c "SELECT datname, usename, application_name, client_addr, state, query FROM pg_stat_activity WHERE state = 'active' ORDER BY xact_start LIMIT 10;"
```

```sql
gsql -p 5432 -d postgres -c "SELECT * FROM dbe_perf.wait_events WHERE wait_status = 'wait' ORDER BY wait_count DESC LIMIT 5;"
```

```sql
gsql -p 5432 -d postgres -c "SELECT schemaname, relname, seq_scan, seq_tup_read, idx_scan FROM pg_stat_user_tables WHERE seq_scan > 1000 ORDER BY seq_tup_read DESC LIMIT 5;"
```

```sql
gsql -p 5432 -d postgres -c "EXPLAIN (ANALYZE, BUFFERS) SELECT * FROM orders WHERE order_date > '2023-12-01' AND status = 'SHIPPED';"
```

**关键发现**: 1. `top`显示系统load average为48（机器为32核）。2. `pg_stat_activity`显示`active`状态的连接数高达490个，接近`max_connections`上限。3. `wait_events`视图未显示明显的锁等待（如`LWLock`）或I/O等待事件。4. 检查几个业务核心表，未发现异常高的全表扫描比例。5. 对慢查询进行`EXPLAIN`分析，确认其使用了合适的索引。

**考虑的假设**: B1-RC-01, B1-RC-10
**排除的假设**: B1-RC-01（排除原因见`red_herrings`部分）

### 根因确认 [T+25m]

聚焦于连接数问题。进一步查询线程池状态和队列深度，并与应用运维团队确认应用部署和连接池配置变更情况。

**确认根因**: B1-RC-10
**证据**: 1. 执行`gsql -c "SELECT sum(waiting) as waiting_in_queue FROM dbe_perf.thread_wait_status;"`，结果显示有超过200个请求在队列中等待。2. 执行`gsql -c "SELECT count(*) FROM pg_stat_activity WHERE state = 'active' AND application_name LIKE '%AppServerPool%';"`，发现超过450个活跃连接来自同一个应用服务（其连接池配置为`maxPoolSize=500`）。3. 与应用团队核实，该应用在告警前刚刚完成扩容，新增了4个实例，但每个实例的连接池配置未相应调低，导致总连接需求飙升至远超过数据库线程池处理能力。这直接导致`OB-015`和`OB-014`，进而引发CPU和负载问题。

### 修复措施

临时限制连接数并优化应用连接池配置。

**修复操作**:

- 1. 紧急联系应用团队，将新扩容实例的连接池`maxPoolSize`从125临时下调至50，并重启应用服务。
- 2. 在数据库端，使用`gsql`执行`SELECT pg_terminate_backend(pid) FROM pg_stat_activity WHERE application_name LIKE '%AppServerPool%' AND state = 'idle' AND state_change < now() - interval '5 min';`，清理部分空闲连接以快速缓解压力。
- 3. 监控`pg_stat_activity`和系统负载，确认活跃连接数下降至300以下，CPU使用率和Load Average逐步恢复正常。
- 4. 与架构师和应用开发团队制定长期规范：应用连接池大小需根据数据库`thread_pool_size`和业务实例数进行严格计算和配置，并建立连接池配置的评审机制。
