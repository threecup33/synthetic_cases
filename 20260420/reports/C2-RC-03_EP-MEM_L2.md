# 应用长连接内存泄漏导致主DN OOM被Kill

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `C2-RC-03_EP-MEM_L2` |
| 生成模式 | direct |
| 根因 | C2-RC-03 — 长连接内存泄漏未释放 |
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
  - `max_process_memory` = `32GB`
  - `shared_buffers` = `8GB`
  - `session_memory` = `0`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| C2-RC-03 | RC | 长连接内存泄漏未释放 | root_cause |
| OB-022 | OB | 进程other内存使用率高 | intermediate |
| OB-020 | OB | OS swap使用率持续上升 | intermediate |
| OB-019 | OB | OOM Killer触发 | surface |

### 因果边

- **C2-RC-03** → **OB-022**: 应用层存在内存泄漏的会话，其进程（backend）占用的私有内存（如用于存储查询结果、临时数据结构等）在事务结束后未正确释放，导致进程的RSS（Resident Set Size）持续增长，表现为进程的‘other’内存（非shared_buffers部分）使用率异常高。
- **OB-022** → **OB-020**: 多个存在内存泄漏的会话进程持续占用大量物理内存，导致系统可用内存（free memory）快速下降。当物理内存不足时，操作系统内核开始将不活跃的内存页交换（swap out）到磁盘上，以腾出空间给活跃进程，从而导致swap使用率持续上升。
- **OB-020** → **OB-019**: 随着swap使用率持续上升，系统内存压力达到临界点。当某个或某些内存泄漏的会话进程再次申请大量内存，或系统需要为其他进程分配内存时，物理内存和swap空间均无法满足需求。Linux内核的OOM Killer被触发，选择并终止占用内存最多的进程（通常是数据库后台进程）以回收内存，防止系统完全僵死。

## 诊断过程

### 告警触发 [T+0m]

监控系统发出告警，显示数据库主节点（Primary）的GaussDB进程（gaussdb）被系统的OOM Killer终止，导致数据库服务中断。备节点（Standby）状态正常但未自动升主。同时收到操作系统swap使用率超过80%的告警。

**观察到的现象**: OB-019

### 排查过程 [T+5m]

DBA登录主机，首先检查系统日志（/var/log/messages）确认OOM事件。发现内核日志记录了OOM Killer杀死了PID为`12345`的gaussdb进程。随后使用`gs_ctl start -D /gaussdb/data`手动重启主库。重启后，立即通过gsql连接数据库，检查集群状态和近期日志。

**观察到的现象**: OB-020

**执行的命令**:

```sql
tail -100 /var/log/messages | grep -i oom
```

```sql
gs_ctl start -D /gaussdb/data
```

```sql
gsql -p 26000 -d postgres -c "select * from pg_stat_get_activity();"
```

```sql
gsql -p 26000 -d postgres -c "select nodename, node_type, node_state from pgxc_node;"
```

```sql
tail -50 /gaussdb/data/pg_log/postgresql-*.log
```

**关键发现**: 1. 系统日志确认gaussdb进程因内存不足被kill。2. 重启后集群恢复主备状态。3. 数据库错误日志显示，在崩溃前有大量关于`‘memory is temporarily unavailable’`的警告。4. 通过`free -h`和`sar -r`历史数据确认，在崩溃前数小时内，系统可用内存持续下降，swap使用率从10%线性增长至85%。

**考虑的假设**: C2-RC-01, C2-RC-02, C2-RC-03
**排除的假设**: C2-RC-01: shared_buffers配置为8GB，服务器总内存64GB，配置比例合理，且重启后shared_buffers占用稳定，未发现异常。, C2-RC-02: 检查`dbe_perf.session_memory`视图，当前活跃会话的work_mem使用量均不高。且崩溃前未执行需要超大work_mem的复杂聚合或排序作业。

### 根因确认 [T+30m]

怀疑是特定会话内存泄漏。由于进程已重启，无法直接查看崩溃前的进程内存详情。转而分析应用连接模式和历史监控数据。发现应用使用连接池，但部分长连接会话（生命周期超过24小时）的RSS内存占用在监控图表中呈现阶梯式上升趋势，与swap使用率上升曲线吻合。通过模拟应用请求，并长时间观察特定后端进程的内存变化来验证。

**确认根因**: C2-RC-03
**证据**: 1. 查询`dbe_perf.session_memory_detail`，定位到几个来自特定应用服务器、已持续运行数十小时的会话，其`used_memory`和`peak_memory`数值异常高（超过1GB），且`used_memory`在空闲期间不下降。2. 使用操作系统命令`ps aux --sort=-rss | head -20`，确认这几个会话对应的后端进程RSS内存占用排名靠前且持续增长。3. 与应用开发团队确认，其代码中存在一个缺陷：在某个循环处理数据的存储过程中，未正确释放游标或中间结果集占用的内存，导致每次调用该过程，会话私有内存便累积增长一部分。

### 修复措施

修复内存泄漏的根本原因，并临时缓解风险。

**修复操作**:

- 紧急联系应用团队，修复存储过程中的内存泄漏代码（确保显式关闭游标、释放临时对象）。
- 重启存在内存泄漏的应用服务，断开所有有问题的长连接。
- 在数据库层面，为高风险应用账号设置连接生命周期（如通过中间件配置连接最大存活时间），强制定期重建连接以释放可能累积的泄漏内存。
- 加强监控，对后端进程的RSS内存设置告警阈值，早于OOM发生前进行干预。
