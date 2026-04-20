# 高并发复杂查询因work_mem配置过大触发OOM，间接导致CPU饱和告警

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `C2-RC-02_EP-CPU_L3` |
| 生成模式 | direct |
| 根因 | C2-RC-02 — work_mem过大致并发内存消耗 |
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
  - `work_mem` = `512MB`
  - `shared_buffers` = `16GB`
  - `max_connections` = `500`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| C2-RC-02 | RC | work_mem过大致并发内存消耗 | root_cause |
| OB-019 | OB | OOM Killer触发 | intermediate |
| OB-020 | OB | OS swap使用率持续上升 | intermediate |
| OB-028 | OB | 磁盘I/O等待率高（await持续高） | intermediate |
| OB-017 | OB | load average超过CPU核数 | intermediate |
| OB-016 | OB | CPU使用率持续超过90% | surface |

### 因果边

- **C2-RC-02** → **OB-019**: work_mem参数设置过大（如512MB），当大量并发查询（如复杂排序、Hash Join）同时执行时，每个后端进程都会尝试分配其配置的work_mem内存。并发数乘以work_mem的值可能迅速超过物理内存总量，导致操作系统内存耗尽，触发OOM Killer杀死进程以释放内存。
- **OB-019** → **OB-020**: OOM Killer触发后，系统为了维持运行，会将部分内存页交换（swap）到磁盘，以腾出物理内存空间。由于内存压力持续存在，swap使用率会持续上升。
- **OB-020** → **OB-028**: swap活动涉及大量的磁盘I/O操作（换入/换出）。当swap使用率持续高企时，磁盘I/O队列变长，导致I/O等待时间（await）显著升高，表现为磁盘I/O等待率高。
- **OB-028** → **OB-017**: 高I/O等待导致大量进程（包括数据库后端进程和系统进程）被阻塞在I/O操作上，处于不可中断睡眠（D状态）的进程数激增。这些进程计入系统负载（load average），导致load average值远超CPU物理核心数。
- **OB-017** → **OB-016**: 虽然大量进程因I/O等待而阻塞，但一旦I/O操作完成，这些进程会迅速转为可运行状态（R状态），争抢CPU时间片。同时，系统内核处理中断、调度和内存管理（包括swap）的开销也急剧增加。这种因I/O阻塞和进程调度风暴导致的上下文切换激增，使得CPU大量时间消耗在内核态，最终表现为用户可见的CPU使用率持续超过90%。

## 误导假设

### 假设 1: C2-RC-01 — shared_buffers配置过高挤占OS cache

- 支持该假设的 OB: OB-019, OB-020
- 排除证据: 通过gsql连接数据库，查询关键内存配置：`SHOW shared_buffers;` 结果显示 shared_buffers 配置为 16GB，而服务器总物理内存为 64GB，占比仅为25%，处于合理范围（通常建议20%-25%）。同时，检查 `/proc/meminfo` 发现 `MemFree` 和 `Cached` 在故障前数值正常，并未出现操作系统缓存被严重挤占的迹象。因此排除此假设。

## 诊断过程

### 告警触发 [T+0m]

监控平台触发主数据库节点CPU使用率持续超过95%的告警，持续时间超过10分钟。同时伴随系统负载（load average）异常升高。

**观察到的现象**: OB-016, OB-017

### 排查过程 [T+5m]

DBA登录故障主节点，首先使用top命令确认CPU使用率确实很高，且系统负载（load avg）高达48（机器为16核）。使用`gsql`连接数据库，检查当前活动会话和资源等待。

**观察到的现象**: OB-018, OB-028, OB-020

**执行的命令**:

```sql
top -c -u omm
```

```sql
gsql -p 5432 -d postgres -c "SELECT pid, query, state, wait_event_type, wait_event FROM dbe_perf.session_stat WHERE state != 'idle';"
```

```sql
free -h
```

```sql
vmstat 2 5
```

**关键发现**: 1. top显示`kworker`和`gsql`进程CPU占用高。2. gsql查询显示大量会话处于‘active’状态，执行复杂的多表关联查询（包含ORDER BY和GROUP BY）。3. `vmstat`显示`si`（swap in）和`so`（swap out）数值持续非零，`wa`（I/O等待）百分比很高。

**考虑的假设**: C2-RC-01, C2-RC-02, C1-RC-01
**排除的假设**: C1-RC-01：虽然查询复杂，但检查执行计划未发现异常的全表扫描，且历史同期查询性能正常。

### 根因确认 [T+20m]

深入排查内存使用情况。检查系统日志发现OOM Killer记录。分析数据库内存配置与并发查询模式。

**确认根因**: C2-RC-02
**证据**: 1. 检查`/var/log/messages`发现多条`gsql`进程被OOM Killer杀死的记录（OB-019）。2. 查询数据库参数：`gsql -c 'SHOW work_mem;'` 结果显示`work_mem`被设置为512MB。3. 结合`dbe_perf.session_stat`历史快照，估算故障时段并发执行复杂排序/聚合查询的会话数约30个。潜在峰值内存需求为 30 * 512MB = 15GB，这还不包括shared_buffers和其他内存开销，极易触发系统OOM。4. 与开发团队确认，当天上线了新报表功能，并发执行了上述复杂查询。

### 修复措施

临时降低work_mem，优化查询，并制定长期配置策略。

**修复操作**:

- 1. 紧急通过gsql执行：`ALTER SYSTEM SET work_mem TO '64MB';` 并`SELECT pg_reload_conf();` 使配置生效。
- 2. 通知应用方暂时降低报表查询的并发度。
- 3. 对引发高内存消耗的查询进行优化，检查是否可添加更有效的索引以减少排序数据量。
- 4. 制定work_mem分级配置策略，在postgresql.conf中针对不同业务用户设置不同的work_mem值。
