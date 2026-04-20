# 主库进程内存泄漏触发OOM后切换，新主库启动期CPU持续高负载

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `C2-RC-04_EP-CPU_L1` |
| 生成模式 | direct |
| 根因 | C2-RC-04 — 进程动态内存持续增长未释放 |
| 表象入口 | OB-016 — CPU使用率持续超过90% |
| 入口组 | EP-CPU |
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
  - `max_connections` = `1000`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| C2-RC-04 | RC | 进程动态内存持续增长未释放 | root_cause |
| OB-019 | OB | OOM Killer触发 | intermediate |
| OB-016 | OB | CPU使用率持续超过90% | surface |

### 因果边

- **C2-RC-04** → **OB-019**: 数据库主进程（gaussdb）因内存泄漏导致其动态内存（如会话上下文、执行器状态）持续增长，最终耗尽系统物理内存，触发操作系统OOM Killer机制。
- **OB-019** → **OB-016**: OOM Killer强制终止了数据库主进程，导致集群主备切换。新主库启动后，需要加载大量数据到shared_buffers并处理积压的WAL日志回放，同时业务连接瞬间涌入，这些高CPU消耗的操作叠加，导致新主节点CPU使用率持续超过90%。

## 诊断过程

### 告警触发 [T+0m]

监控平台触发CPU使用率告警，显示数据库主节点CPU使用率持续超过95%，持续5分钟。同时，业务侧反馈应用出现大量连接超时和查询响应缓慢。

**观察到的现象**: OB-016

### 排查过程 [T+5m]

DBA登录告警节点，首先检查当前活跃会话和系统负载。发现大量活跃查询，且load average远超CPU核数。初步怀疑是业务高峰或慢查询导致。

**观察到的现象**: OB-016, OB-017, OB-018, OB-019

**执行的命令**:

```sql
top -c -u omm
```

```sql
gsql -p 26000 -d postgres -c "SELECT pid, query_start, state, query FROM pg_stat_activity WHERE state != 'idle' ORDER BY query_start;"
```

```sql
gs_ctl query -D /gaussdb/data/dn1
```

**关键发现**: 1. top命令显示当前运行的gaussdb进程PID与gs_ctl query查询到的主库进程PID不一致。2. 系统日志/var/log/messages显示在告警前约2分钟，有'OOM: Kill process'记录，被杀进程的PID正是原主库gaussdb进程。3. gs_ctl query显示当前节点角色已变为'Standby'，原备库已切换为'Primary'。CPU高的是新晋升的主库。

**考虑的假设**: C1-RC-01, C1-RC-02
**排除的假设**: C1-RC-01 (大量并发全表扫描)：检查新主库pg_stat_activity，未发现异常大量全表扫描语句。, C1-RC-02 (高并发短查询CPU争抢)：检查连接数和QPS，处于正常业务水平，并非突发高峰。

### 根因确认 [T+20m]

聚焦于原主库为何被OOM Killer终止。排查原主库（现备库）在故障前的内存使用历史记录和数据库内部内存上下文。

**执行的命令**:

```sql
ssh 原主节点IP 'grep -A5 -B5 "Out of memory" /var/log/messages'
```

```sql
gsql -p 26000 -h 原主节点IP -d postgres -c "SELECT * FROM dbe_perf.memory_node_detail ORDER BY totalsize DESC LIMIT 10;"
```

```sql
gsql -p 26000 -h 原主节点IP -d postgres -c "SELECT contextname, level, totalsize, freesize FROM pg_stat_get_context_memory_info() WHERE totalsize > 1024*1024*100 ORDER BY totalsize DESC;"
```

**确认根因**: C2-RC-04
**证据**: 1. 系统日志确认原主库gaussdb进程因占用内存超过32GB（节点总内存64GB）被OOM Killer杀死。2. 查询原主库（现备库）的内存上下文，发现名为‘Portal’的上下文内存总量异常高，超过8GB，且freesize远小于totalsize，表明大量会话级内存申请后未正常释放。结合业务日志分析，确认是某个特定批处理存储过程存在内存泄漏缺陷，在长时间运行中会话内存持续累积。

### 修复措施

修复内存泄漏问题并观察新主库状态。

**修复操作**:

- 1. 联系应用开发团队，定位并修复存储过程中导致‘Portal’内存上下文泄漏的代码段（如游标未关闭、临时结果集未释放）。
- 2. 重启原主库（现备库）的gaussdb进程以彻底释放泄漏的内存。
- 3. 监控新主库的CPU使用率，随着启动期数据加载完成和WAL回放结束，CPU使用率在30分钟后逐渐回落至正常水平（30%-40%）。
- 4. 考虑在数据库层面设置会话级memory_limit，防止单个会话内存无限增长。
