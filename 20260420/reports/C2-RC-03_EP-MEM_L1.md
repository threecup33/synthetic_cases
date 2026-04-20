# 长连接内存泄漏累积触发OOM，导致数据库连接中断

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `C2-RC-03_EP-MEM_L1` |
| 生成模式 | direct |
| 根因 | C2-RC-03 — 长连接内存泄漏未释放 |
| 表象入口 | OB-019 — OOM Killer触发 |
| 入口组 | EP-MEM |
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
  - `max_connections` = `1000`
  - `shared_buffers` = `16GB`
  - `work_mem` = `16MB`
  - `enable_thread_pool` = `off`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| C2-RC-03 | RC | 长连接内存泄漏未释放 | root_cause |
| OB-022 | OB | 进程other内存使用率高 | intermediate |
| OB-019 | OB | OOM Killer触发 | surface |

### 因果边

- **C2-RC-03** → **OB-022**: 应用使用连接池，但未正确关闭会话中的游标或临时结果集，导致每个长连接持有的动态内存（如`work_mem`、`temp_buffers`）在查询执行后未完全释放，内存使用量随连接存活时间线性增长，最终在`pg_stat_activity`中表现为进程`other`内存使用率持续攀升。
- **OB-022** → **OB-019**: 多个数据库后端进程（`gaussdb`）因内存泄漏导致各自的`other`内存使用率持续增长，累积消耗了主机绝大部分可用物理内存。当系统物理内存耗尽后，开始大量使用Swap，最终触发Linux内核OOM Killer，强制终止消耗内存最多的进程（通常是数据库后端进程或系统关键进程），以回收内存。

## 诊断过程

### 告警触发 [T+0m]

监控系统告警显示数据库主节点触发OOM Killer，随后大量应用连接中断，业务出现‘Connection refused’错误。登录服务器查看系统日志（/var/log/messages）确认存在`Out of memory: Killed process`记录，被杀的进程PID为某个`gaussdb`后端进程。

**观察到的现象**: OB-019

### 排查过程 [T+5m]

首先检查数据库进程状态和系统资源。使用`top`和`free -m`命令发现，在OOM发生前，系统可用内存已接近耗尽，Swap使用率高达80%。通过`gsql`连接数据库，查询当前活跃会话的内存使用情况。

**观察到的现象**: OB-022

**执行的命令**:

```sql
gsql -d postgres -c "SELECT pid, application_name, state, query, (pg_stat_get_backend_memory_contexts(pid)).* FROM pg_stat_activity WHERE state = 'active' ORDER BY query_start;"
```

```sql
gsql -d postgres -c "SELECT pid, usename, application_name, client_addr, state, pg_stat_get_backend_activity(pid) as query, pg_stat_get_backend_memctx_detail(pid) as memctx FROM pg_stat_activity WHERE pid <> pg_backend_pid() ORDER BY backend_start DESC LIMIT 20;"
```

```sql
gsql -d postgres -c "SELECT * FROM dbe_perf.session_memory_detail ORDER BY totalsize DESC LIMIT 10;"
```

```sql
ps aux | grep gaussdb | grep -v grep | head -5
```

```sql
cat /proc/<gaussdb_pid>/status | grep Vm
```

**关键发现**: 1. `dbe_perf.session_memory_detail`视图显示，多个`active`状态的会话占用了远超`work_mem`配置（16MB）的大量内存（数百MB），且内存上下文（MemoryContext）中存在大量未释放的`ExecutorState`、`ExprContext`等临时内存。2. 这些高内存占用的会话连接时间（`backend_start`）都很早，属于长连接。3. 通过`ps`和`/proc`查看对应`gaussdb`进程的虚拟内存（VmRSS/VmData）也异常高。

**考虑的假设**: C2-RC-02, C2-RC-05
**排除的假设**: C2-RC-02 (work_mem过大致并发内存消耗): 检查`work_mem`配置为16MB，且当前并未有大量并发执行复杂排序或哈希操作的会话。高内存会话的查询并非都是需要大内存的操作，且其内存占用与连接时长正相关，不符合`work_mem`配置问题导致的突发性高内存消耗特征。, C2-RC-05 (大量并发hash join同时持有内存): 检查活跃会话的查询语句，并未发现大量并发执行`hash join`的复杂查询。内存泄漏的会话执行的查询相对简单，但其持有的内存上下文数量异常多，表明是历史查询残留的内存未清理。

### 根因确认 [T+25m]

进一步分析应用连接池配置和代码逻辑。与应用开发团队沟通后确认，为了追求性能，应用使用了高并发的固定大小连接池，并设置了很长的连接超时时间。代码中在执行某些查询（特别是使用游标或返回大结果集的查询）后，未显式关闭游标或清空结果集，就直接将连接归还给连接池。

**确认根因**: C2-RC-03
**证据**: 1. 在测试环境复现：模拟应用行为，建立长连接，循环执行一个返回中等结果集的查询但不完全读取结果或关闭游标。通过`dbe_perf.session_memory_detail`监控该会话，发现其`Totalsize`字段随着查询次数增加而持续线性增长，即使查询已结束。2. 对比正常关闭游标的会话，其内存会在查询结束后回落到基线。3. 生产环境上高内存会话的`application_name`均指向使用问题连接池配置的特定应用服务。这证实了长连接因应用层资源未正确释放，导致数据库后端进程内存泄漏。

### 修复措施

修复措施分为紧急恢复和长期根治。

**修复操作**:

- 【紧急恢复】在业务低峰期，分批重启存在内存泄漏的应用服务节点，强制释放有问题的长连接，使数据库后端进程重启以回收泄漏的内存。
- 【长期根治】1. 修改应用代码，确保在所有数据库操作完成后，显式关闭`ResultSet`、`Statement`和`Connection`（或至少关闭游标）。2. 调整连接池配置，增加连接最大存活时间（`maxLifetime`）和空闲连接超时时间，定期回收旧连接。3. 考虑在数据库层面，对非活跃长连接设置`idle_in_transaction_session_timeout`，并定期监控`dbe_perf.session_memory`视图。
