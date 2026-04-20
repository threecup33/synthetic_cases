# GaussDB主节点因后端进程内存泄漏触发swap，导致CPU饱和告警

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `C2-RC-04_EP-CPU_L3` |
| 生成模式 | direct |
| 根因 | C2-RC-04 — 进程动态内存持续增长未释放 |
| 表象入口 | OB-016 — CPU使用率持续超过90% |
| 入口组 | EP-CPU |
| 复杂度等级 | L2 (score=7) |
| 链路深度 | 4 |
| 涉及 OB 数 | 5 |
| 误导假设数 | 1 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 主备
- 节点数: 2
- 数据库版本: openGauss 5.0.0
- 关键配置:
  - `shared_buffers` = `16GB`
  - `work_mem` = `64MB`
  - `max_connections` = `1000`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| C2-RC-04 | RC | 进程动态内存持续增长未释放 | root_cause |
| OB-022 | OB | 进程other内存使用率高 | intermediate |
| OB-020 | OB | OS swap使用率持续上升 | intermediate |
| OB-028 | OB | 磁盘I/O等待率高（await持续高） | intermediate |
| OB-017 | OB | load average超过CPU核数 | intermediate |
| OB-016 | OB | CPU使用率持续超过90% | surface |

### 因果边

- **C2-RC-04** → **OB-022**: 数据库后端进程（backend process）在执行复杂查询或处理大量数据时，其动态内存（如用于排序、哈希、临时结果集的内存）持续分配但未及时释放，导致进程的RSS（常驻内存）和USS（独占内存）持续增长，在操作系统层面表现为进程的‘other’内存使用率异常高。
- **OB-022** → **OB-020**: 多个数据库进程的‘other’内存持续增长，导致系统物理内存（RAM）被快速耗尽。操作系统为了维持系统运行，开始将部分不活跃的内存页交换（swap out）到磁盘上的交换分区，导致swap使用率持续上升。
- **OB-020** → **OB-028**: 当发生内存交换（swap）时，原本应在内存中进行的操作（如内存页的换入/换出）变成了磁盘I/O操作。这些额外的、随机的磁盘I/O与数据库本身的读写I/O叠加，导致磁盘设备的平均等待时间（await）和I/O队列长度（avgqu-sz）显著升高。
- **OB-028** → **OB-017**: 高磁盘I/O等待导致大量进程（包括数据库后端进程和系统进程）被阻塞在I/O操作上，处于‘D’（不可中断睡眠）状态。这些处于等待状态的进程被计入系统负载（load average），导致load average数值持续超过CPU物理核心数。
- **OB-017** → **OB-016**: 高系统负载意味着大量进程在竞争CPU时间片。虽然很多进程因I/O等待而阻塞，但一旦I/O完成，它们会立即变为可运行状态（R状态），与正常运行的进程激烈争抢CPU。同时，系统内核处理中断、上下文切换和内存管理的开销也急剧增加，最终表现为CPU使用率持续超过90%。

## 误导假设

### 假设 1: C2-RC-01 — shared_buffers配置过高挤占OS cache

- 支持该假设的 OB: OB-020, OB-028
- 排除证据: 通过 `gsql -c "show shared_buffers;"` 查询，发现 shared_buffers 配置为 16GB，而服务器总内存为 64GB，占比25%，属于合理范围。进一步使用 `free -h` 和 `cat /proc/meminfo` 观察，发现 `MemFree` 和 `Cached` 在内存紧张初期就已降至很低，而 `SwapCached` 很小，说明是进程私有内存（非page cache）被大量占用导致swap，而非shared_buffers挤占。使用 `top` 命令按 `RES` 排序，确认是多个 `gaussdb` 后端进程的私有内存（RSS）异常高，与C2-RC-01描述的机制不符。

## 诊断过程

### 告警触发 [T+0m]

监控平台触发主机CPU使用率持续超过95%的告警，告警持续15分钟未恢复。通过SSH登录主节点，使用 `top` 命令确认 `%Cpu(s)` 的 `us` 和 `sy` 合计超过90%，系统负载 `load average` 显示为 32（机器为16核）。

**观察到的现象**: OB-016, OB-017

### 排查过程 [T+10m]

首先怀疑是业务查询导致CPU争抢。使用 `gsql` 连接数据库，查询 `dbe_perf.session_stat` 和 `pg_stat_activity`，发现大量活跃查询，但执行时间普遍较长，状态多为 `active`。同时，使用 `iostat -x 1` 观察磁盘，发现 `await` 指标持续在100ms以上，`%util` 接近100%，I/O成为瓶颈。检查内存使用，`free -h` 显示可用内存几乎为0，swap使用率已达40%且仍在增长。

**观察到的现象**: OB-018, OB-028, OB-020

**执行的命令**:

```sql
top
```

```sql
gsql -d postgres -c "SELECT pid, query_start, state, query FROM pg_stat_activity WHERE state='active' ORDER BY query_start LIMIT 10;"
```

```sql
iostat -x 1
```

```sql
free -h
```

**关键发现**: 1. 大量活跃长查询。2. 磁盘I/O等待异常高。3. 物理内存耗尽，swap使用率高且持续增长。

**考虑的假设**: C2-RC-01, C4-RC-01, C2-RC-04
**排除的假设**: C2-RC-01：通过检查 shared_buffers 配置和内存构成，排除此假设。C4-RC-01：虽然观察到随机读负载高，但这是结果而非原因，根源在于内存不足引发swap。

### 根因确认 [T+25m]

聚焦于内存问题。使用 `ps aux --sort=-rss | head -20` 发现多个 `gaussdb` 后端进程的 RSS 内存异常高（单个超过2GB）。通过 `gsql` 查询 `dbe_perf.session_memory` 视图，定位到几个特定会话的 `used_ dynamic_memory` 字段值巨大且持续增长，与它们执行的复杂报表查询相关联。这些查询涉及多张大表的哈希连接和排序，理论上应在查询结束后释放 work_mem，但观察发现进程内存并未回落。结合 `dbe_perf.memory_node_detail` 中 `Dynamic Used Memory` 节点的持续增长趋势，判断存在内存泄漏。

**确认根因**: C2-RC-04
**证据**: 1. `ps` 和 `top` 显示特定 `gaussdb` 进程的私有内存（RSS）异常高且只增不减。2. `dbe_perf.session_memory` 视图显示对应会话的 `used_ dynamic_memory` 持续处于高位（如超过1GB），即使查询已执行完毕。3. 通过 `gsql` 执行 `SELECT pg_terminate_backend(pid);` 终止可疑进程后，系统 `free` 内存立即回升，swap停止增长，磁盘 `await` 和 CPU 使用率在几分钟内逐渐恢复正常。这证实了是进程动态内存未释放导致的内存耗尽连锁反应。

### 修复措施

临时措施：终止已确认存在内存异常增长的会话进程，并重启对应的应用连接池，快速恢复业务。根本措施：1. 联系开发团队，分析并修复导致内存泄漏的特定复杂查询逻辑或存储过程。2. 在数据库层面，对疑似问题的查询会话设置 `statement_mem` 限制。3. 加强监控，对 `dbe_perf.session_memory` 中 `used_ dynamic_memory` 过高的会话设置告警。4. 评估并优化相关表的索引，减少哈希连接和排序所需的内存。

**修复操作**:

- 使用 `SELECT pg_terminate_backend(pid);` 终止内存异常进程。
- 重启应用连接池。
- 与开发团队协同分析问题查询代码。
- 优化相关表索引，增加 `statement_mem` 限制。
