# 后台进程内存泄漏与高并发查询叠加导致CPU持续高负载

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `C2-RC-04_EP-CPU_L4` |
| 生成模式 | direct |
| 根因 | C2-RC-04 — 进程动态内存持续增长未释放 |
| 表象入口 | OB-016 — CPU使用率持续超过90% |
| 入口组 | EP-CPU |
| 复杂度等级 | L3 (score=11) |
| 链路深度 | 5 |
| 涉及 OB 数 | 7 |
| 误导假设数 | 2 |
| 根因汇聚数 | 2 |

## 环境信息

- 集群类型: 主备
- 节点数: 2
- 数据库版本: openGauss 5.0.0
- 关键配置:
  - `shared_buffers` = `16GB`
  - `work_mem` = `4MB`
  - `max_connections` = `1000`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| C2-RC-04 | RC | 进程动态内存持续增长未释放 | root_cause |
| C1-RC-02 | RC | 高并发短查询CPU争抢 | root_cause |
| OB-019 | OB | OOM Killer触发 | intermediate |
| OB-020 | OB | OS swap使用率持续上升 | intermediate |
| OB-017 | OB | load average超过CPU核数 | intermediate |
| OB-028 | OB | 磁盘I/O等待率高（await持续高） | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | intermediate |
| OB-005 | OB | 语句长时间running无进展 | intermediate |
| OB-016 | OB | CPU使用率持续超过90% | surface |

### 因果边

- **C2-RC-04** → **OB-019**: 数据库后台进程（如WAL writer、checkpointer）因内存泄漏导致其私有内存（palloc）持续增长，最终耗尽系统内存，触发OOM Killer终止进程以回收内存。
- **OB-019** → **OB-020**: OOM Killer杀死进程后，系统内存压力暂时缓解，但内存泄漏进程可能被自动重启，内存再次被消耗。系统为缓解内存压力，将不活跃的内存页交换到swap分区，导致swap使用率持续上升。
- **OB-020** → **OB-028**: 当进程需要访问被交换到swap分区的内存页时，会发生缺页中断，需要从较慢的磁盘（swap分区所在磁盘）读取数据，导致I/O等待队列变长，磁盘I/O等待时间（await）持续升高。
- **OB-028** → **OB-004**: 磁盘I/O等待时间高，导致依赖磁盘I/O的查询（如需要读取大量数据或临时文件的查询）响应时间显著变慢，整体查询延迟异常升高。
- **OB-004** → **OB-016**: 查询响应时间变慢导致单个查询持有连接和CPU的时间变长，在并发量不变的情况下，更多的查询处于活跃执行状态，争抢CPU资源，使得CPU使用率持续处于高位（超过90%）。
- **C1-RC-02** → **OB-017**: 业务高峰期，应用端发起大量高并发短查询，每个查询都需要获取CPU时间片进行解析、优化和执行，导致就绪队列中的进程/线程数激增，系统load average（平均负载）超过物理CPU核数。
- **OB-017** → **OB-005**: 高负载导致CPU调度延迟增加，大量查询在运行队列中等待CPU时间片，从外部观察表现为语句长时间处于'running'状态但无实际进展。
- **OB-005** → **OB-016**: 大量查询在'running'状态等待CPU，意味着它们持续占用CPU时间片进行上下文切换和调度，但实际计算进展缓慢，这种繁忙等待状态导致CPU使用率持续处于高位。

## 误导假设

### 假设 1: C2-RC-01 — shared_buffers配置过高挤占OS cache

- 支持该假设的 OB: OB-020, OB-028
- 排除证据: 通过 gsql 连接数据库，执行 `SHOW shared_buffers;` 显示值为 '16GB'。服务器总内存为64GB，shared_buffers占比25%，符合GaussDB最佳实践（通常建议25%-40%）。同时检查 `/proc/meminfo`，发现 `MemFree` 和 `Cached` 在初始时段仍然充足，并非一开始就被耗尽，排除了shared_buffers静态配置过高直接挤占OS cache导致swap的假设。内存消耗是随时间逐步增长的。

### 假设 2: C2-RC-02 — work_mem过大致并发内存消耗

- 支持该假设的 OB: OB-019, OB-004
- 排除证据: 检查数据库参数 `SHOW work_mem;` 显示为 '4MB'，这是一个相对保守的设置。查询 `dbe_perf.session_memory` 和 `dbe_perf.session_memory_detail` 视图，发现活跃会话的work_mem使用峰值远未达到4MB，且总work_mem消耗与系统总内存消耗增长趋势不匹配。内存增长主要来自后台进程，而非大量并发查询的work_mem叠加。

## 诊断过程

### 告警触发 [T+0m]

监控平台触发CPU使用率告警，显示数据库主节点CPU使用率持续超过95%，持续时间超过15分钟。同时，业务侧反馈部分查询响应变慢。

**观察到的现象**: OB-016

### 排查过程 [T+5m]

DBA首先登录服务器，使用top命令确认CPU使用情况，并检查数据库活跃会话和负载。

**观察到的现象**: OB-016, OB-017, OB-018

**执行的命令**:

```sql
top -c -u omm
```

```sql
gsql -p 26000 -d postgres -c "SELECT count(*), state FROM pg_stat_activity WHERE pid <> pg_backend_pid() GROUP BY state;"
```

**关键发现**: top显示多个gsql进程CPU占用高，且系统load average达到48（机器为32核）。pg_stat_activity显示大量（约200个）会话处于'active'状态。

**考虑的假设**: C1-RC-02

### 排查过程 [T+15m]

怀疑是业务高并发导致。进一步分析慢查询和系统资源。发现swap使用率在缓慢增长，且磁盘await指标异常。开始考虑内存问题。

**观察到的现象**: OB-020, OB-028, OB-004, OB-019, OB-005

**执行的命令**:

```sql
free -h
```

```sql
iostat -x 1 5
```

```sql
gsql -p 26000 -d postgres -c "SELECT query, state, wait_event_type, wait_event FROM dbe_perf.session_stat WHERE state='active' ORDER BY query_start LIMIT 10;"
```

**关键发现**: swap使用率从2%升至15%且仍在上升。iostat显示sda磁盘的await持续在50ms以上。部分活跃查询的等待事件为'DataFileRead'。同时，检查/var/log/messages发现约30分钟前有OOM Killer记录，杀死了进程名为`gaussdb: checkpointer`的进程。

**考虑的假设**: C2-RC-01, C2-RC-02, C2-RC-04
**排除的假设**: C2-RC-01, C2-RC-02

### 根因确认 [T+35m]

聚焦于内存泄漏。通过监控回溯和进程内存分析，定位到具体后台进程。

**确认根因**: C2-RC-04, C1-RC-02
**证据**: 1. 检查被OOM Killer杀死的checkpointer进程的日志（`/var/log/messages`及`pg_log/`），发现其在被杀死前，其RSS内存持续线性增长，远超正常水平。2. 使用`ps aux --sort=-rss | head -20`观察，发现新的checkpointer进程RSS仍在缓慢增长。3. 结合`dbe_perf.session_memory_detail`和`pg_stat_activity`，确认高并发短查询（C1-RC-02）是CPU高负载的另一个独立来源。两者效应叠加：内存泄漏导致swap和I/O延迟，拖慢查询（C2-RC-04链）；高并发本身争抢CPU（C1-RC-02链），最终共同表现为CPU持续饱和（OB-016）。

### 修复措施

采取临时缓解和根本修复措施。

**修复操作**:

- 1. 临时扩容：在业务低峰期，重启主节点GaussDB进程以释放泄漏的内存。命令：`gs_ctl restart -D /gaussdb/data -Z single_node`。
- 2. 根本解决：收集相关日志和core dump（如果生成），联系华为技术支持或社区，反馈checkpointer进程内存泄漏问题，等待补丁或升级版本。
- 3. 优化：对高并发短查询业务，建议应用层引入连接池或查询缓存，并评估调整线程池相关参数（如`thread_pool_attr`）以减少CPU上下文切换开销。
