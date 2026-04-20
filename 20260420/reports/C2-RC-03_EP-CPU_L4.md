# 应用连接泄漏与高并发叠加导致内存耗尽与CPU饱和的故障诊断

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `C2-RC-03_EP-CPU_L4` |
| 生成模式 | direct |
| 根因 | C2-RC-03 — 长连接内存泄漏未释放 |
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
  - `max_connections` = `1000`
  - `shared_buffers` = `16GB`
  - `work_mem` = `64MB`
  - `thread_pool_size` = `64`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| C2-RC-03 | RC | 长连接内存泄漏未释放 | root_cause |
| B1-RC-10 | RC | 连接数过高致资源争抢 | root_cause |
| OB-019 | OB | OOM Killer触发 | intermediate |
| OB-020 | OB | OS swap使用率持续上升 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | intermediate |
| OB-005 | OB | 语句长时间running无进展 | intermediate |
| OB-028 | OB | 磁盘I/O等待率高（await持续高） | intermediate |
| OB-017 | OB | load average超过CPU核数 | intermediate |
| OB-016 | OB | CPU使用率持续超过90% | surface |

### 因果边

- **C2-RC-03** → **OB-019**: 应用连接池配置不当，连接长期不释放，其关联的后端进程内存泄漏（如未释放的游标、临时结果集内存）持续累积，最终耗尽节点物理内存，触发操作系统OOM Killer。
- **B1-RC-10** → **OB-017**: 业务高峰连接数激增，远超线程池配置，大量查询请求排队等待线程资源，导致系统负载（load average）急剧升高。
- **OB-019** → **OB-020**: OOM Killer频繁杀死数据库后端进程（gaussdb），进程重启后需要重新加载数据到内存，内存压力依然存在，导致操作系统频繁使用swap空间，swap使用率持续上升。
- **OB-020** → **OB-028**: 高swap使用率导致大量内存页需要在物理内存和磁盘swap分区之间换入换出，引发严重的磁盘I/O等待，表现为磁盘await指标持续高位。
- **OB-028** → **OB-004**: 磁盘I/O等待时间（await）高，导致所有依赖磁盘读写的查询（包括原本在内存中执行的查询因进程重启而变为磁盘读）响应时间显著变慢。
- **OB-004** → **OB-005**: 查询响应时间异常升高，导致部分复杂查询或等待I/O的查询长时间处于‘running’状态，看起来无进展。
- **OB-017** → **OB-016**: 系统负载（load average）远超CPU核数，意味着大量可运行进程在排队等待CPU时间片，导致CPU利用率被这些排队和上下文切换的进程推高至持续超过90%。
- **OB-005** → **OB-016**: 大量‘长时间running无进展’的查询虽然可能大部分时间在等待I/O，但其进程状态仍为活跃，会持续占用CPU调度资源进行等待和检查，加剧了CPU资源的争抢和消耗。

## 误导假设

### 假设 1: C2-RC-01 — shared_buffers配置过高挤占OS cache

- 支持该假设的 OB: OB-019, OB-020
- 排除证据: 通过 gsql 连接数据库，执行 `SHOW shared_buffers;` 显示为 '16GB'。服务器总内存为128GB。计算（shared_buffers/总内存）约为12.5%，远低于通常建议的25%上限。同时检查 `/proc/meminfo`，发现 `MemFree` 和 `Cached` 在OOM发生前仍保持较大值，说明并非 shared_buffers 挤占导致OS内存不足。

### 假设 2: C2-RC-02 — work_mem过大致并发内存消耗

- 支持该假设的 OB: OB-019
- 排除证据: 查询 `SHOW work_mem;` 显示为 '64MB'。通过 `SELECT COUNT(*) FROM pg_stat_activity WHERE state='active';` 查看活跃会话数约为50。理论最大并发内存消耗约为 50 * 64MB = 3.2GB，相对于128GB总内存占比较小。同时，通过 `dbe_perf.session_memory` 视图监控，未发现单个会话的 `work_mem` 使用接近配置上限的峰值，排除了此假设。

## 诊断过程

### 告警触发 [T+0m]

监控平台触发主机CPU使用率持续超过95%的告警，同时伴随数据库平均查询响应时间（P99）从毫秒级飙升至秒级。登录服务器，使用 top 命令确认 gaussdb 进程CPU使用率合计超过90%，系统 load average 达到 48（机器为16核）。

**观察到的现象**: OB-016, OB-017, OB-004

### 排查过程 [T+10m]

初步怀疑是内存或配置问题。首先检查内存使用。通过 free -h 发现 swap 使用率已超过30%且在增长。检查 /var/log/messages 发现近期有 gaussdb 进程被 OOM Killer 杀死的记录。使用 gsql 连接数据库，检查关键内存参数配置，并观察当前会话内存使用情况。同时，检查当前活跃会话和等待事件。

**观察到的现象**: OB-019, OB-020, OB-005, OB-028

**执行的命令**:

```sql
free -h
```

```sql
grep -i 'killed process' /var/log/messages
```

```sql
gsql -d postgres -c "SHOW shared_buffers; SHOW work_mem;"
```

```sql
gsql -d postgres -c "SELECT COUNT(*), state FROM pg_stat_activity GROUP BY state;"
```

```sql
gsql -d postgres -c "SELECT pid, query_start, state, query FROM pg_stat_activity WHERE state='active' ORDER BY query_start LIMIT 10;"
```

**关键发现**: 1. Swap使用率高（OB-020），且有OOM记录（OB-019）。2. shared_buffers=16GB，work_mem=64MB，配置看似合理。3. 活跃会话数高达80+，远超 thread_pool_size (64)，大量会话状态为 'active' 但查询执行时间很长（OB-005）。4. iostat -x 1 显示数据盘 await 持续在 200ms 以上（OB-028）。

**考虑的假设**: C2-RC-01, C2-RC-02, C2-RC-03, B1-RC-10
**排除的假设**: C2-RC-01, C2-RC-02

### 根因确认 [T+45m]

排除配置问题后，聚焦于进程本身的内存使用和连接行为。通过操作系统和数据库视图深入分析。首先分析哪些进程消耗内存多，然后分析连接来源和生命周期。发现关键证据：大量来自同一应用IP的连接，其 backend_start 时间极早（数天前），且这些连接对应的进程RSS内存持续缓慢增长。同时，业务反馈近期进行了促销活动，并发访问量翻倍。

**执行的命令**:

```sql
ps aux --sort=-rss | grep gaussdb | head -20
```

```sql
gsql -d postgres -c "SELECT client_addr, count(*), min(backend_start), max(backend_start) FROM pg_stat_activity WHERE pid <> pg_backend_pid() GROUP BY client_addr ORDER BY count DESC;"
```

```sql
gsql -d postgres -c "SELECT s.pid, s.query_start, s.client_addr, sm.memorytype, sm.usedsize FROM pg_stat_activity s JOIN dbe_perf.session_memory sm ON s.sessionid = sm.sessionid WHERE s.client_addr = '应用IP' ORDER BY sm.usedsize DESC LIMIT 10;"
```

**确认根因**: C2-RC-03, B1-RC-10
**证据**: 1. 确认根因 C2-RC-03：超过300个来自应用服务器的长连接（backend_start为几天前），其会话内存（通过 dbe_perf.session_memory 查看）中的‘UDF Memory’或‘Cache Memory’类型内存累计使用量异常高，且随执行次数增加，表明存在内存泄漏。这些长连接进程的RSS内存总和已接近物理内存上限。2. 确认根因 B1-RC-10：同一时间，活跃会话数峰值达到120，远超线程池大小(64)，导致线程池队列积压（符合OB-014逻辑，但未作为主路径节点），加剧了CPU调度负载和整体响应延迟。两个根因共同作用：泄漏内存耗尽资源触发OOM和Swap，高并发争抢CPU。

### 修复措施

采取短期缓解和长期根治措施。

**修复操作**:

- 短期：1. 与应用团队协调，重启应用服务器，强制释放所有泄漏的数据库连接。2. 在业务低峰期，对数据库执行 `SELECT pg_terminate_backend(pid) FROM pg_stat_activity WHERE client_addr = '应用IP' AND backend_start < now() - interval '1 hour';` 清理异常长连接。
- 长期：1. 要求应用修改连接池配置，增加空闲连接超时回收机制（如 testOnBorrow, minEvictableIdleTime）。2. 优化应用代码，确保数据库游标、临时对象显式关闭和释放。3. 考虑适当增加线程池大小，并设置连接数告警阈值。4. 部署定期巡检脚本，监控长连接及其内存增长情况。
