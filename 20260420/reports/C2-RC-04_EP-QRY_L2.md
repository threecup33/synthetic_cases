# 后台进程内存泄漏导致查询性能急剧下降

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `C2-RC-04_EP-QRY_L2` |
| 生成模式 | direct |
| 根因 | C2-RC-04 — 进程动态内存持续增长未释放 |
| 表象入口 | OB-004 — 查询响应时间异常升高 |
| 入口组 | EP-QRY |
| 复杂度等级 | L2 (score=5) |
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
| OB-004 | OB | 查询响应时间异常升高 | surface |

### 因果边

- **C2-RC-04** → **OB-022**: GaussDB的某个后台进程（如WAL writer、checkpointer）或特定会话进程存在内存泄漏，导致其私有内存（非shared_buffers）持续增长，无法被操作系统回收，表现为进程的‘other’内存使用率不断攀升。
- **OB-022** → **OB-020**: 进程持续增长的私有内存占用了大量物理内存，导致系统可用内存紧张。操作系统为了维持运行，开始将部分不活跃的内存页交换（swap）到磁盘上，以腾出物理内存空间，从而引起swap使用率持续上升。
- **OB-020** → **OB-004**: 当查询需要访问的数据页或执行计划中的工作集（work set）因内存紧张而被交换到swap分区时，访问这些数据会产生严重的磁盘I/O延迟（从慢速的swap磁盘读取），而非高速的物理内存，导致查询响应时间急剧升高。

## 诊断过程

### 告警触发 [T+0m]

DBA收到应用监控告警，显示核心业务查询的平均响应时间在1小时内从毫秒级增长到数秒，部分查询超时。通过gsql连接到主库，执行简单查询也感觉明显卡顿。

**观察到的现象**: OB-004

### 排查过程 [T+15m]

初步排查，怀疑是资源瓶颈。首先检查数据库内部活动、锁和I/O。

**观察到的现象**: OB-004, OB-005

**执行的命令**:

```sql
gsql -d postgres -c "SELECT pid, query_start, state, query FROM dbe_perf.session_stat ORDER BY query_start DESC LIMIT 20;"
```

```sql
gsql -d postgres -c "SELECT * FROM dbe_perf.wait_events WHERE wait_status='active';"
```

```sql
gsql -d postgres -c "SELECT * FROM pg_stat_activity WHERE state='active' AND wait_event_type IS NULL;"
```

**关键发现**: 发现大量查询处于‘active’状态但并未等待任何事件（wait_event_type IS NULL），且执行时间远超平时。未发现明显的锁等待（OB-010）或全表扫描（OB-001）激增。检查操作系统资源。

**考虑的假设**: B1-RC-01, B2-RC-01, C4-RC-01
**排除的假设**: B1-RC-01（缺少索引）：执行计划未突变，且历史查询正常。, B2-RC-01（锁等待）：pg_locks和wait_events未显示大量阻塞。, C4-RC-01（磁盘I/O时延高）：iostat显示磁盘await值正常，但注意到swap交换活动频繁。

### 根因确认 [T+45m]

聚焦内存和swap问题。检查操作系统内存使用情况，并定位是哪个进程导致内存异常。

**确认根因**: C2-RC-04
**证据**: 1. 执行 `top` 命令，发现一个 `gaussdb` 进程的 `RES` 内存占用异常高（>40G），且 `VIRT` 持续缓慢增长，远超其正常值。该进程PID为 `gaussdb: checkpointer process`。
2. 执行 `cat /proc/<PID>/status | grep Vm` 确认其私有内存（VmData, VmStk, VmExe等）总和持续增长。
3. 监控 `free -h` 和 `vmstat 1`，确认系统可用内存极低，swap used 持续上升至20%以上（OB-020）。
4. 使用 `gsql` 查询 `SELECT * FROM dbe_perf.memory_node_detail;` 和 `SELECT * FROM pg_total_memory_detail();`，发现 `process_used_memory` 中对应后台进程的内存段持续增长，且与操作系统观测到的进程内存增长趋势一致。综合判断为checkpointer进程存在动态内存泄漏，持续占用内存不释放。

### 修复措施

由于是后台进程内存泄漏，临时重启该节点以释放泄漏的内存，并计划升级补丁。

**修复操作**:

- 1. 协调业务低峰期，使用 `cm_ctl switchover -n <备节点名>` 执行主备切换，将业务切至备库。
- 2. 对原主库（现备库）执行 `cm_ctl stop -n <节点名>` 停止数据库进程。
- 3. 检查日志确认无其他错误后，使用 `cm_ctl start -n <节点名>` 重新启动该节点。
- 4. 监控重启后，该 `gaussdb` 进程内存恢复稳定，swap使用率下降，查询响应时间恢复正常。
- 5. 向华为技术支持提交日志和core dump（如有）分析，申请修复该内存泄漏问题的补丁或升级版本。
