# 长连接内存泄漏与高并发查询共同触发OOM导致主库服务中断

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `C2-RC-03_EP-MEM_L4` |
| 生成模式 | direct |
| 根因 | C2-RC-03 — 长连接内存泄漏未释放 |
| 表象入口 | OB-019 — OOM Killer触发 |
| 入口组 | EP-MEM |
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
| C2-RC-03 | RC | 长连接内存泄漏未释放 | root_cause |
| C1-RC-02 | RC | 高并发短查询CPU争抢 | root_cause |
| OB-022 | OB | 进程other内存使用率高 | intermediate |
| OB-020 | OB | OS swap使用率持续上升 | intermediate |
| OB-016 | OB | CPU使用率持续超过90% | intermediate |
| OB-017 | OB | load average超过CPU核数 | intermediate |
| OB-028 | OB | 磁盘I/O等待率高（await持续高） | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | intermediate |
| OB-019 | OB | OOM Killer触发 | surface |

### 因果边

- **C2-RC-03** → **OB-022**: 应用层连接池配置不当，导致大量长连接未释放，且应用存在内存泄漏（如未释放游标、结果集），使得数据库后端进程的私有内存（other memory）持续累积，无法被操作系统回收。
- **OB-022** → **OB-020**: 进程私有内存（other memory）持续增长，挤占系统可用内存，迫使操作系统将不活跃的内存页交换（swap）到磁盘，以维持系统运行，导致swap使用率持续上升。
- **C1-RC-02** → **OB-016**: 业务高峰时段，大量并发短查询涌入，每个查询都需要解析、优化、执行，导致数据库进程CPU使用率持续处于高位。
- **OB-016** → **OB-017**: 高CPU使用率导致大量进程处于可运行状态，排队等待CPU调度，使得系统负载平均值（load average）超过物理CPU核心数。
- **OB-020** → **OB-028**: swap使用率高导致大量内存页需要在物理内存和swap磁盘之间换入换出，产生大量额外的磁盘I/O操作，显著增加了磁盘I/O等待时间（await）。
- **OB-017** → **OB-028**: 高系统负载（load average）意味着大量进程在等待CPU或I/O资源，加剧了I/O子系统的排队，进一步推高了磁盘I/O等待时间。
- **OB-028** → **OB-004**: 磁盘I/O等待时间高，导致所有依赖磁盘读写的查询（包括原本很快的查询）响应时间都出现异常升高，因为它们在等待I/O完成。
- **OB-004** → **OB-019**: 查询响应时间升高，导致事务处理变慢，连接持有时间变长，进一步加剧了内存泄漏的累积效应。最终，系统可用内存耗尽，触发Linux OOM Killer，强制终止占用内存最多的进程（通常是数据库后端进程）以释放内存。

## 误导假设

### 假设 1: C2-RC-01 — shared_buffers配置过高挤占OS cache

- 支持该假设的 OB: OB-020, OB-028
- 排除证据: 使用 `gsql -c "SHOW shared_buffers;"` 检查，发现 shared_buffers 配置为 16GB，而服务器总内存为 64GB，占比合理（25%）。同时，通过 `free -h` 观察，发现 `buff/cache` 区域内存充足，并未被过度挤占。内存压力主要来自进程的私有内存（RES），而非共享内存或OS cache。

### 假设 2: C2-RC-02 — work_mem过大致并发内存消耗

- 支持该假设的 OB: OB-022
- 排除证据: 使用 `gsql -c "SHOW work_mem;"` 检查，work_mem 设置为 4MB，属于保守配置。通过 `dbe_perf.session_memory_detail` 视图查询当前会话的内存使用，未发现大量会话因排序或哈希操作而占用大量 work_mem 的情况。内存增长与连接生命周期相关，而非单次查询操作。

## 诊断过程

### 告警触发 [T+0m]

监控平台连续告警：1) 主库节点内存使用率超过95%，swap使用率快速上升至50%。2) 随后收到主库数据库进程被OOM Killer终止的告警，客户端连接全部中断，应用报错“无法连接到数据库”。备库状态正常，但业务已中断。

**观察到的现象**: OB-019, OB-020

### 排查过程 [T+5m]

DBA登录主库服务器（此时数据库进程已由监控脚本自动重启），首先检查系统资源历史趋势和数据库日志。

**观察到的现象**: OB-019, OB-020

**执行的命令**:

```sql
dmesg | grep -i kill
```

```sql
sar -r -s "10:00" -e "11:00"
```

```sql
tail -100 /var/log/messages
```

```sql
tail -50 /gaussdb/data/pg_log/postgresql-*.log
```

**关键发现**: 1) `dmesg` 确认 `gaussdb` 进程在约5分钟前被OOM Killer终止。2) `sar` 数据显示，在OOM发生前1小时，内存使用率缓慢但持续上升，`%memused` 从70%升至98%，`kbswpused` 同步快速增长。3) 数据库日志显示大量连接因“server closed the connection unexpectedly”而断开。

**考虑的假设**: C2-RC-01, C2-RC-02
**排除的假设**: C2-RC-01 (通过检查 shared_buffers 配置和系统 free 内存分布排除), C2-RC-02 (通过检查 work_mem 配置和会话内存详情排除)

### 排查过程 [T+20m]

排除配置问题后，聚焦于进程本身的内存使用。检查当前和历史的数据库内存使用情况，并分析业务负载。

**观察到的现象**: OB-022, OB-016, OB-018

**执行的命令**:

```sql
top -b -n 1 | head -20
```

```sql
ps aux | grep gaussdb | grep -v grep
```

```sql
gsql -c "SELECT pid, query_start, state_change, state, query_id, substr(query,1,100) as short_query, (pg_stat_get_backend_memory_contexts(pid)).* FROM pg_stat_activity WHERE state != 'idle' ORDER BY query_start DESC LIMIT 20;"
```

```sql
gsql -c "SELECT usename, count(*), sum(totalsize)::bigint as total_mem FROM dbe_perf.session_memory_detail GROUP BY usename ORDER BY total_mem DESC;"
```

**关键发现**: 1) `top` 显示重启后的 `gaussdb` 进程 RES 内存已再次增长到 20GB+，且多个后端进程 RSS 偏高。2) `pg_stat_activity` 显示大量连接处于 `idle in transaction` 或 `active` 状态，且已持续数小时。3) `session_memory_detail` 显示，部分应用用户（如 `app_user`）的连接总内存占用异常高，且与连接数成正比，暗示每个连接都在“囤积”内存。同时，`pg_stat_activity` 中充斥着大量相似的短查询模板。

**考虑的假设**: C2-RC-03, C1-RC-02

### 根因确认 [T+40m]

结合应用日志和代码排查，确认根因。

**确认根因**: C2-RC-03, C1-RC-02
**证据**: 1) **C2-RC-03证据**：与应用开发团队确认，其使用的连接池配置了极长的空闲超时（12小时），且在一次代码更新中，某个常用查询路径在获取结果集后，未正确调用释放函数，导致每个执行过该路径的连接都会泄漏约 2MB 的游标相关内存。通过 `gsql` 连接到疑似泄漏的连接，执行 `SELECT pg_stat_get_backend_memory_contexts(pid) WHERE name = 'CursorContext';` 发现其占用巨大。2) **C1-RC-02证据**：业务监控显示，在故障发生前半小时，恰好有一个促销活动开始，每秒查询率（QPS）从平时的 1000 激增至 5000+，且都是简单的点查。这解释了 CPU 和负载的突然飙升。两个根因相互叠加：内存泄漏缓慢侵蚀可用内存，高并发查询推高 CPU 和 I/O 负载，并因响应变慢延长了连接持有时间，加速了内存耗尽进程，最终触发 OOM。

### 修复措施

实施短期止损和长期修复。

**修复操作**:

- 短期：1) 联系应用方紧急重启应用服务，释放所有存在泄漏的长连接。2) 临时调整连接池配置，将空闲超时缩短至10分钟。3) 对数据库执行 `SELECT pg_terminate_backend(pid) FROM pg_stat_activity WHERE usename = 'app_user' AND state_change < now() - interval '30 min';` 清理残留旧连接。
- 长期：1) 修复应用代码中的内存泄漏点，确保资源正确释放。2) 优化连接池配置，引入定期连接有效性检查和重置机制。3) 为数据库部署更细粒度的内存监控，对 `dbe_perf.session_memory` 进行持续跟踪告警。4) 评估业务峰值容量，考虑对高频短查询进行限流或引入读写分离至备库。
