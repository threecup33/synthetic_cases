# 复杂报表查询并发激增导致线程池队列积压

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `C1-RC-05_EP-THR_L3` |
| 生成模式 | direct |
| 根因 | C1-RC-05 — 大量复杂排序/聚合并发执行 |
| 表象入口 | OB-014 — 线程池队列积压 |
| 入口组 | EP-THR |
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
  - `max_active_statements` = `100`
  - `thread_pool_attr` = `'16,2,64'`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| C1-RC-05 | RC | 大量复杂排序/聚合并发执行 | root_cause |
| OB-016 | OB | CPU使用率持续超过90% | intermediate |
| OB-017 | OB | load average超过CPU核数 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | intermediate |
| OB-005 | OB | 语句长时间running无进展 | intermediate |
| OB-014 | OB | 线程池队列积压 | surface |

### 因果边

- **C1-RC-05** → **OB-016**: 大量并发执行的复杂排序（ORDER BY）和聚合（GROUP BY）操作是CPU密集型任务，会持续占用CPU计算资源，导致系统整体CPU使用率飙升。
- **OB-016** → **OB-017**: CPU使用率持续高位导致大量进程处于可运行状态，排队等待CPU时间片，系统负载平均值（load average）因此持续超过物理CPU核心数。
- **OB-017** → **OB-004**: 高系统负载导致CPU调度延迟增加，每个查询获取CPU时间片的时间变长，整体查询执行时间显著增加，表现为响应时间异常升高。
- **OB-004** → **OB-005**: 查询执行时间异常延长，使得大量查询长时间处于‘active’状态，从用户角度看，这些语句长时间运行且无进展。
- **OB-005** → **OB-014**: 大量活跃查询长时间占用线程池中的工作线程，导致新到达的客户端连接请求无法立即分配到工作线程，只能在队列中等待，形成线程池队列积压。

## 误导假设

### 假设 1: C1-RC-01 — 大量并发全表扫描

- 支持该假设的 OB: OB-016, OB-017
- 排除证据: 通过查询 dbe_perf.statement 视图，发现高CPU消耗的TOP SQL语句执行计划中均包含‘Sort’和‘Aggregate’算子，且扫描行数远小于表总行数，说明主要消耗在排序聚合计算而非全表扫描的I/O上。同时，使用 `gs_checkperf -i PM -U omm` 检查I/O性能，发现磁盘读吞吐和IOPS并未达到瓶颈，排除了大量全表扫描导致CPU高的假设。

## 诊断过程

### 告警触发 [T+0m]

监控系统告警显示，业务应用连接数据库时频繁出现连接超时。通过CM管理界面查看，发现CN节点（Coordinator Node）的线程池状态显示‘queueing’连接数持续超过50，而活跃线程数已达到配置上限（64）。

**观察到的现象**: OB-014

### 排查过程 [T+5m]

登录问题CN节点，首先检查系统资源状态和当前活动会话。

**观察到的现象**: OB-016, OB-017, OB-018, OB-005

**执行的命令**:

```sql
top -n 1 -b
```

```sql
gsql -d postgres -p 25308 -c "SELECT count(*), state FROM pg_stat_activity WHERE pid <> pg_backend_pid() GROUP BY state;"
```

```sql
gsql -d postgres -p 25308 -c "SELECT * FROM dbe_perf.thread_wait_status WHERE node_name = 'cn_5001';"
```

```sql
gsql -d postgres -p 25308 -c "SELECT query, state, duration FROM pg_stat_activity WHERE state = 'active' ORDER BY duration DESC LIMIT 10;"
```

**关键发现**: 1. top命令显示CPU使用率98%，load average为24（机器为16核）。2. pg_stat_activity显示有超过40个‘active’状态的会话。3. thread_wait_status显示大部分线程状态为‘running’，而非等待I/O或锁。4. 活跃时间最长的SQL均为涉及多表关联、分组排序的报表类查询。

**考虑的假设**: C1-RC-01, C1-RC-05
**排除的假设**: C1-RC-01：初步怀疑是全表扫描导致，但通过检查执行计划和I/O指标排除了此假设。

### 根因确认 [T+20m]

深入分析高消耗SQL的执行细节和资源使用模式。

**确认根因**: C1-RC-05
**证据**: 使用 `gsql -d postgres -p 25308 -c "EXPLAIN (ANALYZE, COSTS OFF) ..."` 分析TOP 5长耗时SQL。所有计划均显示大量时间消耗在‘Sort’（占用work_mem内存排序）和‘HashAggregate’算子。同时，查询 `dbe_perf.statement` 历史视图，发现在告警前15分钟，同类复杂报表查询的并发执行数量从平时的5-10个突然增加到30个以上。这些查询每个都需要在内存或临时磁盘上进行大规模数据排序和哈希聚合计算，是纯粹的CPU密集型负载。并发激增直接耗尽了CPU资源。

### 修复措施

临时限流并优化查询，长期调整资源规划和查询调度。

**修复操作**:

- 1. 紧急与应用团队沟通，暂时停止非关键的报表任务，降低并发度。
- 2. 对核心报表SQL，建议业务方增加查询条件过滤，减少排序聚合的数据量。
- 3. 评估并调整 `work_mem` 参数，确保简单排序能在内存完成，避免不必要的temp file I/O加重负担。
- 4. 建议业务系统引入查询队列或异步报告生成机制，避免高峰时段并发执行大量复杂查询。
