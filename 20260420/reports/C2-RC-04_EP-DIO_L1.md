# 主DN进程内存泄漏引发swap风暴导致磁盘I/O延迟告警

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `C2-RC-04_EP-DIO_L1` |
| 生成模式 | direct |
| 根因 | C2-RC-04 — 进程动态内存持续增长未释放 |
| 表象入口 | OB-028 — 磁盘I/O等待率高（await持续高） |
| 入口组 | EP-DIO |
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
  - `max_process_memory` = `128GB`
  - `enable_thread_pool` = `on`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| C2-RC-04 | RC | 进程动态内存持续增长未释放 | root_cause |
| OB-020 | OB | OS swap使用率持续上升 | intermediate |
| OB-028 | OB | 磁盘I/O等待率高（await持续高） | surface |

### 因果边

- **C2-RC-04** → **OB-020**: 数据库主DN进程因内存泄漏或特定查询模式（如未释放的游标、未清理的临时结果集）导致其RSS（常驻内存集）持续增长，最终耗尽物理内存，迫使操作系统将活跃内存页交换（swap）到磁盘以维持进程运行。
- **OB-020** → **OB-028**: 操作系统swap活动激增，导致磁盘I/O队列被大量换页操作（page in/page out）占据。这些换页I/O与数据库的正常数据读写I/O（如WAL写入、数据页刷盘）产生严重争抢，显著拉高了磁盘的平均等待时间（await）。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发磁盘I/O延迟告警。DBA登录主机，使用 `iostat -x 1` 命令观察，发现数据盘（`/dev/sdb`）的 `await` 指标持续在 200ms 以上，远高于平时的 5-10ms，同时 `%util` 接近 100%。数据库层面，部分业务查询响应时间开始变慢。

**观察到的现象**: OB-028

### 排查过程 [T+10m]

初步怀疑是数据库内部大量刷盘或检查点导致。首先检查数据库后台写入活动。使用 gsql 连接数据库，查询 `dbe_perf.session_stat` 和 `pg_stat_bgwriter`，未发现异常高的 buffers_backend 或 checkpoint 活动。检查 `pg_stat_activity`，发现存在一些运行时间较长的分析查询，但数量不多。同时，使用 `free -h` 和 `top` 命令查看系统资源，发现可用内存极低，swap 使用率正在快速上升。

**观察到的现象**: OB-020, OB-028

**执行的命令**:

```sql
iostat -x 1
```

```sql
gsql -d postgres -c "SELECT * FROM dbe_perf.session_stat WHERE sessid = (SELECT pg_backend_pid());"
```

```sql
gsql -d postgres -c "SELECT * FROM pg_stat_bgwriter;"
```

```sql
gsql -d postgres -c "SELECT pid, query_start, state, query FROM pg_stat_activity WHERE state != 'idle' ORDER BY query_start;"
```

```sql
free -h
```

```sql
top -b -n 1 | head -20
```

**关键发现**: 磁盘 `await` 高，`%util` 100%。数据库后台写入活动正常。系统可用内存几乎为0，swap使用率从10%快速升至40%且仍在增长。top显示主数据库进程 `gaussdb` 的 `RES` 内存占用异常高，接近配置的 `max_process_memory` 上限。

**考虑的假设**: C4-RC-02, C4-RC-03
**排除的假设**: C4-RC-02 (checkpoint期间full_page_writes致I/O突发): 检查 `pg_stat_bgwriter` 的 `checkpoints_timed` 和 `checkpoints_req` 无突增，且 `buffers_checkpoint` 写入速率平稳，排除。, C4-RC-03 (shared_buffers过小致cache miss频繁): shared_buffers配置为32GB，对于当前工作集足够，且监控未显示异常高的物理读，排除。

### 根因确认 [T+25m]

聚焦于内存问题。使用 `ps aux | grep gaussdb` 确认主DN进程PID，然后通过 `cat /proc/<PID>/status | grep Vm` 和 `cat /proc/<PID>/smaps` 详细查看进程内存分布。发现进程的 `VmRSS` 异常高且 `VmSwap` 部分也在增长，表明进程本身占用了大量物理内存并开始被换出。进一步分析，通过 `gsql` 连接，查询 `dbe_perf.memory_node_detail` 视图，发现 `ProcessMemory` 类型下的 `memorytype` 为 `CACHE_TOP_MEM` 的内存上下文持续增长，且没有在查询结束后释放的迹象。结合业务反馈，近期上线了一个新的报表功能，会执行复杂的多表关联查询并可能使用游标。初步判断是该功能相关的会话存在内存泄漏或未正确释放查询中间结果，导致主DN进程内存持续增长。

**确认根因**: C2-RC-04
**证据**: 1. 操作系统监控显示主 `gaussdb` 进程 RSS 持续增长至上限，触发大量 swap。2. 数据库内存视图 `dbe_perf.memory_node_detail` 显示 `ProcessMemory` 上下文存在异常增长且不释放的内存块。3. 时间线与新上线报表功能吻合，该功能涉及复杂查询。

### 修复措施

1. **紧急恢复**：定位并终止导致内存增长的会话。使用 `SELECT pg_terminate_backend(pid) FROM pg_stat_activity WHERE query LIKE '%特定报表特征%' AND state = 'active';`。终止后，观察 `gaussdb` 进程 RSS 开始下降，swap 活动减少，磁盘 `await` 逐渐恢复正常。
2. **根本解决**：与开发团队复核新报表功能的SQL实现，发现使用了未显式关闭的游标，且在循环中未及时清理临时结果。修复代码，确保游标使用后关闭，并在可能使用大结果集的查询后执行 `RESET ALL` 或断开重连以强制释放会话内存。
3. **加强监控**：在数据库监控中增加对 `dbe_perf.memory_node_detail` 中 `ProcessMemory` 使用量的监控，并设置告警阈值。

**修复操作**:

- 使用 pg_terminate_backend 终止疑似内存泄漏的会话。
- 审查并修复应用代码，确保数据库资源（游标、临时内存）正确释放。
- 增加对数据库进程内存上下文的监控和告警。
