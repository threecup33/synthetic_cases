# 主库内存泄漏与高并发扫描叠加导致磁盘I/O雪崩

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `C2-RC-04_EP-DIO_L4` |
| 生成模式 | direct |
| 根因 | C2-RC-04 — 进程动态内存持续增长未释放 |
| 表象入口 | OB-028 — 磁盘I/O等待率高（await持续高） |
| 入口组 | EP-DIO |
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
  - `work_mem` = `64MB`
  - `max_connections` = `1000`
  - `enable_thread_pool` = `on`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| C2-RC-04 | RC | 进程动态内存持续增长未释放 | root_cause |
| C1-RC-01 | RC | 大量并发全表扫描 | root_cause |
| OB-019 | OB | OOM Killer触发 | intermediate |
| OB-020 | OB | OS swap使用率持续上升 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | intermediate |
| OB-005 | OB | 语句长时间running无进展 | intermediate |
| OB-016 | OB | CPU使用率持续超过90% | intermediate |
| OB-017 | OB | load average超过CPU核数 | intermediate |
| OB-028 | OB | 磁盘I/O等待率高（await持续高） | surface |

### 因果边

- **C2-RC-04** → **OB-019**: 由于进程动态内存（如会话内存、临时内存）持续增长且未释放，导致系统物理内存耗尽，触发Linux OOM Killer机制，强制终止进程以回收内存。
- **C1-RC-01** → **OB-016**: 大量并发查询执行全表扫描（Seq Scan），导致CPU密集型操作激增，CPU使用率持续处于高位。
- **C1-RC-01** → **OB-017**: 大量并发全表扫描查询导致大量进程处于可运行状态，排队等待CPU调度，系统负载平均值（load average）因此超过CPU核心数。
- **OB-019** → **OB-020**: OOM Killer触发后，系统内存压力暂时缓解，但内存泄漏根源未除，后续进程内存继续增长，系统被迫将不活跃的内存页交换（swap）到磁盘，导致swap使用率持续上升。
- **OB-020** → **OB-004**: swap使用率高导致内存访问频繁发生缺页中断，需要从磁盘换入数据，极大地增加了内存访问延迟，从而导致查询响应时间异常升高。
- **OB-004** → **OB-005**: 查询响应时间异常升高，部分复杂查询因等待I/O或内存交换而长时间处于运行状态，但无实际进展，表现为语句长时间running。
- **OB-016** → **OB-017**: CPU使用率持续高位，处理队列中的任务能力下降，导致更多的进程处于等待状态，进一步推高了系统负载平均值。
- **OB-017** → **OB-028**: 极高的系统负载（load average）意味着大量进程在等待I/O或CPU。当大量进程因内存交换（swap）或查询本身需要数据而等待磁盘I/O时，磁盘I/O队列长度激增，导致平均等待时间（await）持续升高。
- **OB-005** → **OB-028**: 大量长时间运行的查询（包括因内存交换而卡住的查询）持续占用数据库连接和后台进程，这些进程可能间歇性发起磁盘I/O请求（如读取数据页、写入临时文件），加剧了磁盘I/O队列的拥塞，进一步推高I/O等待时间。

## 误导假设

### 假设 1: C2-RC-01 — shared_buffers配置过高挤占OS cache

- 支持该假设的 OB: OB-004, OB-028
- 排除证据: 通过 gsql 连接数据库，执行 `SHOW shared_buffers;` 显示配置为 16GB，而服务器总内存为 128GB。同时，检查操作系统缓存使用 `free -h`，发现 `buff/cache` 仍有超过 80GB 可用，并未被完全挤占。且 `dbe_perf.shared_preload_stats` 显示 shared_buffers 命中率稳定在 99.8% 以上，排除因 shared_buffers 过大导致 OS cache 不足引发 swap 和 I/O 问题的假设。

### 假设 2: C2-RC-02 — work_mem过大致并发内存消耗

- 支持该假设的 OB: OB-016, OB-019
- 排除证据: 检查 `SHOW work_mem;` 显示为 64MB，属于合理范围。进一步查询 `dbe_perf.session_memory` 和 `dbe_perf.session_memory_detail` 视图，虽然看到部分会话内存使用较高，但计算其峰值总和远未达到 `work_mem * 并发数` 可能导致的突发性内存耗尽场景。同时，监控未发现大量 `temp files` 生成（OB-002），说明 work_mem 配置基本满足当前负载的排序和哈希操作需求，不是主要矛盾。

## 诊断过程

### 告警触发 [T+0m]

监控平台触发告警，显示数据库主节点磁盘平均等待时间（await）持续超过200ms（阈值50ms），同时部分业务接口响应时间（P99）从平均200ms飙升至5秒以上。

**观察到的现象**: OB-028, OB-004

### 排查过程 [T+10m]

DBA 首先登录服务器，使用 `iostat -x 1` 确认磁盘 await 指标持续高位，%util接近100%。同时 `top` 命令显示系统负载（load average）高达 48（机器为32核）。初步怀疑是存储性能问题或数据库内存配置不当导致大量换页。

**观察到的现象**: OB-028, OB-017, OB-020

**执行的命令**:

```sql
iostat -x 1
```

```sql
top
```

```sql
free -h
```

```sql
gsql -c "SHOW shared_buffers; SHOW work_mem;"
```

**关键发现**: 磁盘I/O饱和，系统负载极高。内存使用显示可用内存（free）极少，swap使用率已达30%且仍在增长。数据库 shared_buffers=16GB, work_mem=64MB。

**考虑的假设**: C2-RC-01, C2-RC-02
**排除的假设**: C2-RC-01 (通过检查 shared_buffers 配置和 OS cache 剩余空间排除), C2-RC-02 (通过检查 work_mem 配置和会话内存明细，未发现典型的大量并发大内存操作特征排除)

### 排查过程 [T+25m]

排除配置问题后，深入分析内存消耗和进程状态。检查系统日志 `/var/log/messages` 发现近期有 OOM Killer 记录，杀死了几个 gaussdb 进程。通过 `ps aux | grep gaussdb` 和 `gsql` 查询活动会话，发现大量活跃查询且部分长时间运行。

**观察到的现象**: OB-019, OB-005, OB-001

**执行的命令**:

```sql
grep -i 'oom' /var/log/messages
```

```sql
ps aux | grep gaussdb | head -20
```

```sql
gsql -c "SELECT pid, query_start, state, query FROM dbe_perf.session_memory_detail WHERE memory > 100*1024*1024 ORDER BY memory DESC LIMIT 10;"
```

```sql
gsql -c "SELECT count(*), state FROM dbe_perf.session_memory GROUP BY state;"
```

**关键发现**: 确认 OOM Killer 已触发。发现多个后端进程（pid）的 `RSS` 内存异常高，且通过 `dbe_perf.session_memory_detail` 视图观察到这些进程的 `memorytype` 为 'Session' 或 'Temp' 的内存持续增长，即使查询结束后也未回落。同时，`dbe_perf.session_memory` 显示大量 'active' 状态的查询。进一步检查这些活动查询的执行计划（`EXPLAIN ANALYZE`），发现很多都在进行全表扫描。

**考虑的假设**: C2-RC-04, C1-RC-01

### 根因确认 [T+40m]

结合内存持续增长和大量全表扫描的现象，定位根因。使用 `gs_ctl query -D /gaussdb/data` 确认主库状态正常，但备库复制有延迟。编写脚本周期性采集特定高内存进程的 `RSS` 和 `dbe_perf.session_memory_detail` 记录，确认内存泄漏模式。同时分析慢日志，确认全表扫描查询的来源。

**执行的命令**:

```sql
gs_ctl query -D /gaussdb/data
```

```sql
gsql -c "SELECT pg_sleep(10); SELECT pid, memorytype, memory, contextname FROM dbe_perf.session_memory_detail WHERE pid = <可疑PID> ORDER BY memory DESC;"
```

```sql
gsql -c "SELECT query, calls, total_time FROM dbe_perf.statement_history WHERE query LIKE '%seq scan%' ORDER BY total_time DESC LIMIT 5;"
```

**确认根因**: C2-RC-04, C1-RC-01
**证据**: 1. 进程动态内存泄漏：对几个高内存 PID 进行持续监控，发现其 'Session' 或 'Temp' 类型的内存每10秒增长数MB至数十MB，且无释放趋势，与查询是否结束无关。这是典型的内存泄漏特征（C2-RC-04）。2. 大量并发全表扫描：`dbe_perf.statement_history` 和当前活动会话分析显示，同一时段有超过50个并发查询在执行大表的全表扫描操作，这些查询本身消耗大量CPU并产生大量I/O请求（C1-RC-01）。两个根因叠加：内存泄漏导致频繁swap和OOM，高并发扫描推高CPU和系统负载，共同将磁盘I/O等待推向极限。

### 修复措施

采取紧急缓解和根本修复措施。

**修复操作**:

- 紧急重启出现内存泄漏的特定数据库服务进程（通过 `kill -TERM <PID>` 并依赖线程池或连接池重建连接），快速释放泄漏的内存。
- 对引发全表扫描的紧急业务查询，在应用侧临时添加索引或调整查询条件。
- 联系开发团队，提供内存持续增长的PID和上下文信息，定位并修复应用层或数据库驱动中可能导致内存泄漏的代码（如未正确释放游标、大量使用临时复杂类型）。
- 长期优化：对经常进行全表扫描的表，评估并创建合适的索引；调整数据库参数 `autovacuum` 和 `analyze` 策略，确保统计信息准确，避免优化器错误选择全表扫描。
