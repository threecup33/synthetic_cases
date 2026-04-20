# 后台进程内存泄漏致swap激增引发的查询性能劣化

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `C2-RC-04_EP-QRY_L1` |
| 生成模式 | direct |
| 根因 | C2-RC-04 — 进程动态内存持续增长未释放 |
| 表象入口 | OB-004 — 查询响应时间异常升高 |
| 入口组 | EP-QRY |
| 复杂度等级 | L2 (score=3) |
| 链路深度 | 2 |
| 涉及 OB 数 | 2 |
| 误导假设数 | 0 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 主备
- 节点数: 2
- 数据库版本: openGauss 5.0.0
- 关键配置:
  - `shared_buffers` = `32GB`
  - `work_mem` = `64MB`
  - `max_process_memory` = `64GB`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| C2-RC-04 | RC | 进程动态内存持续增长未释放 | root_cause |
| OB-020 | OB | OS swap使用率持续上升 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | surface |

### 因果边

- **C2-RC-04** → **OB-020**: 数据库后台进程（如WAL writer、checkpointer）或某个会话进程因内存泄漏，其动态内存（如MemoryContext）持续增长且未释放，导致物理内存耗尽，操作系统被迫将内存页交换（swap）到磁盘以腾出空间，引发swap使用率持续上升。
- **OB-020** → **OB-004**: 由于大量内存页被交换到磁盘，当数据库进程需要访问这些内存页时，会触发大量的磁盘I/O（swap in/out），导致内存访问延迟急剧增加。数据库查询执行过程中需要频繁访问内存中的数据和元数据，内存访问变慢直接导致查询响应时间异常升高。

## 诊断过程

### 告警触发 [T+0m]

DBA收到应用团队告警，多个核心业务查询响应时间从平时的毫秒级上升至数秒甚至数十秒，部分查询超时，用户投诉系统卡顿。通过gsql连接数据库执行简单查询也感觉明显延迟。

**观察到的现象**: OB-004

### 排查过程 [T+5m]

初步排查，首先怀疑是慢查询或锁等待。通过gsql连接数据库，查询dbe_perf.session_stat视图，发现活跃会话数正常，但大部分查询的‘query_start’时间很近，并未发现长时间运行的阻塞语句。检查pg_stat_activity，也未发现明显的锁等待（wait_event_type）。同时，监控显示主库CPU使用率（约40%）和磁盘I/O利用率（约30%）并未达到瓶颈。

**执行的命令**:

```sql
gsql -d postgres -c "SELECT datid, pid, usename, application_name, client_addr, query_start, state, wait_event_type, wait_event, query FROM dbe_perf.session_stat WHERE state = 'active';"
```

```sql
gsql -d postgres -c "SELECT locktype, relation, mode, granted, pid FROM pg_locks WHERE granted = false;"
```

```sql
top -c -u omm | head -20
```

**关键发现**: 活跃会话正常，无明显锁等待。CPU和磁盘I/O监控指标未达瓶颈。

**考虑的假设**: B1-RC-01, B2-RC-01
**排除的假设**: B1-RC-01（缺少必要索引）：通过检查相关表的索引和执行计划，未发现全表扫描异常。, B2-RC-01（等待行锁被其他事务阻塞）：pg_locks和pg_stat_activity中未发现大量未授予的锁。

### 排查过程 [T+15m]

排除SQL层问题后，转向系统资源排查。使用操作系统命令检查内存使用情况，发现物理内存使用率接近100%，且swap使用率在过去几小时内从0%持续线性增长至超过50%，并且仍在上升。这解释了为何CPU和磁盘I/O监控看似不高，但系统响应极慢。

**观察到的现象**: OB-020

**执行的命令**:

```sql
free -h
```

```sql
vmstat 2 5
```

```sql
sar -r 1 5
```

**关键发现**: 物理内存耗尽，swap使用率持续快速上升（从0%到>50%）。vmstat显示si（swap in）和so（swap out）活动频繁。

**考虑的假设**: C2-RC-01, C2-RC-02
**排除的假设**: C2-RC-01（shared_buffers配置过高）：shared_buffers配置为32GB，服务器总内存128GB，配置合理，未过度挤占OS cache。, C2-RC-02（work_mem过大致并发内存消耗）：检查当前活跃会话的work_mem使用，未发现异常高的并发排序或hash操作。

### 根因确认 [T+25m]

内存耗尽和swap激增是结果，需要找到内存消耗的主体。使用ps命令查看GaussDB进程的内存占用，发现一个名为‘gaussdb’的主进程的RSS（常驻内存）异常高，且VSS（虚拟内存）远大于RSS，这是内存泄漏的典型迹象。进一步使用GaussDB内置视图dbe_perf.memory_node_detail，按MemoryContext类型追踪内存分配，发现‘TopMemoryContext’或某个后台进程相关的上下文内存使用量在持续增长，且没有周期性回收的迹象。结合进程启动时间和内存增长曲线，确认是某个后台进程（如归档进程、统计信息收集进程）存在动态内存泄漏，申请的内存未在任务完成后正确释放。

**执行的命令**:

```sql
ps aux --sort=-rss | grep gaussdb | head -5
```

```sql
gsql -d postgres -c "SELECT memorytype, max_used_memory, used_memory, peak_used_memory FROM dbe_perf.memory_node_detail ORDER BY used_memory DESC LIMIT 10;"
```

```sql
gsql -d postgres -c "SELECT contextname, level, totalsize, freesize FROM pg_stat_get_mem_mcontext_info() WHERE totalsize > 1024*1024*100 ORDER BY totalsize DESC;"
```

**确认根因**: C2-RC-04
**证据**: 1. 操作系统层面：gaussdb主进程VSS持续增长，RSS高企，与物理内存耗尽时间线吻合。2. 数据库层面：dbe_perf.memory_node_detail显示‘ProcessMemory’或‘SessionMemory’类型的used_memory值异常高且只增不减，或通过pg_stat_get_mem_mcontext_info()发现某个非会话MemoryContext的totalsize异常巨大且持续增长，表明内存未在预期生命周期内释放。

### 修复措施

由于是后台进程内存泄漏，临时重启该进程可能风险较高。在业务低峰期，对主库进行计划内重启，以释放泄漏的内存。重启后，监控显示swap使用率逐渐下降至0%，物理内存使用恢复正常，查询响应时间恢复至毫秒级。同时，收集相关日志和内存上下文信息，提交给研发团队分析具体泄漏点。

**修复操作**:

- 在业务低峰期，使用gs_ctl restart重启主数据库节点：`gs_ctl restart -D /gaussdb/data/dn1 -M primary`。
- 重启后，密切监控swap使用率和查询性能，确认问题解决。
- 将问题发生时间段的数据库日志（pg_log）、以及重启前采集的dbe_perf.memory_node_detail和pg_stat_get_mem_mcontext_info()输出提交给研发进行根因分析。
