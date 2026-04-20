# 后台进程内存泄漏触发OOM Killer，间接导致CPU使用率持续飙高

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `C2-RC-04_EP-CPU_L2` |
| 生成模式 | direct |
| 根因 | C2-RC-04 — 进程动态内存持续增长未释放 |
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
  - `shared_buffers` = `32GB`
  - `work_mem` = `64MB`
  - `max_connections` = `1000`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| C2-RC-04 | RC | 进程动态内存持续增长未释放 | root_cause |
| OB-019 | OB | OOM Killer触发 | intermediate |
| OB-005 | OB | 语句长时间running无进展 | intermediate |
| OB-016 | OB | CPU使用率持续超过90% | surface |

### 因果边

- **C2-RC-04** → **OB-019**: 某个后台进程（如autovacuum worker）存在内存泄漏，其动态内存（如维护内部数据结构的内存）持续增长，最终耗尽系统物理内存，触发Linux OOM Killer机制。
- **OB-019** → **OB-005**: OOM Killer为回收内存，杀死了关键的数据库后台进程（如WAL writer或checkpointer）。这些进程负责关键的后台任务，其异常终止导致依赖它们的查询（如需要刷脏页或等待WAL写入的查询）长时间处于等待状态，表现为语句长时间running无进展。
- **OB-005** → **OB-016**: 大量查询因等待关键后台进程而阻塞，但应用端持续发起新连接和查询。这些新查询在获取到连接/线程后，因系统资源（如I/O、锁）争抢和调度器负载，大量时间消耗在CPU调度和上下文切换上，导致用户态CPU使用率持续飙高。

## 诊断过程

### 告警触发 [T+0m]

监控系统告警显示，数据库主节点CPU使用率持续超过95%，持续时间超过10分钟。通过gsql连接数据库，执行简单查询（如SELECT 1;）响应明显变慢。

**观察到的现象**: OB-016

### 排查过程 [T+5m]

登录问题节点，首先检查数据库活动会话和等待事件。

**观察到的现象**: OB-005, OB-017, OB-019

**执行的命令**:

```sql
gsql -d postgres -c "SELECT pid, query, state, wait_event_type, wait_event FROM dbe_perf.session WHERE state='active' ORDER BY query_start LIMIT 20;"
```

```sql
top -c -u omm
```

```sql
dmesg | tail -50
```

**关键发现**: 1. dbe_perf.session显示大量active状态的查询，wait_event多为'IO'或'LWLock'。2. top命令显示gsql进程CPU占用不高，但系统整体load average（16）远超CPU核数（8）。3. dmesg日志中发现约8分钟前有'OOM killer'记录，杀死了进程'gaussdb: checkpointer'。

**考虑的假设**: C1-RC-01, C1-RC-02, C2-RC-04
**排除的假设**: C1-RC-01（大量并发全表扫描）：检查pg_stat_user_tables未发现seq_scan突增，且高CPU并非由单个高消耗查询导致。, C1-RC-02（高并发短查询CPU争抢）：活动会话数并未达到max_connections上限，且查询多为等待状态，非运行状态。

### 根因确认 [T+25m]

聚焦于OOM Killer杀死的checkpointer进程。检查系统内存历史记录和数据库进程内存使用情况。

**确认根因**: C2-RC-04
**证据**: 1. 检查/var/log/messages，发现在OOM事件前，系统可用内存持续线性下降至接近0，但通过gsql查询pg_total_memory_status()显示数据库静态内存（shared_buffers等）占用稳定。2. 使用ps命令定期（间隔10秒）监控存活的后台进程RSS内存：`ps -eo pid,rss,comm --sort=-rss | grep gaussdb`。观察到其中一个'autovacuum worker'进程的RSS在30分钟内从约200MB持续增长至超过3GB，而其他同类进程内存稳定。3. 在该worker进程被系统因其他原因回收后，系统内存使用曲线停止增长并保持稳定，间接证实了该进程存在内存泄漏。

### 修复措施

定位到具体的内存泄漏进程后，采取临时和长期措施。

**修复操作**:

- 临时措施：使用`kill -TERM <pid>`终止该异常的内存增长autovacuum worker进程。
- 观察系统内存和CPU使用率在几分钟内恢复正常，活跃查询逐渐完成。
- 长期措施：1. 升级数据库版本至已修复该内存泄漏问题的补丁版本。2. 在升级前，设置更激进的autovacuum_vacuum_cost_delay，减少单个worker的工作时长，使其更频繁地被回收重启，以控制内存泄漏的累积效应。
