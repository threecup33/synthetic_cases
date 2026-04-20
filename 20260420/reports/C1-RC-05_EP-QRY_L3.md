# 报表系统上线后数据库CPU过载导致查询超时

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `C1-RC-05_EP-QRY_L3` |
| 生成模式 | direct |
| 根因 | C1-RC-05 — 大量复杂排序/聚合并发执行 |
| 表象入口 | OB-004 — 查询响应时间异常升高 |
| 入口组 | EP-QRY |
| 复杂度等级 | L3 (score=7) |
| 链路深度 | 4 |
| 涉及 OB 数 | 5 |
| 误导假设数 | 1 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 主备
- 节点数: 2
- 数据库版本: openGauss 5.0.0
- 关键配置:
  - `max_connections` = `500`
  - `thread_pool_attr` = `'16,2,64'`
  - `work_mem` = `16MB`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| C1-RC-05 | RC | 大量复杂排序/聚合并发执行 | root_cause |
| OB-016 | OB | CPU使用率持续超过90% | intermediate |
| OB-017 | OB | load average超过CPU核数 | intermediate |
| OB-014 | OB | 线程池队列积压 | intermediate |
| OB-005 | OB | 语句长时间running无进展 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | surface |

### 因果边

- **C1-RC-05** → **OB-016**: 大量并发执行的复杂排序和聚合操作（如多表JOIN后的ORDER BY、GROUP BY）属于CPU密集型任务，会持续消耗大量CPU周期，导致系统整体CPU使用率飙升并维持在90%以上。
- **OB-016** → **OB-017**: CPU使用率饱和导致大量进程在CPU运行队列中等待调度，系统负载平均值（load average）因此持续超过物理CPU核心数，反映出系统资源严重过载。
- **OB-017** → **OB-014**: 高系统负载导致线程池中的工作线程处理速度变慢，无法及时完成现有任务并释放线程。新到达的查询请求因没有可用线程而被迫在等待队列中积压。
- **OB-014** → **OB-005**: 查询请求在队列中等待分配线程的时间显著增加，导致查询从发起到开始执行的时间间隔变长，在外部观察表现为语句长时间处于‘running’状态但无实际进展。
- **OB-005** → **OB-004**: 语句在队列中等待和在高负载CPU上缓慢执行的累积时间，最终导致从客户端视角观察到的端到端查询响应时间（RT）异常升高，触发应用超时和用户投诉。

## 误导假设

### 假设 1: C1-RC-01 — 大量并发全表扫描

- 支持该假设的 OB: OB-016, OB-017
- 排除证据: 通过检查 `dbe_perf.statement` 视图，发现高CPU消耗的SQL语句执行计划中并未出现大量 `Seq Scan`（全表扫描），而是普遍包含 `Sort` 和 `Aggregate` 算子。同时，使用 `gsql -c "EXPLAIN (ANALYZE, BUFFERS) <高消耗SQL>"` 确认了执行计划以排序和聚合为主，且 `shared_blks_hit` 比例很高，说明数据大多在内存中，并非全表扫描导致的I/O瓶颈进而引发的CPU等待。

## 诊断过程

### 告警触发 [T+0m]

上午10点，DBA收到应用团队告警，称新上线的报表系统多个核心查询出现大面积超时，用户无法正常生成报表。通过监控大盘初步查看，发现数据库主节点查询平均响应时间（P99）从平时的200ms飙升至15秒以上。

**观察到的现象**: OB-004

### 排查过程 [T+5m]

DBA首先登录主库，检查数据库整体状态和等待事件。

**观察到的现象**: OB-018, OB-016, OB-017

**执行的命令**:

```sql
gsql -d postgres -c "SELECT pid, query, state, wait_event_type, wait_event FROM pg_stat_activity WHERE state != 'idle' ORDER BY query_start;"
```

```sql
top -H -p `head -1 /home/omm/data/coordinator/postmaster.pid`
```

**关键发现**: `pg_stat_activity` 显示大量查询处于 `active` 状态，但 `wait_event` 多为 `CPU` 或为空，无明显锁等待。`top` 命令显示 `gaussdb` 进程的多个子线程CPU使用率接近100%，系统 `load average` 达到48（机器为32核）。

**考虑的假设**: C1-RC-01, C1-RC-05
**排除的假设**: C1-RC-01：初步怀疑是大量全表扫描导致，但检查活跃查询的等待事件并非 `IO` 相关，且后续执行计划分析推翻了此假设。

### 根因确认 [T+20m]

为了定位具体消耗CPU的SQL，DBA查询了性能视图并分析了执行计划。同时检查了线程池状态。

**确认根因**: C1-RC-05
**证据**: 1. 查询 `dbe_perf.statement`，按总CPU时间排序：`SELECT query, total_cpu_time, calls FROM dbe_perf.statement ORDER BY total_cpu_time DESC LIMIT 10;`。结果前几名均为涉及多张大表关联、并带有复杂 `GROUP BY ... HAVING ... ORDER BY` 子句的报表查询。
2. 对其中一条SQL执行 `gsql -c "EXPLAIN (ANALYZE, COSTS OFF) <SQL>"`，执行计划显示包含 `Sort` (使用16MB work_mem在内存排序) 和 `HashAggregate` 算子，且实际执行时间中绝大部分消耗在 `Sort` 和 `HashAggregate` 步骤。
3. 检查线程池状态：`gsql -c "SELECT * FROM threadpool_status();"`。结果显示 `waiting_threads` 数量持续增长，达到数十个，而 `total_threads` 已接近配置上限，证实队列积压。
4. 与应用团队确认，报表系统上线后，多个用户同时触发复杂报表查询，并发数约30+。综合证据表明，根因是大量并发执行的复杂排序和聚合操作耗尽了CPU资源。

### 修复措施

采取临时限流和长期优化结合的策略。

**修复操作**:

- 1. 【紧急】通过应用侧或数据库资源管理（如有）对报表查询进行限流，降低并发度。
- 2. 【优化】与开发团队 review 高消耗SQL，对 `GROUP BY` 和 `ORDER BY` 的列组合创建复合索引，将部分排序聚合操作转化为索引扫描，减少CPU消耗。例如：`CREATE INDEX idx_report_agg ON fact_table(dim_id, date_column);`。
- 3. 【调整】在业务低峰期，评估并适当调整 `work_mem` 参数，确保复杂排序能在内存中完成，避免溢出到磁盘（temp files）引入额外I/O延迟。
- 4. 【监控】将高CPU消耗的SQL加入日常监控，并考虑使用物化视图预计算部分聚合结果。
