# 并行查询配置过高引发全表扫描风暴，导致磁盘I/O饱和

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `B1-RC-09_EP-DIO_L3` |
| 生成模式 | direct |
| 根因 | B1-RC-09 — 并行查询配置不当 |
| 表象入口 | OB-028 — 磁盘I/O等待率高（await持续高） |
| 入口组 | EP-DIO |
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
  - `max_worker_processes` = `128`
  - `max_parallel_workers` = `96`
  - `max_parallel_workers_per_gather` = `16`
  - `work_mem` = `16MB`
  - `shared_buffers` = `32GB`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| B1-RC-09 | RC | 并行查询配置不当 | root_cause |
| OB-001 | OB | 全表扫描（Seq Scan） | intermediate |
| OB-002 | OB | 磁盘排序/Hash溢出（temp files生成） | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | intermediate |
| OB-016 | OB | CPU使用率持续超过90% | intermediate |
| OB-028 | OB | 磁盘I/O等待率高（await持续高） | surface |

### 因果边

- **B1-RC-09** → **OB-001**: 并行查询配置不当（max_parallel_workers_per_gather 设置过高），导致优化器为大量中等规模表选择了并行全表扫描计划，而非更高效的索引扫描。
- **OB-001** → **OB-002**: 大量并发执行的并行全表扫描操作，其子进程在排序或Hash连接阶段，由于每个进程分配的 work_mem 有限，导致大量中间结果溢出到磁盘，生成大量临时文件（temp files）。
- **OB-002** → **OB-004**: 磁盘排序和Hash溢出导致查询执行时间显著增加，因为磁盘I/O速度远慢于内存操作，使得原本应较快的查询响应时间异常升高。
- **OB-002** → **OB-016**: 大量并行查询进程同时运行，每个进程都消耗CPU资源进行数据扫描和计算，导致系统整体CPU使用率持续超过90%。
- **OB-016** → **OB-028**: 高CPU使用率导致系统处理I/O中断和调度I/O请求的能力下降，同时大量并发查询产生的磁盘I/O请求（包括临时文件读写和数据页读取）在存储队列中堆积，使得磁盘I/O等待时间（await）持续升高。
- **OB-004** → **OB-028**: 查询响应时间升高是I/O等待时间长的直接表现，慢查询持续运行，不断产生新的I/O请求，加剧了磁盘I/O队列的拥塞和等待时间。

## 误导假设

### 假设 1: B1-RC-01 — 缺少必要索引

- 支持该假设的 OB: OB-001
- 排除证据: DBA通过 gsql 连接到数据库，使用 `\d+` 检查了慢查询涉及的核心业务表，确认相关查询字段上已存在合适的B-tree索引。进一步使用 `EXPLAIN (ANALYZE, BUFFERS)` 分析慢查询语句，发现执行计划中确实显示了索引扫描（Index Scan）选项，但优化器最终选择了并行全表扫描（Parallel Seq Scan），这表明问题并非缺少索引，而是优化器在并行计划成本估算上出现了偏差。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发告警，显示数据库服务器磁盘I/O等待时间（await）持续超过200ms（阈值50ms），同时业务侧反馈多个关键查询响应缓慢。

**观察到的现象**: OB-028, OB-004

### 排查过程 [T+10m]

DBA登录服务器，首先使用 `iostat -x 1` 确认磁盘 await 指标持续高位。随后连接到数据库，检查当前活跃会话。

**观察到的现象**: OB-018, OB-016

**执行的命令**:

```sql
iostat -x 1
```

```sql
gsql -d postgres -c "SELECT pid, query, state, wait_event_type, wait_event FROM dbe_perf.session WHERE state='active';"
```

**关键发现**: 发现大量会话状态为 'active'，执行着类似的业务报表查询，等待事件多为 'DataFileRead'。同时 `top` 命令显示数据库进程CPU使用率超过95%。

**考虑的假设**: B1-RC-01

### 排查过程 [T+25m]

针对一个典型的慢查询进行深入分析，怀疑是否因缺少索引导致全表扫描。

**观察到的现象**: OB-001, OB-002, OB-026

**执行的命令**:

```sql
gsql -d mydb -c "EXPLAIN (ANALYZE, BUFFERS, VERBOSE) SELECT /* 具体报表查询 */ FROM large_table WHERE create_date > '2024-01-01' GROUP BY ... ORDER BY ... LIMIT 100;"
```

**关键发现**: 执行计划显示优化器选择了 `Gather Motion` 下带 `Parallel Seq Scan`，扫描了数千万行。检查表结构确认 `create_date` 字段有索引。但计划中并行度为8，每个工作进程的 work_mem 不足，导致有 `Sort Method: external merge Disk: xxxkB` 的提示，表明发生了磁盘排序。同时，`df` 检查发现 `$GAUSSLOG/pg_tmp` 目录空间使用率快速增长。

**考虑的假设**: B1-RC-01, B1-RC-04
**排除的假设**: B1-RC-01 (理由见 red_herrings)

### 根因确认 [T+40m]

进一步分析为何优化器放弃索引扫描而选择并行全表扫描。检查数据库参数配置，并与正常时期的执行计划历史对比。

**执行的命令**:

```sql
gsql -d postgres -c "SHOW max_parallel_workers_per_gather;"
```

```sql
gsql -d postgres -c "SHOW parallel_tuple_cost;"
```

```sql
gsql -d postgres -c "SHOW parallel_setup_cost;"
```

**确认根因**: B1-RC-09
**证据**: 发现 `max_parallel_workers_per_gather` 被设置为16，而该集群每个DN的CPU核数为8。过高的并行度设置，加上默认的 `parallel_tuple_cost` 和 `parallel_setup_cost` 参数，使得优化器低估了并行全表扫描的成本，高估了其收益，从而为大量本应使用索引扫描的中等规模查询生成了并行全表扫描计划。大量并发查询同时执行此类计划，瞬间耗尽了CPU和I/O资源，并产生大量临时文件，最终导致磁盘I/O等待队列饱和。

### 修复措施

临时降低并行度配置，并优化相关查询。

**修复操作**:

- 在业务低峰期，使用 gsql 执行 `ALTER SYSTEM SET max_parallel_workers_per_gather TO 4;` 并 `SELECT pg_reload_conf();` 动态调整参数。
- 对于关键报表查询，在应用层使用 `SET max_parallel_workers_per_gather = 0;` 在会话级强制禁用并行，或使用 `/*+ no_parallel(t) */` 提示（如果版本支持）。
- 根据业务负载和硬件资源（CPU核数、磁盘IOPS），重新评估并制定合理的 `max_parallel_workers_per_gather`、`work_mem` 等参数值。
- 清理临时文件目录：`rm -f $GAUSSLOG/pg_tmp/*`（确认无活动查询后）。
