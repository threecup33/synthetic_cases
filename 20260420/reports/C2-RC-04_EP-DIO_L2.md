# 后台进程内存泄漏引发swap激增，间接导致磁盘I/O等待率告警

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `C2-RC-04_EP-DIO_L2` |
| 生成模式 | direct |
| 根因 | C2-RC-04 — 进程动态内存持续增长未释放 |
| 表象入口 | OB-028 — 磁盘I/O等待率高（await持续高） |
| 入口组 | EP-DIO |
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
  - `work_mem` = `16MB`
  - `max_process_memory` = `64GB`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| C2-RC-04 | RC | 进程动态内存持续增长未释放 | root_cause |
| OB-020 | OB | OS swap使用率持续上升 | intermediate |
| OB-031 | OB | 存储读写延迟突增 | intermediate |
| OB-028 | OB | 磁盘I/O等待率高（await持续高） | surface |

### 因果边

- **C2-RC-04** → **OB-020**: 数据库后台进程（如WAL writer、checkpointer）因内存泄漏导致其私有内存（如进程的dynamic_used_memory）持续增长，占用大量物理内存。当物理内存耗尽时，操作系统开始将不活跃的内存页交换（swap）到磁盘，以腾出空间，导致swap使用率持续上升。
- **OB-020** → **OB-031**: 操作系统频繁进行内存页换入换出（swap in/out）操作，这些操作本身是磁盘I/O密集型任务。它们与数据库正常的读写I/O请求（如WAL写入、数据页刷盘）在磁盘队列中形成竞争，显著增加了存储设备的平均响应时间，表现为存储读写延迟突增。
- **OB-031** → **OB-028**: 存储设备读写延迟的突增，直接反映在操作系统I/O监控指标上，即磁盘的平均等待时间（await）持续处于高位。这表示每个I/O请求在队列中等待被服务的时间显著增加，是I/O子系统饱和的直接表现。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发告警，显示数据库主节点（Primary）所在服务器的磁盘I/O等待时间（await）持续超过100ms，远超正常基线（<10ms）。同时，业务应用反馈部分查询响应时间变长。

**观察到的现象**: OB-028

### 排查过程 [T+10m]

DBA首先怀疑是数据库内部I/O活动激增，如checkpoint或大量写入。登录主节点，使用iostat和gsql检查数据库状态。

**观察到的现象**: OB-028

**执行的命令**:

```sql
iostat -x 1 10
```

```sql
gsql -d postgres -c "SELECT pid, application_name, state, query FROM pg_stat_activity WHERE state != 'idle';"
```

```sql
gsql -d postgres -c "SELECT * FROM dbe_perf.checkpoint;"
```

```sql
gsql -d postgres -c "SELECT pg_stat_get_bgwriter_timed_checkpoints(), pg_stat_get_bgwriter_requested_checkpoints();"
```

**关键发现**: iostat显示磁盘await高，但数据库进程的读写请求量（r/s, w/s）并未显著增加。pg_stat_bgwriter显示checkpoint频率正常。未发现大量活跃的慢查询。初步排除业务SQL和checkpoint配置问题。

**考虑的假设**: C4-RC-02, C4-RC-05
**排除的假设**: C4-RC-02: checkpoint期间full_page_writes致I/O突发。证据：checkpoint统计正常，且告警是持续性的，非周期性。, C4-RC-05: 存储硬件性能退化。证据：同一存储上的其他业务系统I/O正常。

### 根因确认 [T+30m]

DBA注意到系统整体负载（load average）并不高，但free命令显示可用内存极少，swap使用率在持续增长。怀疑是内存问题间接导致I/O问题。进一步排查内存使用详情。

**确认根因**: C2-RC-04
**证据**: 1. 执行 `free -h` 和 `vmstat 1`，观察到swap使用率（OB-020）从几天前的1%已增长至40%且仍在上升，si/so（swap in/out）持续有值。
2. 使用 `top` 命令按内存排序，发现多个 `gaussdb` 进程的RES内存占用异常高且稳定增长，远超其正常基线。
3. 连接到数据库，使用openGauss内存视图查询：`SELECT * FROM dbe_perf.memory_node_detail WHERE memorytype='Process Memory' AND nodename='dn_6001' ORDER BY totalsize DESC;`。发现 `WALWriter` 和 `Checkpointer` 后台进程的 `dynamic_used_memory` 字段值异常巨大（达到数GB级别）且持续缓慢增长，而正常情况下这些进程的私有内存应保持稳定。这表明存在进程级别的动态内存泄漏，未被会话释放或回收，最终耗尽物理内存，迫使系统大量使用swap。swap活动与数据库I/O竞争磁盘带宽，导致了高I/O等待（OB-028）。

### 修复措施

由于是进程内存泄漏，临时重启可释放泄漏的内存，但需关注后续增长。长期需分析代码或等待补丁。

**修复操作**:

- 1. 在业务低峰期，使用 `gs_ctl restart -D /gaussdb/data/dn1` 重启主节点数据库实例。
- 2. 重启后，监控swap使用率停止增长并逐渐下降，磁盘await指标恢复正常。
- 3. 记录该现象，并联系研发团队提供内存监控数据，反馈疑似 `WALWriter`/`Checkpointer` 进程内存泄漏问题。
- 4. 临时增加监控项，定期采集 `dbe_perf.memory_node_detail` 中关键后台进程的 `dynamic_used_memory` 值。
