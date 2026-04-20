# 高work_mem配置下并发查询触发OOM导致CPU饱和

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `C2-RC-02_EP-CPU_L2` |
| 生成模式 | direct |
| 根因 | C2-RC-02 — work_mem过大致并发内存消耗 |
| 表象入口 | OB-016 — CPU使用率持续超过90% |
| 入口组 | EP-CPU |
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
  - `work_mem` = `1GB`
  - `max_connections` = `500`
  - `shared_buffers` = `16GB`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| C2-RC-02 | RC | work_mem过大致并发内存消耗 | root_cause |
| OB-019 | OB | OOM Killer触发 | intermediate |
| OB-005 | OB | 语句长时间running无进展 | intermediate |
| OB-016 | OB | CPU使用率持续超过90% | surface |

### 因果边

- **C2-RC-02** → **OB-019**: work_mem参数设置过高（如1GB），当大量并发查询（如报表生成）同时执行排序、哈希连接等操作时，每个会话都会尝试分配其配置的work_mem内存。并发数乘以work_mem值迅速耗尽系统可用内存，触发Linux OOM Killer以终止进程来回收内存。
- **OB-019** → **OB-005**: OOM Killer随机或根据策略（如oom_score_adj）杀死了部分关键的数据库后台进程（如WAL writer、checkpointer）或应用连接进程。这导致依赖这些进程的查询（如等待WAL刷盘、等待检查点完成）被阻塞，在pg_stat_activity中显示为长时间running但无实际进展。同时，新的查询可能因连接进程被杀死而失败或重试，加剧系统混乱。
- **OB-005** → **OB-016**: 大量查询处于‘running’但被阻塞的状态，并未释放CPU。数据库主进程（gaussdb）和存活的连接进程会持续进行轮询、锁等待检查、尝试恢复等操作，这些活动消耗大量CPU周期。同时，系统因进程异常退出和重连产生额外调度开销，导致整体CPU使用率持续处于高位。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发告警，显示数据库主节点CPU使用率持续超过95%，持续10分钟。通过gsql连接数据库感觉响应迟缓。

**观察到的现象**: OB-016

### 排查过程 [T+5m]

登录数据库主节点，首先检查当前活跃会话和系统负载。

**观察到的现象**: OB-005, OB-016, OB-017

**执行的命令**:

```sql
top -c -u omm
```

```sql
gsql -d postgres -c "SELECT pid, query_start, state, query FROM pg_stat_activity WHERE state != 'idle' ORDER BY query_start;"
```

```sql
gsql -d postgres -c "SELECT * FROM dbe_perf.session_stat WHERE pid IN (SELECT pid FROM pg_stat_activity WHERE state = 'active');"
```

**关键发现**: 1. top显示gaussdb进程CPU占用率合计达98%，load average为48（机器为32核）。2. pg_stat_activity显示有超过50个会话状态为‘active’，但很多查询的query_start时间已是数分钟前，且查询内容多为涉及大表排序和连接的报表SQL。3. 系统内存使用率显示可用内存极低，swap有轻微使用。

**考虑的假设**: C1-RC-01, C1-RC-05
**排除的假设**: C1-RC-01 (大量并发全表扫描)：检查pg_stat_user_tables未发现异常的全表扫描激增。C1-RC-05 (大量复杂排序聚合)：虽然查询包含排序，但CPU高企时查询已阻塞，并非正在执行计算。

### 根因确认 [T+20m]

进一步检查系统日志和内存相关指标，定位到内存耗尽是初始诱因。

**确认根因**: C2-RC-02
**证据**: 1. 检查/var/log/messages发现约在CPU告警开始前1分钟，有日志条目‘Out of memory: Killed process XXXX (gaussdb)’。2. 查询数据库参数：`gsql -d postgres -c 'SHOW work_mem;'` 结果显示work_mem为1GB。3. 结合pg_stat_activity中大量并发报表查询（每个都可能消耗大量work_mem进行排序）的时间点，估算峰值内存需求：50个并发 * 1GB >> 物理内存总量。4. 检查备库（负载正常）的pg_stat_statements，确认同一批报表SQL在正常情况下执行计划包含‘Sort Method: external merge Disk’，而在主库问题发生前，因内存充足可能是在内存中排序。

### 修复措施

临时降低work_mem并重启受影响服务，长期优化查询和参数。

**修复操作**:

- 1. 在业务低峰期，通过gsql动态调整work_mem参数为更合理的值：`ALTER SYSTEM SET work_mem TO '128MB'; SELECT pg_reload_conf();`
- 2. 重启因OOM被杀死的数据库主进程（使用gs_ctl restart），确保服务完整恢复。
- 3. 长期措施：与开发团队协作，优化报表SQL，减少不必要的排序和数据量；根据典型并发数和查询内存需求，将work_mem静态配置在postgresql.conf中调整为更安全的值（如64MB-256MB），并考虑使用资源组（resource group）对报表任务进行内存限制。
