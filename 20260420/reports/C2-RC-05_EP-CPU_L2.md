# 并发报表查询引发内存耗尽，高I/O等待导致CPU饱和告警

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `C2-RC-05_EP-CPU_L2` |
| 生成模式 | direct |
| 根因 | C2-RC-05 — 大量并发hash join同时持有内存 |
| 表象入口 | OB-016 — CPU使用率持续超过90% |
| 入口组 | EP-CPU |
| 复杂度等级 | L2 (score=4) |
| 链路深度 | 3 |
| 涉及 OB 数 | 3 |
| 误导假设数 | 0 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 分布式
- 节点数: 3
- 数据库版本: GaussDB 6.0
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
| OB-016 | OB | CPU使用率持续超过90% | surface |

### 因果边

- **C2-RC-05** → **OB-020**: 大量并发查询同时执行Hash Join操作，每个Hash Join根据`work_mem`配置申请大量内存，导致节点物理内存迅速耗尽。操作系统被迫将活跃进程的内存页交换（swap）到磁盘，以腾出物理内存空间，表现为swap使用率持续上升。
- **OB-020** → **OB-028**: 由于大量内存页被交换到磁盘，当进程需要访问这些被换出的数据时，会产生大量的磁盘I/O读操作（swap in）。同时，数据库正常的读写I/O请求与swap I/O产生严重争抢，导致磁盘队列深度增加，I/O等待时间（await）持续处于高位。
- **OB-028** → **OB-016**: 高I/O等待导致大量数据库进程（包括后端进程和后台进程）被阻塞在I/O系统调用上，处于`D`（不可中断睡眠）状态。CPU因等待I/O而空闲，但操作系统调度器会不断尝试唤醒和调度这些被阻塞的进程，产生大量的上下文切换和中断，导致系统CPU使用率（特别是sys%）异常升高，整体CPU使用率持续超过90%。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发CPU使用率告警，显示某业务CN节点CPU使用率持续超过95%，持续10分钟。通过gsql连接该CN节点，执行`top`命令确认用户态（us）和系统态（sy）CPU使用率均很高，load average达到48（该节点CPU核数为32）。

**观察到的现象**: OB-016, OB-017

### 排查过程 [T+5m]

初步怀疑是计算密集型查询导致。首先检查当前活跃会话。通过gsql连接，查询`dbe_perf.session_stat_activity`视图，发现大量会话状态为‘active’，执行语句多为涉及多表关联的复杂报表查询。同时，使用`free -m`和`vmstat 1`命令，发现系统可用内存极低，swap使用率在快速上升。

**观察到的现象**: OB-018, OB-020, OB-028

**执行的命令**:

```sql
gsql -d postgres -c "SELECT pid, query_start, state, query FROM dbe_perf.session_stat_activity WHERE state='active' ORDER BY query_start LIMIT 20;"
```

```sql
free -m
```

```sql
vmstat 1
```

**关键发现**: 1. 存在约50个活跃会话在执行结构相似的报表查询。2. 系统可用内存不足100MB，swap使用量在观察期间从2GB增长到10GB。3. `vmstat`显示`si`（swap in）和`so`（swap out）数值很高，`wa`（I/O等待）百分比持续在60%以上。

**考虑的假设**: C1-RC-01, C1-RC-05
**排除的假设**: C1-RC-01（大量并发全表扫描）、C1-RC-05（大量复杂排序/聚合）: 虽然查询复杂，但`vmstat`显示高I/O等待是主要特征，而非单纯的CPU计算饱和。`iostat -x 1`显示磁盘`await`高达200ms以上，利用率100%，表明瓶颈在I/O。

### 根因确认 [T+15m]

深入分析具体查询和内存使用。检查典型查询的执行计划，并查看数据库内存上下文使用情况。

**确认根因**: C2-RC-05
**证据**: 1. 对其中一个活跃查询执行`EXPLAIN (analyze, buffers)`，发现执行计划中包含多个`Hash Join`，且每个Hash节点都标注了`Buckets: 65536  Batches: 1  Memory Usage: 50MB`。这表明单条查询的Hash Join就计划使用约50MB的`work_mem`。2. 查询`dbe_perf.memory_node_detail`视图，发现`HashAgg`和`HashJoin`相关的内存上下文占用总量超过20GB。3. 结合之前观察到的约50个并发查询，估算总内存需求为 50 queries * 50MB ≈ 2.5GB，这远超了该节点除`shared_buffers`外的可用物理内存。大量Hash Join同时申请`work_mem`，瞬间榨干内存，触发系统swap，进而引发I/O瓶颈和因I/O等待导致的CPU调度开销激增。

### 修复措施

临时措施是终止部分并发查询以快速释放内存，长期措施是优化查询和调整资源配置。

**修复操作**:

- 使用`SELECT pg_terminate_backend(pid) FROM dbe_perf.session_stat_activity WHERE application_name = 'ReportApp' AND state = 'active' LIMIT 20;` 终止部分报表查询会话。
- 观察系统swap使用率开始下降，磁盘I/O等待和CPU使用率在几分钟内逐渐恢复正常。
- 与开发团队沟通，建议：1) 为报表查询增加队列机制，限制并发度。2) 优化SQL，考虑为关联条件增加索引，将部分Hash Join转为Nested Loop或Merge Join。3) 评估并适当调低`work_mem`参数（例如从64MB降至32MB），但需平衡排序和Hash性能。
