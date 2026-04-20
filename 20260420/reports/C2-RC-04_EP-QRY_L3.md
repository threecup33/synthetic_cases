# GaussDB主节点进程内存泄漏导致查询响应时间飙升

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `C2-RC-04_EP-QRY_L3` |
| 生成模式 | direct |
| 根因 | C2-RC-04 — 进程动态内存持续增长未释放 |
| 表象入口 | OB-004 — 查询响应时间异常升高 |
| 入口组 | EP-QRY |
| 复杂度等级 | L2 (score=7) |
| 链路深度 | 4 |
| 涉及 OB 数 | 5 |
| 误导假设数 | 1 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 主备
- 节点数: 2
- 数据库版本: GaussDB 6.0
- 关键配置:
  - `shared_buffers` = `32GB`
  - `work_mem` = `64MB`
  - `maintenance_work_mem` = `1GB`
  - `max_connections` = `1000`
  - `lock_timeout` = `30s`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| C2-RC-04 | RC | 进程动态内存持续增长未释放 | root_cause |
| OB-020 | OB | OS swap使用率持续上升 | intermediate |
| OB-028 | OB | 磁盘I/O等待率高（await持续高） | intermediate |
| OB-005 | OB | 语句长时间running无进展 | intermediate |
| OB-012 | OB | 锁等待时间超过lock_timeout | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | surface |

### 因果边

- **C2-RC-04** → **OB-020**: 数据库后台进程（如autovacuum launcher、WAL writer）或某个会话进程因内存泄漏导致其私有内存（如MemoryContext）持续增长，无法被释放回操作系统。当物理内存被这些进程耗尽后，操作系统开始将不活跃的内存页交换（swap）到磁盘，导致swap使用率持续上升。
- **OB-020** → **OB-028**: 由于大量内存页被交换到磁盘，当进程需要访问这些被交换出去的数据时，会产生大量的磁盘I/O操作（swap in/out）。这些额外的I/O请求与正常的数据库读写I/O（如数据文件、WAL）产生竞争，导致磁盘I/O队列变长，平均等待时间（await）持续升高。
- **OB-028** → **OB-005**: 磁盘I/O等待时间高，导致所有依赖磁盘I/O的数据库操作（如全表扫描、索引扫描、WAL写入、checkpoint刷脏）都变得极其缓慢。执行这些操作的SQL语句会长时间处于‘running’状态，但实际进展微乎其微，因为大部分时间在等待I/O完成。
- **OB-005** → **OB-012**: 长时间运行的语句（如大查询、DDL）会持有表锁或其他高级别锁。由于这些语句因I/O等待而执行缓慢，它们持锁的时间被异常拉长。其他需要访问相同对象的并发事务因此被阻塞，等待锁释放的时间超过了数据库配置的lock_timeout参数，导致锁等待超时错误。
- **OB-012** → **OB-004**: 大量并发查询因锁等待超时而失败或重试，应用层感知到的查询失败率或重试延迟增加。同时，即使未触发锁超时的查询，也因底层I/O性能低下而执行缓慢。从应用和用户视角看，整体查询响应时间（包括成功和失败/重试的）出现异常升高。

## 误导假设

### 假设 1: C2-RC-01 — shared_buffers配置过高挤占OS cache

- 支持该假设的 OB: OB-020, OB-028
- 排除证据: DBA检查了数据库配置文件postgresql.conf，发现shared_buffers配置为32GB，而服务器总物理内存为128GB，占比25%，属于合理范围（通常建议20%-25%）。同时，通过操作系统命令`free -h`观察，发现`buff/cache`列数值正常，且可用内存（available）在问题初期就迅速降至极低，这与shared_buffers静态分配后挤占cache的模式（可用内存缓慢下降）不符。关键证据是`top`命令显示，某个GaussDB进程的RES（常驻内存）和VIRT（虚拟内存）异常高且持续增长，指向了进程级的内存泄漏，而非共享内存配置问题。

## 诊断过程

### 告警触发 [T+0m]

DBA收到应用团队告警，多个核心业务查询响应时间（P99）从平时的毫秒级飙升至数十秒，部分查询超时失败。监控大盘显示数据库主节点（Primary）的查询平均响应时间曲线出现陡峭上升。

**观察到的现象**: OB-004

### 排查过程 [T+10m]

DBA首先登录主节点，使用gsql连接数据库，检查当前活动会话和锁等待情况。发现大量会话状态为‘active’，但执行时间很长。同时观察到一些会话因等待‘AccessShareLock’或‘RowExclusiveLock’而阻塞。

**观察到的现象**: OB-005, OB-012

**执行的命令**:

```sql
gsql -d postgres -c "SELECT pid, usename, application_name, state, query_start, now()-query_start as duration, query FROM dbe_perf.session WHERE state='active' ORDER BY duration DESC LIMIT 10;"
```

```sql
gsql -d postgres -c "SELECT blocked.pid AS blocked_pid, blocked.query AS blocked_query, blocking.pid AS blocking_pid, blocking.query AS blocking_query, now() - blocked.query_start AS blocked_duration FROM dbe_perf.waiting_events blocked JOIN dbe_perf.waiting_events blocking ON blocked.wait_event = 'lock' AND blocking.pid = any(pg_blocking_pids(blocked.pid)) LIMIT 5;"
```

**关键发现**: 发现多个长时间运行的查询（duration > 300s）阻塞了后续查询。这些慢查询本身是简单的SELECT或UPDATE，理论上不应执行这么久。初步怀疑是锁或I/O问题。

**考虑的假设**: B2-RC-01, C4-RC-01
**排除的假设**: B2-RC-01: 虽然观察到锁等待，但阻塞源（blocking query）本身也是简单查询且长时间running，说明根本原因不是某个事务故意持锁不放，而是阻塞源自身执行异常缓慢。

### 排查过程 [T+25m]

DBA转向检查系统资源。使用操作系统命令查看CPU、内存、磁盘I/O状态。发现CPU使用率不高，但磁盘util和await指标异常高。同时注意到swap使用率在持续增长。

**观察到的现象**: OB-020, OB-028

**执行的命令**:

```sql
top -b -n 1 | head -20
```

```sql
vmstat 2 5
```

```sql
iostat -x 2 5
```

```sql
free -h
```

**关键发现**: CPU idle > 60%。磁盘sda的util持续在90%以上，await高达500ms以上。Swap已使用16GB（总32GB），且`si`/`so`（swap in/out）有持续活动。物理内存几乎耗尽。这解释了I/O等待高和查询缓慢的原因。DBA开始排查内存耗尽的原因。

**考虑的假设**: C2-RC-01, C2-RC-02, C2-RC-04
**排除的假设**: C2-RC-01: 检查shared_buffers配置为32GB（总内存128GB），比例合理。`free -h`显示available内存在问题开始后迅速耗尽，不符合cache被缓慢挤占的模式。, C2-RC-02: 检查work_mem=64MB，并发会话数约200，理论最大消耗约12.8GB，不足以导致swap持续增长。且通过`dbe_perf.session_memory`视图未发现异常大的work_mem使用。

### 根因确认 [T+40m]

DBA聚焦于进程级内存使用。使用`top`命令按内存排序，发现一个名为`gaussdb: walsender`的进程RES和VIRT异常高（RES 45GB， VIRT 80GB），且仍在缓慢增长。该进程负责向备库发送WAL日志。通过GaussDB内部视图进一步分析该进程的内存上下文。

**执行的命令**:

```sql
ps aux | grep gaussdb | grep -v grep | sort -k4 -rn | head -5
```

```sql
gsql -d postgres -c "SELECT pid, contextname, level, totalsize, freesize FROM dbe_perf.memory_context WHERE pid = <可疑walsender进程PID> ORDER BY totalsize DESC LIMIT 10;"
```

**确认根因**: C2-RC-04
**证据**: 内存上下文查询显示，该walsender进程下的某个MemoryContext（名为`LogicalDecodingContext`）的`totalsize`异常巨大（超过40GB），且`freesize`几乎为0，表明该上下文分配了大量内存但从未被释放或重置。结合进程角色（walsender）和持续增长的内存消耗，判断为逻辑解码相关模块存在内存泄漏，导致进程动态内存持续增长，最终耗尽系统内存，触发swap和I/O性能劣化。

### 修复措施

由于是主备复制进程的内存泄漏，直接重启会影响复制。采取分步操作：1. 临时增加swap空间以缓解OOM风险。2. 在业务低峰期，通过cm_ctl在主节点执行switchover，将主备角色互换，使有问题的原主节点变为备库。3. 重启新的备库（原主库）的数据库实例，释放泄漏的内存。4. 观察新的主库walsender进程内存是否正常。5. 收集核心转储和日志，联系华为技术支持分析具体泄漏原因并获取补丁。

**修复操作**:

- 使用`swapoff`和`swapon`临时增加swap分区大小。
- 执行 `cm_ctl switchover -n <节点名> -D <新的主DN数据目录>` 进行主备切换。
- 在新的备库上执行 `gs_ctl restart -D <数据目录>` 重启实例。
- 监控新的主备复制状态和walsender进程内存使用情况。
