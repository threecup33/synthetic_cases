# 高并发报表查询因work_mem配置过高触发OOM与CPU饱和

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `C2-RC-02_EP-CPU_L4` |
| 生成模式 | direct |
| 根因 | C2-RC-02 — work_mem过大致并发内存消耗 |
| 表象入口 | OB-016 — CPU使用率持续超过90% |
| 入口组 | EP-CPU |
| 复杂度等级 | L3 (score=11) |
| 链路深度 | 5 |
| 涉及 OB 数 | 7 |
| 误导假设数 | 2 |
| 根因汇聚数 | 2 |

## 环境信息

- 集群类型: 分布式
- 节点数: 3
- 数据库版本: GaussDB 6.0
- 关键配置:
  - `work_mem` = `1GB`
  - `shared_buffers` = `16GB`
  - `max_connections` = `500`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| C2-RC-02 | RC | work_mem过大致并发内存消耗 | root_cause |
| C1-RC-05 | RC | 大量复杂排序/聚合并发执行 | root_cause |
| OB-002 | OB | 磁盘排序/Hash溢出（temp files生成） | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | intermediate |
| OB-005 | OB | 语句长时间running无进展 | intermediate |
| OB-019 | OB | OOM Killer触发 | intermediate |
| OB-020 | OB | OS swap使用率持续上升 | intermediate |
| OB-028 | OB | 磁盘I/O等待率高（await持续高） | intermediate |
| OB-016 | OB | CPU使用率持续超过90% | surface |

### 因果边

- **C2-RC-02** → **OB-019**: work_mem配置过高（如1GB），当大量并发查询同时执行排序/聚合操作时，每个会话都会尝试分配其配置的work_mem内存，导致物理内存被迅速耗尽，触发Linux OOM Killer杀死进程以释放内存。
- **OB-019** → **OB-020**: OOM Killer杀死部分数据库进程后，系统内存压力暂时缓解，但活跃进程的内存页被频繁换出到swap分区以应对持续的内存申请，导致swap使用率持续上升。
- **OB-020** → **OB-028**: 由于大量内存页被换出到swap，当进程需要访问这些数据时，会产生大量的磁盘I/O（换入/换出），导致磁盘I/O队列堆积，await时间持续升高。
- **OB-028** → **OB-016**: 高I/O等待导致大量进程处于D状态（不可中断睡眠），CPU空闲时间减少。同时，系统需要消耗额外的CPU资源来处理中断、上下文切换和内存管理（如页错误处理），使得CPU使用率持续处于高位。
- **C1-RC-05** → **OB-002**: 业务高峰期并发执行大量包含排序（ORDER BY）和聚合（GROUP BY）的报表查询，每个查询都需要在内存或磁盘上进行大量计算。
- **OB-002** → **OB-004**: 当work_mem不足以容纳排序或哈希表时，查询被迫使用磁盘临时文件，磁盘I/O速度远慢于内存，导致单个查询的响应时间显著增加。
- **OB-004** → **OB-005**: 响应时间升高的查询在系统中堆积，从用户角度看，这些查询长时间处于‘running’状态而无进展，实际上是在等待磁盘I/O或CPU调度。
- **OB-005** → **OB-016**: 大量长时间运行的查询持续占用数据库工作线程，这些线程在执行排序、聚合等CPU密集型操作或等待I/O后的数据处理，导致CPU持续高负载。

## 误导假设

### 假设 1: C2-RC-01 — shared_buffers配置过高挤占OS cache

- 支持该假设的 OB: OB-019, OB-020
- 排除证据: 通过 gsql 连接数据库，执行 `SHOW shared_buffers;` 显示值为 '16GB'。服务器总内存为64GB。计算得出 shared_buffers 占比约为25%，处于GaussDB推荐范围（25%-40%）内，并未过度挤占OS cache。同时，观察 `dbe_perf.os_runtime` 视图中的 `memory_total` 和 `memory_free`，发现 `memory_free` 极低但 `cached` 也很低，说明内存是被进程消耗而非被shared_buffers静态占用。

### 假设 2: C2-RC-03 — 长连接内存泄漏未释放

- 支持该假设的 OB: OB-019, OB-020
- 排除证据: 检查长时间存活的会话内存使用。执行SQL: `SELECT pid, query_start, state_change, state, substr(query,1,50) FROM dbe_perf.session_memory_detail ORDER BY totalsize DESC LIMIT 10;` 发现内存使用最高的会话其查询均为活跃的报表SQL，且 `state_change` 时间较新。重启其中一个高内存会话后，其内存被释放，但系统整体内存压力并未得到根本性缓解，说明问题根源是并发模式下的内存需求峰值，而非单个连接的内存泄漏累积。

## 诊断过程

### 告警触发 [T+0m]

监控平台触发CPU使用率告警，显示某业务CN节点的CPU使用率持续超过95%，持续10分钟。同时，该节点上的数据库查询响应时间P99指标出现尖峰。

**观察到的现象**: OB-016, OB-004

### 排查过程 [T+5m]

DBA登录告警节点，首先使用top命令确认CPU和内存情况。发现load average（OB-017）高达48（机器为16核）。内存几乎耗尽，swap使用率（OB-020）在快速上升。系统日志 /var/log/messages 中发现有postgres进程被OOM Killer杀死的记录（OB-019）。初步判断为内存问题引发连锁反应。

使用gsql连接数据库，检查当前活动会话和资源等待。

**观察到的现象**: OB-017, OB-018, OB-019, OB-020, OB-005

**执行的命令**:

```sql
top -c -u omm
```

```sql
grep -i 'killed process' /var/log/messages | tail -5
```

```sql
free -h
```

```sql
gsql -p 25308 -d postgres -c "SELECT count(*), state FROM dbe_perf.session_stat_activity GROUP BY state;"
```

```sql
gsql -p 25308 -d postgres -c "SELECT pid, query_start, state, wait_event_type, wait_event, substr(query,1,100) FROM dbe_perf.session_stat_activity WHERE state='active' ORDER BY query_start LIMIT 20;"
```

**关键发现**: 1. top显示多个gsql进程CPU占用高，且内存VIRT和RES值巨大。2. 数据库中有超过100个active状态的会话（OB-018），其查询多为包含复杂GROUP BY和ORDER BY的报表SQL。3. 大量会话的wait_event_type为 'IO'，wait_event为 'DataFileRead' 或 'BufFileRead'（暗示磁盘临时文件）。

**考虑的假设**: C2-RC-01, C2-RC-03, C2-RC-02, C1-RC-05
**排除的假设**: C2-RC-01 (通过检查shared_buffers配置和系统内存构成排除), C2-RC-03 (通过分析会话内存详情和重启测试排除)

### 根因确认 [T+25m]

聚焦于work_mem配置和并发查询模式。检查数据库参数和当前查询的磁盘临时文件使用情况。

**确认根因**: C2-RC-02, C1-RC-05
**证据**: 1. 执行 `SHOW work_mem;` 显示为 '1GB'。这是一个非常高的设置。
2. 执行SQL查询临时文件使用: `SELECT pid, query_start, temp_files, temp_bytes FROM dbe_perf.session_stat_activity WHERE temp_files > 0 ORDER BY temp_bytes DESC LIMIT 10;` 发现多个活跃会话产生了数GB的临时文件（OB-002），证实了内存排序溢出到磁盘。
3. 估算内存消耗：假设50个并发复杂查询，每个尝试使用1GB work_mem，峰值内存需求可达50GB，远超节点物理内存，这直接解释了OOM的发生（C2-RC-02）。
4. 业务确认此时正是每日报表生成高峰，大量用户同时触发复杂查询（C1-RC-05）。两个根因共同作用：高work_mem设置放大了高并发复杂查询的内存需求，导致内存耗尽、触发OOM和Swap，进而引发高I/O等待和CPU资源争抢，最终表现为CPU饱和。

### 修复措施

临时降低work_mem以快速缓解内存压力，并优化查询与业务模式。

**修复操作**:

- 在业务低峰期，使用gsql执行: `ALTER SYSTEM SET work_mem TO '64MB';` 并重启该CN节点使参数生效。
- 建议业务将报表查询改为异步任务或错峰执行，避免高并发。
- 对频繁使用排序/聚合的报表SQL进行审查，考虑增加合适的索引（B1-RC-01）或使用物化视图，从根本上减少排序数据量和内存需求。
- 设置 per-query 内存限制，防止单个查询过度消耗资源。
