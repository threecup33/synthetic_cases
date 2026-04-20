# 并发报表查询引发内存耗尽，导致系统负载与CPU飙升

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `C2-RC-05_EP-CPU_L3` |
| 生成模式 | direct |
| 根因 | C2-RC-05 — 大量并发hash join同时持有内存 |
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
  - `work_mem` = `64MB`
  - `shared_buffers` = `16GB`
  - `max_connections` = `500`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| C2-RC-05 | RC | 大量并发hash join同时持有内存 | root_cause |
| OB-019 | OB | OOM Killer触发 | intermediate |
| OB-020 | OB | OS swap使用率持续上升 | intermediate |
| OB-028 | OB | 磁盘I/O等待率高（await持续高） | intermediate |
| OB-017 | OB | load average超过CPU核数 | intermediate |
| OB-016 | OB | CPU使用率持续超过90% | surface |

### 因果边

- **C2-RC-05** → **OB-019**: 大量并发查询同时执行hash join操作，每个hash join都需要在work_mem中构建哈希表，导致数据库进程总内存需求急剧增加，超过系统物理内存上限，触发Linux OOM Killer强制终止进程以释放内存。
- **OB-019** → **OB-020**: OOM Killer虽然终止了部分进程，但内存压力并未根本缓解。系统开始将不活跃的内存页交换（swap）到磁盘，以腾出物理内存给活跃进程，导致swap使用率持续上升。
- **OB-020** → **OB-028**: swap活动导致大量额外的磁盘I/O（页面换入/换出），与数据库本身的I/O请求产生严重争抢，磁盘队列长度增加，I/O等待时间（await）显著升高。
- **OB-028** → **OB-017**: 高I/O等待导致大量进程被阻塞在I/O操作上，处于不可中断睡眠（D状态）的进程数激增，这些进程计入系统负载（load average），使得load average值远超CPU物理核数。
- **OB-017** → **OB-016**: 系统负载极高，大量进程在就绪队列中等待CPU调度。一旦I/O操作完成，这些被唤醒的进程会立即争夺CPU资源执行计算，导致CPU在用户态和内核态（处理I/O中断、上下文切换、内存管理）的使用率都持续处于高位。

## 误导假设

### 假设 1: C2-RC-01 — shared_buffers配置过高挤占OS cache

- 支持该假设的 OB: OB-019, OB-020
- 排除证据: 通过 gsql 连接数据库，使用 `SHOW shared_buffers;` 命令检查配置，发现 shared_buffers 设置为 16GB，而服务器总内存为 64GB，占比25%，处于合理范围。同时，通过操作系统命令 `free -h` 观察，在内存压力出现前，`buff/cache` 项数值正常，并未观察到因 shared_buffers 过大导致 OS cache 被急剧挤压的现象。内存压力的出现与特定业务高峰（并发报表查询）时间点完全吻合，而非持续存在。

## 诊断过程

### 告警触发 [T+0m]

监控平台触发CPU使用率告警，显示数据库主节点CPU使用率持续超过95%，持续10分钟。同时，业务侧反馈多个报表查询超时。

**观察到的现象**: OB-016

### 排查过程 [T+5m]

DBA登录服务器，首先检查系统整体状态。使用top命令发现 load average 高达 48（机器为16核）。使用 `iostat -x 1` 查看磁盘，发现 await 持续在 200ms 以上，util接近100%。检查 `/var/log/messages` 发现近期有 `oom-killer` 日志，记录杀死了几个 postgres 子进程。使用 `free -h` 和 `vmstat 1` 发现 swap 使用率从平时的 0% 增长到了 30% 且还在上升。

**观察到的现象**: OB-017, OB-028, OB-019, OB-020

**执行的命令**:

```sql
top
```

```sql
iostat -x 1
```

```sql
grep -i oom /var/log/messages
```

```sql
free -h
```

```sql
vmstat 1
```

**关键发现**: 系统负载极高，磁盘I/O等待严重，存在OOM事件，swap使用率异常增长。

**考虑的假设**: C2-RC-01, C2-RC-05
**排除的假设**: C2-RC-01 (通过检查 shared_buffers 配置和内存历史使用趋势排除)

### 根因确认 [T+20m]

怀疑是数据库内部内存使用导致。使用 gsql 连接数据库，查询当前活跃会话的内存使用和执行的SQL。发现大量会话处于 active 状态，执行着类似的多表关联报表查询。通过分析其执行计划（explain analyze），确认这些查询都使用了 Hash Join，且哈希表大小估计远超配置的 work_mem（64MB）。进一步查询 `dbe_perf.session_memory` 和 `dbe_perf.session_memory_detail` 视图，确认有超过30个会话的 `used_memory` 超过100MB，且内存主要用在 `hash_mem` 上。估算总内存消耗远超物理内存。

**确认根因**: C2-RC-05
**证据**: 1. `SELECT pid, query, state FROM dbe_perf.session_statistics WHERE state='active';` 显示大量活跃报表查询。
2. 对其中几个查询执行 `EXPLAIN (ANALYZE, BUFFERS) ...`，执行计划显示 `Hash Join` 且 `Peak Memory Usage` 字段显示为 120MB~180MB。
3. `SELECT * FROM dbe_perf.session_memory_detail WHERE memtype='hash_mem' ORDER BY totalsize DESC LIMIT 20;` 显示多个会话的 hash_mem 使用量在 70MB~150MB 之间。
4. 结合时间点，该现象与业务方启动的定时并发报表任务完全吻合。

### 修复措施

临时措施是联系业务方暂停部分报表任务，并 kill 掉部分正在执行的耗内存查询。长期措施包括：1. 优化报表SQL，增加有效的过滤条件或使用索引避免全表扫描和巨大的Hash Join。2. 调整业务调度，错峰执行大型报表查询。3. 评估并适当调低 `work_mem` 参数，强制优化器更早使用磁盘临时文件，以牺牲单查询性能为代价换取系统整体稳定性。4. 考虑对报表查询使用资源池（resource pool）进行内存限制。

**修复操作**:

- 使用 `SELECT pg_terminate_backend(pid) FROM ...` 终止部分高内存查询会话
- 与业务团队协调暂停任务
- 计划进行SQL评审和索引优化
- 在测试环境调整 `work_mem` 并观察影响
