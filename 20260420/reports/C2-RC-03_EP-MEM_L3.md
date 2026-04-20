# 应用长连接内存泄漏导致主库OOM触发与查询性能劣化

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `C2-RC-03_EP-MEM_L3` |
| 生成模式 | direct |
| 根因 | C2-RC-03 — 长连接内存泄漏未释放 |
| 表象入口 | OB-019 — OOM Killer触发 |
| 入口组 | EP-MEM |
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
  - `shared_buffers` = `16GB`
  - `work_mem` = `64MB`
  - `max_connections` = `1000`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| C2-RC-03 | RC | 长连接内存泄漏未释放 | root_cause |
| OB-022 | OB | 进程other内存使用率高 | intermediate |
| OB-020 | OB | OS swap使用率持续上升 | intermediate |
| OB-028 | OB | 磁盘I/O等待率高（await持续高） | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | intermediate |
| OB-019 | OB | OOM Killer触发 | surface |

### 因果边

- **C2-RC-03** → **OB-022**: 应用层长连接会话（如连接池）存在内存泄漏，导致数据库后端进程的私有内存（如palloc分配的内存）持续增长，无法被释放，表现为进程的‘other’内存使用率不断攀升。
- **OB-022** → **OB-020**: 多个数据库后端进程的私有内存持续增长，导致系统物理内存（RAM）被大量占用。当物理内存不足时，操作系统开始将不活跃的内存页交换（swap）到磁盘，以腾出物理内存空间，导致swap使用率持续上升。
- **OB-020** → **OB-028**: 频繁的内存页交换（swap in/out）产生了大量的磁盘I/O操作，这些I/O操作与正常的数据库读写I/O产生竞争，导致磁盘I/O队列变长，平均等待时间（await）持续升高。
- **OB-028** → **OB-004**: 磁盘I/O等待时间升高，导致所有依赖磁盘I/O的数据库操作（如读取数据页、写入WAL日志）变慢，进而使得SQL查询的整体响应时间异常升高。
- **OB-004** → **OB-019**: 系统内存持续被泄漏进程占用，swap已无法缓解压力。当系统物理内存和swap空间均接近耗尽时，内核的OOM Killer被触发，选择并杀死占用内存最多的进程（通常是泄漏最严重的数据库后端进程），以回收内存防止系统崩溃。

## 误导假设

### 假设 1: C2-RC-01 — shared_buffers配置过高挤占OS cache

- 支持该假设的 OB: OB-020, OB-028
- 排除证据: 通过 gsql 连接数据库，使用 `SHOW shared_buffers;` 命令查看，其值为 '16GB'。而服务器总物理内存为64GB，shared_buffers占比25%，符合GaussDB最佳实践（通常建议为总内存的25%-40%）。同时，查询 `dbe_perf.session_memory` 和 `dbe_perf.session_memory_detail` 视图，发现大量会话的‘used memory’和‘peak memory’持续增长，且与连接建立时间正相关，而shared_buffers是全局共享且大小固定的，不会导致单个进程内存持续增长。这排除了shared_buffers配置过高的问题。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发告警：1）主库节点物理内存使用率超过95%；2）swap使用率在30分钟内从5%上升至60%；3）随后收到‘进程被OOM Killer终止’的告警，被杀的进程PID为 gaussdb 数据库主进程。同时，业务侧反馈部分查询响应时间显著变慢。

**观察到的现象**: OB-019, OB-020, OB-004

### 排查过程 [T+15m]

登录主库节点进行排查。首先检查系统内存概况，然后检查数据库配置和内存使用情况。

**观察到的现象**: OB-020, OB-028, OB-018

**执行的命令**:

```sql
free -h
```

```sql
vmstat 2 5
```

```sql
gsql -d postgres -c "SHOW shared_buffers;"
```

```sql
gsql -d postgres -c "SELECT pid, query_start, state, query FROM pg_stat_activity WHERE state != 'idle' ORDER BY query_start DESC LIMIT 10;"
```

**关键发现**: 1. `free -h` 显示内存几乎耗尽，swap持续写入。`vmstat` 显示si/so（swap in/out）持续非零，wa（I/O等待）指标高达50%。2. `SHOW shared_buffers` 结果为16GB。3. `pg_stat_activity` 显示大量长时间运行的查询，状态为‘active’。初步怀疑是shared_buffers过大或大量并发查询导致内存压力。

**考虑的假设**: C2-RC-01
**排除的假设**: C2-RC-01 (shared_buffers配置过高挤占OS cache)：shared_buffers为16GB，在64GB总内存中占比合理，且是静态分配，不会动态增长导致swap持续上升。

### 根因确认 [T+45m]

深入分析数据库进程级别的内存使用。重点排查是否存在内存泄漏。

**确认根因**: C2-RC-03
**证据**: 1. 使用 `top` 命令按内存排序，发现多个 `gaussdb` 后端进程的 `RES` 内存远高于正常水平（数百MB至数GB），且 `SHR` 部分较小，说明是私有内存占用高。2. 通过 gsql 查询 GaussDB 内存视图：`SELECT * FROM dbe_perf.session_memory_detail WHERE sessid IN (SELECT pid FROM pg_stat_activity WHERE application_name = 'MyAppPool') ORDER BY totalsize DESC;`。发现来自应用连接池（'MyAppPool'）的会话，其 `used_memory` 和 `peak_memory` 异常高，且与连接持续时间（通过 `pg_stat_activity.backend_start` 计算）呈强正相关。一个已连接超过48小时的会话，其 `used_memory` 达到了1.2GB，而新建连接仅几十MB。3. 进一步分析应用日志，发现该版本的应用连接池在特定业务逻辑路径下，存在未正确释放查询中间结果内存的bug。这确认了根因是应用长连接存在内存泄漏，导致数据库后端进程私有内存持续增长，最终耗尽系统内存触发OOM。

### 修复措施

修复内存泄漏问题并重启受影响连接以释放内存。

**修复操作**:

- 1. 协调应用团队，紧急修复连接池内存泄漏的代码缺陷。
- 2. 在业务低峰期，通过 `SELECT pg_terminate_backend(pid) FROM pg_stat_activity WHERE application_name = 'MyAppPool' AND state = 'idle';` 谨慎终止泄漏严重的空闲长连接，快速回收内存。
- 3. 临时调整连接池配置，缩短连接最大存活时间（maxLifetime），强制定期重建连接以释放泄漏的内存。
- 4. 加强监控，对 `dbe_perf.session_memory` 中会话内存使用设置告警阈值，以便早期发现类似问题。
