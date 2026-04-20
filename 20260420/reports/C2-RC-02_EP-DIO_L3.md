# 高并发报表查询引发内存耗尽与磁盘I/O风暴

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `C2-RC-02_EP-DIO_L3` |
| 生成模式 | direct |
| 根因 | C2-RC-02 — work_mem过大致并发内存消耗 |
| 表象入口 | OB-028 — 磁盘I/O等待率高（await持续高） |
| 入口组 | EP-DIO |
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
  - `work_mem` = `256MB`
  - `shared_buffers` = `16GB`
  - `max_connections` = `500`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| C2-RC-02 | RC | work_mem过大致并发内存消耗 | root_cause |
| OB-019 | OB | OOM Killer触发 | intermediate |
| OB-020 | OB | OS swap使用率持续上升 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | intermediate |
| OB-005 | OB | 语句长时间running无进展 | intermediate |
| OB-028 | OB | 磁盘I/O等待率高（await持续高） | surface |

### 因果边

- **C2-RC-02** → **OB-019**: work_mem配置过大（如256MB），当大量并发查询（如报表生成）同时执行排序或Hash操作时，每个会话都会申请其独立的work_mem内存。并发数乘以work_mem远超出系统可用物理内存，导致系统内存耗尽，触发OOM Killer强制终止进程以回收内存。
- **OB-019** → **OB-020**: OOM Killer频繁触发，系统内存压力巨大，内核开始将不活跃的内存页交换（swap）到磁盘，以腾出物理内存空间。这导致OS swap使用率持续快速上升。
- **OB-020** → **OB-004**: 由于大量内存页被交换到磁盘，当数据库进程需要访问这些数据时，会发生大量的缺页中断（page fault），需要从慢速的磁盘swap分区读取数据，导致查询处理速度急剧下降，响应时间异常升高。
- **OB-004** → **OB-005**: 响应时间升高导致大量查询积压，这些查询在等待I/O（从swap或数据文件读取）时，在pg_stat_activity中长时间处于‘active’状态，表现为语句长时间running且无进展。
- **OB-005** → **OB-028**: 大量积压的查询持续进行磁盘I/O操作（包括从swap分区读取和因内存不足导致的额外数据文件读取），磁盘队列深度激增，I/O等待时间（await）持续处于高位，磁盘I/O等待率告警被触发。

## 误导假设

### 假设 1: C2-RC-01 — shared_buffers配置过高挤占OS cache

- 支持该假设的 OB: OB-020, OB-004
- 排除证据: 通过gsql连接数据库，查询关键内存配置：`SHOW shared_buffers;` 结果显示 shared_buffers 为 16GB，而服务器总内存为 64GB，占比25%，处于合理范围（通常建议20%-25%）。同时，检查操作系统缓存使用 `free -h`，发现 `buff/cache` 列仍有约20GB可用，表明OS cache并未被严重挤占。因此排除此假设。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发告警，显示数据库主节点磁盘 `/dev/sdb` 的 I/O 等待时间（await）持续超过 200ms，使用率接近100%。同时，业务侧反馈多个报表查询超时。

**观察到的现象**: OB-028

### 排查过程 [T+5m]

DBA登录主节点，首先检查系统资源。使用 `iostat -x 1` 确认磁盘 await 持续高位。使用 `top` 和 `free -h` 发现系统内存几乎耗尽，swap使用率在快速上升。检查数据库活动会话。

**观察到的现象**: OB-020, OB-004, OB-005, OB-019

**执行的命令**:

```sql
iostat -x 1
```

```sql
free -h
```

```sql
top
```

```sql
gsql -d postgres -c "SELECT pid, query, state, wait_event_type, wait_event FROM dbe_perf.session_stat_activity WHERE state='active' ORDER BY query_start LIMIT 20;"
```

**关键发现**: 1. 磁盘 await 持续 >200ms。2. 可用内存不足100MB，swap使用率从10%升至40%且仍在增长。3. pg_stat_activity 显示大量活跃的报表查询（包含 ORDER BY 和 GROUP BY 子句），状态为 'active'，等待事件多为 'DataFileRead' 和 'BufFileRead'。4. 系统日志 `/var/log/messages` 中发现近半小时内有多次 `gaussdb` 进程被 OOM Killer 杀死的记录。

**考虑的假设**: C2-RC-01, C2-RC-02
**排除的假设**: C2-RC-01 — 通过 `SHOW shared_buffers;` 和 `free -h` 确认 shared_buffers 配置合理且 OS cache 仍有空间，排除此假设。

### 根因确认 [T+25m]

聚焦于内存消耗的具体来源。检查数据库内存配置和当前会话的内存使用情况。

**确认根因**: C2-RC-02
**证据**: 1. 执行 `SHOW work_mem;` 显示配置为 256MB。2. 估算影响：当前活跃的复杂报表查询约50个，每个查询可能因多阶段排序/哈希使用数倍 work_mem。粗略估算并发内存需求可能超过 50 * 256MB = 12.8GB，叠加 shared_buffers 等，极易触发系统OOM。3. 查询 `SELECT pid, query_start, state FROM dbe_perf.session_stat_activity WHERE query LIKE '%ORDER BY%' OR query LIKE '%GROUP BY%';` 确认这些高内存消耗查询的并发启动时间与内存耗尽、swap激增、I/O飙升的时间点完全吻合。

### 修复措施

临时降低 work_mem 并优化查询，长期调整并发控制策略。

**修复操作**:

- 1. 紧急通过 gsql 执行 `ALTER SYSTEM SET work_mem TO '32MB';` 并 `SELECT pg_reload_conf();` 以快速降低单查询内存上限。
- 2. 联系业务方，将报表查询任务错峰执行，降低并发度。
- 3. 在应用层引入查询队列或使用数据库资源管理（Resource Manager）功能，限制同时执行的大内存查询数量。
- 4. 对相关报表SQL进行复审，考虑增加索引以避免不必要的排序，或优化SQL写法。
