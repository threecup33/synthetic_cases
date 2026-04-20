# 高并发分析查询因并行度配置过高导致系统资源争抢与响应时间飙升

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `B1-RC-09_EP-QRY_L2` |
| 生成模式 | direct |
| 根因 | B1-RC-09 — 并行查询配置不当 |
| 表象入口 | OB-004 — 查询响应时间异常升高 |
| 入口组 | EP-QRY |
| 复杂度等级 | L2 (score=4) |
| 链路深度 | 3 |
| 涉及 OB 数 | 3 |
| 误导假设数 | 0 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 主备
- 节点数: 2
- 数据库版本: openGauss 5.0.0
- 关键配置:
  - `max_connections` = `1000`
  - `shared_buffers` = `16GB`
  - `work_mem` = `64MB`
  - `max_parallel_workers_per_gather` = `8`
  - `max_parallel_workers` = `32`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| B1-RC-09 | RC | 并行查询配置不当 | root_cause |
| OB-016 | OB | CPU使用率持续超过90% | intermediate |
| OB-028 | OB | 磁盘I/O等待率高（await持续高） | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | surface |

### 因果边

- **B1-RC-09** → **OB-016**: 并行查询配置过高（max_parallel_workers_per_gather）导致单个查询启动过多并行工作进程，这些进程同时执行全表扫描或索引扫描，争抢CPU资源，使得系统CPU使用率持续处于高位。
- **B1-RC-09** → **OB-028**: 大量并行工作进程同时进行数据扫描，产生高并发随机I/O请求，超出底层存储设备的处理能力，导致磁盘I/O队列堆积，平均等待时间（await）显著升高。
- **OB-016** → **OB-004**: CPU资源饱和导致查询执行过程中的计算任务（如数据过滤、聚合、排序）排队等待CPU时间片，显著增加了查询的总体执行时间。
- **OB-028** → **OB-004**: 磁盘I/O等待时间高，导致数据页读取操作延迟，查询执行过程中需要频繁等待I/O完成，从而大幅延长了查询的响应时间。

## 诊断过程

### 告警触发 [T+0m]

业务应用监控告警，多个关键分析型报表查询响应时间从平时的秒级飙升至分钟级，部分查询超时，用户投诉系统卡顿。通过gsql连接数据库，在dbe_perf.session_history中观察到相关查询的执行时间（duration）异常增长。

**观察到的现象**: OB-004

### 排查过程 [T+10m]

首先检查系统资源使用情况。使用操作系统命令（top, iostat）和数据库视图进行排查。

**观察到的现象**: OB-016, OB-028, OB-004

**执行的命令**:

```sql
top -b -n 1 | head -20
```

```sql
iostat -x 1 5
```

```sql
gsql -d postgres -c "SELECT pid, query, state, duration/1000 as duration_sec FROM dbe_perf.session_info WHERE state='active' AND query LIKE '%报表%' ORDER BY duration DESC LIMIT 5;"
```

```sql
gsql -d postgres -c "SELECT datname, usename, application_name, client_addr, state, count(*) FROM dbe_perf.session_info GROUP BY 1,2,3,4,5 ORDER BY count DESC;"
```

**关键发现**: 1. 操作系统显示数据库主节点CPU使用率持续在95%以上，load average达到24（系统为16核）。2. iostat显示数据盘（/dev/sdb）的await指标持续在100ms以上，util接近100%。3. 数据库活动会话中，有多个长时间运行的复杂分析查询，其执行计划显示使用了并行扫描（Parallel Seq Scan）。4. 连接数正常，未达到上限。

**考虑的假设**: B1-RC-01, B1-RC-04, B1-RC-10, B1-RC-09
**排除的假设**: B1-RC-01（缺少必要索引）：检查慢查询的执行计划，发现主要表扫描已使用索引，且执行计划未建议新建索引。, B1-RC-04（work_mem不足致磁盘排序）：检查执行计划，未发现明显的磁盘排序（temp file）操作。通过`gsql -c 'SHOW work_mem;'`确认配置为64MB，对于当前查询规模基本足够。, B1-RC-10（连接数过高致资源争抢）：活动会话数约200，远低于max_connections(1000)，且非所有会话都在执行高负载查询，排除单纯连接数问题。

### 根因确认 [T+25m]

聚焦于并行查询。检查慢查询的详细执行计划和数据库并行相关参数。

**确认根因**: B1-RC-09
**证据**: 1. 使用`EXPLAIN (ANALYZE, VERBOSE) `分析一个典型慢查询，发现其`Gather`节点启动了8个并行工作进程（Workers Planned: 8）。每个工作进程都在进行全表或大范围索引扫描。2. 查询数据库参数：`gsql -c 'SHOW max_parallel_workers_per_gather;'` 结果为8，`gsql -c 'SHOW max_parallel_workers;'` 结果为32。3. 同时有多个此类查询并发执行，导致瞬间启动的并行工作进程数（8 workers/query * N queries）可能接近或超过`max_parallel_workers`，并与系统其他任务争抢CPU和I/O资源。4. 结合之前观察到的OB-016（CPU高）和OB-028（I/O等待高），确认是过高的并行度配置在并发场景下引发了系统级资源争抢，进而导致单个查询响应时间恶化。

### 修复措施

动态调整并行查询参数，并优化相关查询。

**修复操作**:

- 在业务低峰期，使用gsql执行：`ALTER SYSTEM SET max_parallel_workers_per_gather = 2;` 以降低单个查询的并行度。
- 重载配置：`SELECT pg_reload_conf();`
- 建议开发团队对部分非常庞大的报表查询，在语句级使用`SET max_parallel_workers_per_gather = 1;` 或 `SET parallel_setup_cost = 1000000;` 来禁用或提高并行查询启动成本，避免影响其他并发任务。
- 监控调整后的系统资源（CPU, I/O await）和查询响应时间，确认问题得到缓解。
