# GaussDB主节点因内存泄漏与慢查询积压共同触发OOM

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `C2-RC-04_EP-MEM_L4` |
| 生成模式 | direct |
| 根因 | C2-RC-04 — 进程动态内存持续增长未释放 |
| 表象入口 | OB-019 — OOM Killer触发 |
| 入口组 | EP-MEM |
| 复杂度等级 | L3 (score=11) |
| 链路深度 | 5 |
| 涉及 OB 数 | 7 |
| 误导假设数 | 2 |
| 根因汇聚数 | 2 |

## 环境信息

- 集群类型: 主备
- 节点数: 2
- 数据库版本: GaussDB 6.0
- 关键配置:
  - `shared_buffers` = `16GB`
  - `work_mem` = `64MB`
  - `max_connections` = `500`
  - `thread_pool_workers` = `64`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| C2-RC-04 | RC | 进程动态内存持续增长未释放 | root_cause |
| B4-RC-02 | RC | 大量慢查询长期占用线程 | root_cause |
| OB-003 | OB | 执行计划发生突变 | intermediate |
| OB-001 | OB | 全表扫描（Seq Scan） | intermediate |
| OB-005 | OB | 语句长时间running无进展 | intermediate |
| OB-014 | OB | 线程池队列积压 | intermediate |
| OB-022 | OB | 进程other内存使用率高 | intermediate |
| OB-020 | OB | OS swap使用率持续上升 | intermediate |
| OB-019 | OB | OOM Killer触发 | surface |

### 因果边

- **C2-RC-04** → **OB-022**: 数据库后端进程（如 gaussdb）因内存泄漏或内存上下文管理问题，导致其私有内存（非 shared_buffers）持续增长，无法被释放，表现为进程的‘other’内存使用率不断攀升。
- **B4-RC-02** → **OB-003**: 由于统计信息滞后或数据分布变化，导致优化器为某些关键业务查询生成了错误的执行计划。
- **OB-003** → **OB-001**: 错误的执行计划导致原本可以使用索引的查询退化为全表扫描，大幅增加了数据访问量。
- **OB-001** → **OB-005**: 全表扫描涉及大量数据页的读取和处理，导致查询执行时间显著延长，在监控中表现为语句长时间处于 running 状态。
- **OB-005** → **OB-014**: 大量慢查询长时间占用数据库工作线程，导致新的连接请求无法立即获得线程资源，只能在队列中等待，形成线程池队列积压。
- **OB-022** → **OB-020**: 单个数据库进程的私有内存持续增长，消耗了大量物理内存。当物理内存不足时，操作系统开始将不活跃的内存页交换（swap）到磁盘，导致 swap 使用率持续上升。
- **OB-014** → **OB-020**: 线程池队列积压意味着大量活跃会话及其关联的内存上下文（如排序、hash表、结果集缓存）无法及时释放，加剧了整体内存压力，进一步促使操作系统进行内存交换。
- **OB-020** → **OB-019**: 当 swap 被大量使用且物理内存耗尽时，操作系统内核的 OOM Killer 被触发，选择占用内存大的进程（通常是出问题的 gaussdb 进程）进行强制终止，以回收内存。

## 误导假设

### 假设 1: C2-RC-01 — shared_buffers配置过高挤占OS cache

- 支持该假设的 OB: OB-020, OB-019
- 排除证据: 通过 gsql 连接数据库，查询 `SHOW shared_buffers;` 显示配置为 16GB。服务器总内存为 64GB。计算得出 shared_buffers 占比约为 25%，处于合理范围（通常建议 25%-40%）。同时，使用 `free -h` 命令观察，发现 `buff/cache` 列仍有较大空间，并非被完全挤占。因此排除此假设。

### 假设 2: C2-RC-02 — work_mem过大致并发内存消耗

- 支持该假设的 OB: OB-005, OB-014, OB-020
- 排除证据: 查询 `SHOW work_mem;` 显示为 64MB。通过 `dbe_perf.session_memory` 和 `dbe_perf.session_memory_detail` 视图监控活跃会话的内存使用，发现大部分会话的 work_mem 相关操作（如排序、hash）占用内存远未达到配置上限，且总和并未异常高。内存压力并非由大量并发的大 work_mem 操作导致。

## 诊断过程

### 告警触发 [T+0m]

监控平台连续告警：1. 数据库主节点操作系统内存使用率超过95%。2. 节点swap使用率在30分钟内从5%飙升到60%。3. 紧接着收到‘进程被OOM Killer终止’的告警，告警对象为gaussdb进程。业务侧反馈大量应用连接中断，查询超时。

**观察到的现象**: OB-019, OB-020

### 排查过程 [T+10m]

DBA登录故障主机，首先确认gaussdb进程已重启。检查操作系统日志 `/var/log/messages`，确认OOM Killer记录。使用 `top` 和 `free -h` 观察，发现内存使用仍在快速回升，swap使用率居高不下。初步怀疑是数据库内存配置问题或大量内存消耗型操作。

**观察到的现象**: OB-020

**执行的命令**:

```sql
cat /var/log/messages | grep -i oom
```

```sql
free -h
```

```sql
top -b -n 1 | head -20
```

**关键发现**: 系统日志确认gaussdb进程因oom被kill。重启后，物理内存使用率仍在80%以上且缓慢增长，swap未释放。

**考虑的假设**: C2-RC-01, C2-RC-02
**排除的假设**: C2-RC-01 (通过检查shared_buffers配置和free命令输出排除), C2-RC-02 (通过检查work_mem配置和会话内存视图排除)

### 排查过程 [T+25m]

排除配置问题后，转向分析数据库内部状态。使用gsql连接数据库，检查活跃会话和资源等待情况。发现大量会话状态为‘active’，但执行时间很长。同时，线程池监控显示队列深度很高。进一步检查，发现这些慢查询多在执行全表扫描。分析其中几个查询的执行计划，发现本应走索引的查询变成了全表扫描。

**观察到的现象**: OB-005, OB-014, OB-001, OB-003

**执行的命令**:

```sql
gsql -d postgres -c "SELECT pid, query_start, state, query FROM dbe_perf.session_statistics WHERE state='active' ORDER BY query_start LIMIT 10;"
```

```sql
gsql -d postgres -c "SELECT * FROM dbe_perf.thread_wait_status WHERE thread_pool_queue_depth > 0;"
```

```sql
gsql -d postgres -c "EXPLAIN (ANALYZE, BUFFERS) SELECT ... FROM ... WHERE ...;" # 针对具体慢SQL
```

**关键发现**: 1. 存在大量长时间运行的活跃查询(OB-005)。2. 线程池队列深度达到50+ (OB-014)。3. 关键查询执行计划突变，使用了全表扫描(OB-001, OB-003)。

**考虑的假设**: B1-RC-01, B4-RC-02

### 排查过程 [T+40m]

怀疑内存泄漏。使用操作系统工具追踪gaussdb进程的内存细分。发现进程的RES内存持续增长，且其中不属于shared_buffers的‘其他’内存占比异常高。通过GaussDB提供的内存上下文视图，定位到增长最快的上下文。

**观察到的现象**: OB-022

**执行的命令**:

```sql
ps aux | grep gaussdb | grep -v grep
```

```sql
pmap -x <gaussdb_pid> | tail -1
```

```sql
gsql -d postgres -c "SELECT * FROM dbe_perf.memory_node_detail ORDER BY memorytype, totalsize DESC LIMIT 20;"
```

**关键发现**: gaussdb进程的RSS远大于shared_buffers配置。`dbe_perf.memory_node_detail` 显示某些非共享的内存上下文（如‘CacheMemoryContext’, ‘ExecutorState’)的占用总量在持续增加，且没有回落迹象(OB-022)。

**考虑的假设**: C2-RC-04

### 根因确认 [T+55m]

综合所有线索，确认根因有两个，并汇聚导致OOM。

**确认根因**: C2-RC-04, B4-RC-02
**证据**: 1. 根因一 (C2-RC-04)：内存上下文监控数据表明，数据库进程的动态内存（非共享缓冲区）在业务运行期间只增不减，典型的内存泄漏特征。这直接消耗了物理内存，是触发swap和OOM的直接内存压力来源。2. 根因二 (B4-RC-02)：由于统计信息问题导致执行计划突变，引发全表扫描，产生大量慢查询。这些慢查询长期占用工作线程，导致线程池队列积压。积压的会话持有其内存上下文，阻碍了内存的及时回收，与内存泄漏问题叠加，急剧放大了内存消耗速度，最终在短时间内耗光内存触发OOM。

### 修复措施

采取短期止血和长期根治措施。

**修复操作**:

- 短期：1. 在业务低峰期，对执行计划突变的相关表执行 `ANALYZE` 更新统计信息。2. 使用 `pg_terminate_backend()` 谨慎清理部分堆积的慢查询会话，缓解线程池压力。3. 重启数据库主节点（在备库正常同步的前提下），彻底释放泄漏的内存。
- 长期：1. 联系研发团队，提供内存上下文监控数据，定位并修复内存泄漏的代码模块。2. 优化 `autovacuum` 和 `autoanalyze` 配置，确保统计信息及时更新。3. 对核心业务查询建立执行计划基线（如使用plan hint）。4. 加强内存使用率的监控，设置更早的预警阈值。
