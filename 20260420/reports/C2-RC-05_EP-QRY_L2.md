# 业务高峰时段并发报表查询引发内存耗尽与I/O争抢导致响应时间飙升

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `C2-RC-05_EP-QRY_L2` |
| 生成模式 | direct |
| 根因 | C2-RC-05 — 大量并发hash join同时持有内存 |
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
  - `work_mem` = `64MB`
  - `shared_buffers` = `16GB`
  - `max_connections` = `1000`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| C2-RC-05 | RC | 大量并发hash join同时持有内存 | root_cause |
| OB-020 | OB | OS swap使用率持续上升 | intermediate |
| OB-028 | OB | 磁盘I/O等待率高（await持续高） | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | surface |

### 因果边

- **C2-RC-05** → **OB-020**: 多个并发查询同时执行 Hash Join 操作，每个 Hash Join 根据其输入数据大小在 work_mem 内构建哈希表，导致进程总内存需求急剧增加，超出物理内存容量，操作系统被迫将部分内存页交换（swap）到磁盘以维持运行，引发 swap 使用率持续上升。
- **OB-020** → **OB-028**: 由于大量内存页被交换到磁盘，当数据库进程需要访问这些数据时，会产生大量的缺页中断（page fault），需要从磁盘 swap 分区读取数据。同时，正常的数据库 I/O（如数据页读取、WAL 写入）与 swap I/O 产生严重争抢，导致磁盘 I/O 队列变长，平均等待时间（await）持续处于高位。
- **OB-028** → **OB-004**: 磁盘 I/O 等待时间（await）持续高位，意味着所有依赖磁盘 I/O 的操作（包括数据页读取、临时文件读写、WAL 写入等）都变得异常缓慢。这直接导致 SQL 查询的执行时间大幅增加，表现为查询响应时间异常升高，甚至触发应用端的超时。

## 诊断过程

### 告警触发 [T+0m]

上午10:00业务高峰时段，监控系统告警显示核心报表接口平均响应时间从正常的2秒飙升至30秒以上，大量请求超时，用户投诉激增。通过gsql连接到数据库，执行简单查询也感觉明显卡顿。

**观察到的现象**: OB-004

### 排查过程 [T+5m]

首先检查数据库活动会话和资源使用情况。

**观察到的现象**: OB-020, OB-028

**执行的命令**:

```sql
gsql -d postgres -c "SELECT pid, query_start, state, query FROM dbe_perf.session_history WHERE state='active' ORDER BY query_start LIMIT 20;"
```

```sql
gsql -d postgres -c "SELECT * FROM dbe_perf.session_memory_detail ORDER BY used_memory DESC LIMIT 10;"
```

```sql
top -b -n 1 | head -20
```

```sql
vmstat 2 5
```

```sql
iostat -x 2 5
```

**关键发现**: 发现大量活跃会话在执行包含多表关联的复杂报表查询。`session_memory_detail` 显示多个会话的 `used_memory` 高达数百MB。操作系统层面，`top` 显示 GaussDB 进程总内存占用接近物理内存总量（32GB），`vmstat` 显示 `si`（swap in）和 `so`（swap out）持续非零，且 `swap` 使用率在缓慢增长。`iostat` 显示数据盘（`/dev/sdb`）的 `await` 指标持续在100ms以上，远高于平时的5ms。

**考虑的假设**: C2-RC-02, C4-RC-01, C2-RC-05
**排除的假设**: C2-RC-02 (work_mem过大致并发内存消耗)：虽然work_mem配置为64MB，但检查发现实际并发执行的复杂查询数量并未达到理论上的内存消耗峰值（1000*64MB）。进一步分析执行计划是关键。, C4-RC-01 (随机读负载突增)：iostat显示读写均高，且%util未达100%，并非纯粹的随机读突增。swap活动是导致I/O高的重要原因。

### 根因确认 [T+20m]

深入分析慢查询的执行计划，确认内存消耗的主要来源。

**确认根因**: C2-RC-05
**证据**: 对几个典型慢查询使用 `EXPLAIN (ANALYZE, BUFFERS)` 分析执行计划。发现多个查询的执行计划中都包含 `Hash Join`，且 `Hash` 步骤的 `Peak Memory` 显示每个哈希表占用约 200-300MB。例如：`Hash (peak_memory: 275MB)`。结合 `dbe_perf.session_memory_detail` 的观察，确认有近20个并发会话同时处于 Hash Join 的执行阶段。计算总内存需求：20 * 275MB ≈ 5.5GB（仅哈希表），叠加其他内存开销，迅速挤占了所有物理内存，触发系统 swap。Swap 活动与数据库 I/O 叠加，导致磁盘 await 飙升，进而所有查询变慢。

### 修复措施

临时缓解与长期优化。

**修复操作**:

- 【临时】通过管理命令（`SELECT pg_terminate_backend(pid) FROM dbe_perf.session_history WHERE application_name LIKE '%Report%' AND state='active';`）终止部分正在执行的报表查询，快速降低内存压力和I/O负载。
- 【优化】与开发团队评审报表SQL，对关联条件字段增加索引，将部分 Hash Join 转化为效率更高的 Nested Loop 或 Merge Join，从根本上减少单查询内存占用。
- 【调参】评估后，在业务低峰期将 `work_mem` 从 64MB 适度下调至 32MB，并设置 `statement_mem` 对特定报表会话进行限制，防止单个查询过度消耗内存。
- 【限流】在应用层配置报表查询的并发队列，避免在高峰时段过多内存密集型查询同时执行。
