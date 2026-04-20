# 主DN进程内存泄漏导致OOM Killer触发

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `C2-RC-04_EP-MEM_L2` |
| 生成模式 | direct |
| 根因 | C2-RC-04 — 进程动态内存持续增长未释放 |
| 表象入口 | OB-019 — OOM Killer触发 |
| 入口组 | EP-MEM |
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
  - `shared_buffers` = `32GB`
  - `work_mem` = `64MB`
  - `max_process_memory` = `64GB`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| C2-RC-04 | RC | 进程动态内存持续增长未释放 | root_cause |
| OB-022 | OB | 进程other内存使用率高 | intermediate |
| OB-020 | OB | OS swap使用率持续上升 | intermediate |
| OB-019 | OB | OOM Killer触发 | surface |

### 因果边

- **C2-RC-04** → **OB-022**: GaussDB主DN进程（gaussdb）内部存在内存泄漏，导致其动态分配的内存（如执行器上下文、元组缓存等）在操作完成后未能正确释放，进程的RSS（Resident Set Size）持续增长，表现为进程的‘other’内存使用率不断攀升。
- **OB-022** → **OB-020**: 随着主DN进程内存持续泄漏，其占用的物理内存（RSS）逐渐耗尽系统可用内存。操作系统为了维持运行，开始将部分不活跃的内存页交换（swap）到磁盘上，以腾出物理内存空间，导致系统swap使用率持续上升。
- **OB-020** → **OB-019**: 当系统物理内存和swap空间均被大量占用，且进程内存泄漏仍在继续时，系统可用内存达到极低水平。此时若有新的内存分配请求，内核的OOM（Out-Of-Memory）Killer会被触发，根据其评分机制选择并终止占用内存最多的进程（通常是泄漏内存的gaussdb进程），以回收内存防止系统崩溃。

## 诊断过程

### 告警触发 [T+0m]

监控系统发出告警，显示数据库主节点（Primary）的gaussdb进程被操作系统OOM Killer终止，数据库连接中断。同时收到swap使用率超过90%的告警。

**观察到的现象**: OB-019

### 排查过程 [T+5m]

DBA登录主机，首先检查系统日志（/var/log/messages）确认OOM事件。发现gaussdb进程因内存耗尽被kill。随后检查系统内存状态。

**观察到的现象**: OB-020

**执行的命令**:

```sql
grep -i 'killed process' /var/log/messages
```

```sql
free -h
```

```sql
vmstat 2 5
```

**关键发现**: 系统日志显示gaussdb进程被oom-killer终止。`free`命令显示swap空间几乎用满。`vmstat`显示si/so（swap in/out）持续有数值，表明系统正在频繁换页。

**考虑的假设**: C2-RC-01, C2-RC-02, C2-RC-04
**排除的假设**: C2-RC-01 (shared_buffers配置过高)：检查postgresql.conf，shared_buffers=32GB，而服务器总内存128GB，配置合理，且该参数为静态配置，不会导致内存持续增长。, C2-RC-02 (work_mem过大致并发内存消耗)：查询dbe_perf.session_memory，未发现大量高work_mem消耗的会话。且work_mem在查询结束后会释放，不会导致进程RSS持续单向增长。

### 根因确认 [T+25m]

排除配置问题后，怀疑是进程本身内存泄漏。通过分析进程内存历史数据和内部状态进行确认。

**确认根因**: C2-RC-04
**证据**: 1. 使用`ps aux --sort=-rss`观察重启后的gaussdb进程，其RSS在数小时内呈现稳定、单调的增长趋势，与业务负载波动周期不符，符合内存泄漏特征。2. 查询GaussDB内部内存上下文视图`SELECT * FROM dbe_perf.memory_context_detail WHERE type != 'CacheMemoryContext' AND totalsize > 104857600 ORDER BY totalsize DESC;`，发现存在名为‘ExecutorState’或‘BatchRowStore’的MemoryContext占用巨大且持续增长，其parent为‘TopMemoryContext’，说明是进程级内存未释放。3. 结合告警前历史监控图表，进程‘other’内存（RSS - shared_buffers估算值）曲线与总内存耗尽曲线高度一致，且增长无回落。

### 修复措施

确定为数据库软件内部内存泄漏bug，采取临时规避和长期修复措施。

**修复操作**:

- 1. 临时措施：配置操作系统crontab任务，在业务低峰期定时重启主DN进程（使用`gs_ctl restart -D /gaussdb/data -M primary`），强制释放泄漏的内存。
- 2. 长期措施：收集内存上下文详细信息、堆栈信息及数据库版本，向openGauss社区或华为技术支持提交缺陷报告。关注后续版本更新，待修复版本发布后安排升级。
- 3. 监控增强：增加对gaussdb进程RSS的监控告警，设定阈值（如达到物理内存80%），早于OOM发生前介入。
