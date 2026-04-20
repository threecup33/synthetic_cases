# 连接池配置不当引发资源争抢，导致I/O等待激增

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `B1-RC-10_EP-DIO_L3` |
| 生成模式 | direct |
| 根因 | B1-RC-10 — 连接数过高致资源争抢 |
| 表象入口 | OB-028 — 磁盘I/O等待率高（await持续高） |
| 入口组 | EP-DIO |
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
  - `shared_buffers` = `16GB`
  - `work_mem` = `64MB`
  - `thread_pool_size` = `512`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| B1-RC-10 | RC | 连接数过高致资源争抢 | root_cause |
| OB-015 | OB | 活跃线程数达到配置上限 | intermediate |
| OB-014 | OB | 线程池队列积压 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | intermediate |
| OB-001 | OB | 全表扫描（Seq Scan） | intermediate |
| OB-028 | OB | 磁盘I/O等待率高（await持续高） | surface |

### 因果边

- **B1-RC-10** → **OB-015**: 应用连接池配置过大，并发连接请求超过数据库max_connections限制，导致活跃会话数达到上限，新连接无法立即获取数据库服务线程。
- **OB-015** → **OB-014**: 活跃线程数达到上限后，新到达的查询请求无法被立即处理，只能在数据库的线程池队列中排队等待，导致队列积压。
- **OB-014** → **OB-004**: 查询在队列中长时间等待，从进入队列到开始执行的延迟显著增加，导致整体查询响应时间（RT）异常升高。
- **OB-004** → **OB-001**: 部分查询因等待超时或应用重试机制，在最终获得执行机会时，其执行计划可能因统计信息未及时更新或优化器在高压下决策变化，退化为全表扫描。
- **OB-001** → **OB-028**: 大量并发执行的全表扫描需要从磁盘读取大量数据页，远超shared_buffers的缓存能力，产生密集的物理I/O请求，导致磁盘I/O等待队列变长，await指标持续升高。

## 误导假设

### 假设 1: B1-RC-01 — 缺少必要索引

- 支持该假设的 OB: OB-001, OB-004
- 排除证据: 通过 gsql 连接数据库，对响应慢的典型查询执行 EXPLAIN (ANALYZE, BUFFERS)，发现其执行计划在业务低峰期（连接数正常时）能正确使用索引，且相关表上的索引在 pg_stat_all_indexes 中 idx_scan 计数正常。使用 `SELECT schemaname, tablename, indexname FROM pg_indexes WHERE tablename = '目标表名';` 确认索引存在。问题仅在连接数激增的高峰期出现，表明是资源争抢导致的执行计划退化，而非索引缺失。

## 诊断过程

### 告警触发 [T+0m]

监控平台触发磁盘I/O await持续高于100ms的告警，告警对象为主库节点。同时，业务侧反馈多个核心应用接口响应缓慢，部分请求超时。

**观察到的现象**: OB-028

### 排查过程 [T+5m]

登录主库节点，首先检查操作系统和数据库整体状态。使用iostat确认磁盘await指标异常。然后检查数据库内部活动。

**观察到的现象**: OB-015, OB-028

**执行的命令**:

```sql
iostat -x 1 5
```

```sql
gsql -p 5432 -d postgres -c "SELECT count(*) FROM pg_stat_activity WHERE state='active';"
```

**关键发现**: iostat显示sdb磁盘await持续在150ms以上，util接近100%。数据库活跃会话数达到780，接近max_connections(800)上限。

**考虑的假设**: B1-RC-01, B1-RC-10
**排除的假设**: B1-RC-01 (排查过程见red_herrings)

### 根因确认 [T+15m]

深入分析连接和线程池状态，并追踪慢查询的执行计划。

**确认根因**: B1-RC-10
**证据**: 1. 查询 `SELECT * FROM dbe_perf.thread_wait_status;` 显示大量线程状态为‘waiting in thread pool’。
2. 查询 `SELECT schemaname, relname, seq_scan, seq_tup_read FROM pg_stat_all_tables WHERE seq_scan > 1000 ORDER BY seq_tup_read DESC LIMIT 5;` 发现几个大表的全表扫描行数在告警期间激增。
3. 与应用团队核实，确认在告警发生前，某新上线服务错误地将数据库连接池最大连接数设置为600，叠加原有应用连接，总并发连接请求峰值远超数据库max_connections及线程池容量。这导致线程池满，查询排队（OB-014），响应时间变长（OB-004），部分查询在高压下执行计划退化为全表扫描（OB-001），最终引发密集磁盘读I/O（OB-028）。

### 修复措施

临时限流并修正应用配置。

**修复操作**:

- 1. 紧急联系应用团队，对问题服务进行降级，临时降低其连接池大小。
- 2. 在数据库端，使用 `gsql -c \"SELECT pg_terminate_backend(pid) FROM pg_stat_activity WHERE application_name='问题服务名' AND pid <> pg_backend_pid();\"` 清理部分现有连接以快速缓解线程池压力。
- 3. 指导应用团队将连接池最大连接数修正为合理值（如50），并优化连接复用策略。
- 4. 建议后续评估调整数据库的thread_pool_size和max_connections参数，并设置连接数监控告警。
