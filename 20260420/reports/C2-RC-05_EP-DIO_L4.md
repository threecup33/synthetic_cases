# 促销活动期间并发Hash Join导致内存耗尽与I/O延迟飙升

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `C2-RC-05_EP-DIO_L4` |
| 生成模式 | direct |
| 根因 | C2-RC-05 — 大量并发hash join同时持有内存 |
| 表象入口 | OB-028 — 磁盘I/O等待率高（await持续高） |
| 入口组 | EP-DIO |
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
  - `max_connections` = `1000`
  - `shared_buffers` = `8GB`
  - `work_mem` = `64MB`
  - `maintenance_work_mem` = `1GB`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| C2-RC-05 | RC | 大量并发hash join同时持有内存 | root_cause |
| B1-RC-10 | RC | 连接数过高致资源争抢 | root_cause |
| OB-019 | OB | OOM Killer触发 | intermediate |
| OB-020 | OB | OS swap使用率持续上升 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | intermediate |
| OB-005 | OB | 语句长时间running无进展 | intermediate |
| OB-016 | OB | CPU使用率持续超过90% | intermediate |
| OB-017 | OB | load average超过CPU核数 | intermediate |
| OB-028 | OB | 磁盘I/O等待率高（await持续高） | surface |

### 因果边

- **C2-RC-05** → **OB-019**: 多个并发查询同时执行Hash Join，每个Hash Join在构建哈希表时申请大量work_mem内存，导致节点总内存需求远超物理内存上限，触发Linux OOM Killer终止进程以释放内存。
- **B1-RC-10** → **OB-016**: 应用连接池配置过大，导致大量并发查询涌入数据库，每个查询都需要CPU资源进行解析、优化和执行，CPU核心被完全占用，使用率持续超过90%。
- **OB-019** → **OB-020**: OOM Killer频繁触发，导致数据库进程（如gsql后端进程）被强制终止，系统为了维持运行，将部分内存页交换（swap）到磁盘，以腾出物理内存，导致swap使用率持续上升。
- **OB-020** → **OB-004**: 高swap使用率意味着大量内存访问需要从慢速的磁盘交换区读取，内存访问延迟急剧增加，导致所有依赖内存的查询操作（如索引扫描、排序）响应时间异常升高。
- **OB-004** → **OB-005**: 查询响应时间普遍升高，导致原本短时间完成的查询长时间处于running状态，在pg_stat_activity中表现为大量active查询无进展。
- **OB-016** → **OB-017**: CPU使用率持续高位，导致系统负载队列中等待CPU调度的进程数激增，load average指标（1分钟/5分钟/15分钟）持续超过CPU物理核心数。
- **OB-017** → **OB-028**: 极高的系统负载（load average）意味着大量进程在等待CPU和I/O资源。当进程因内存不足频繁swap或等待I/O时，I/O队列深度增加，磁盘await时间（I/O请求从发起到完成的平均等待时间）持续处于高位。
- **OB-005** → **OB-028**: 大量长时间运行的查询（包括因内存不足而缓慢的查询）持续产生磁盘I/O（如全表扫描、临时文件读写），挤占了存储子系统的I/O带宽，导致I/O等待队列变长，await时间升高。

## 误导假设

### 假设 1: C2-RC-01 — shared_buffers配置过高挤占OS cache

- 支持该假设的 OB: OB-020, OB-004
- 排除证据: 通过gsql连接数据库，查询`SHOW shared_buffers;`，显示值为8GB。服务器总内存为64GB，shared_buffers占比12.5%，符合GaussDB最佳实践（通常建议25%以下）。同时检查`/proc/meminfo`，发现`Cached`字段值仍然很大（约20GB），表明操作系统文件缓存并未被严重挤占，排除了shared_buffers配置过高导致内存紧张的假设。

### 假设 2: C2-RC-02 — work_mem过大致并发内存消耗

- 支持该假设的 OB: OB-019, OB-004
- 排除证据: 查询`SHOW work_mem;`，显示值为64MB，这是一个相对保守的配置。通过查询`dbe_perf.session_memory`和`dbe_perf.session_memory_detail`视图，发现单个会话的内存峰值并未接近64MB。但观察到有大量会话同时处于活跃状态，且`memory_used`字段总和很高。这表明问题不是单个work_mem设置过大，而是并发会话数过多，每个会话即使使用适中的work_mem，叠加后总量也会超标。

## 诊断过程

### 告警触发 [T+0m]

监控平台触发告警，显示数据库主DN（Data Node）所在服务器的磁盘平均等待时间（await）持续超过200ms（阈值50ms），I/O利用率接近100%。同时，业务侧反馈核心交易查询响应时间从平时的毫秒级增长到数秒甚至数十秒。

**观察到的现象**: OB-028, OB-004

### 排查过程 [T+10m]

DBA首先登录问题服务器，使用`iostat -x 1`命令确认磁盘await指标异常高。随后通过`gsql`连接问题DN，检查当前活动会话和系统状态。

**观察到的现象**: OB-005, OB-017, OB-018

**执行的命令**:

```sql
iostat -x 1
```

```sql
gsql -p 25308 -d postgres -c "SELECT count(*), state FROM pg_stat_activity WHERE pid <> pg_backend_pid() GROUP BY state;"
```

```sql
gsql -p 25308 -d postgres -c "SELECT datname, usename, application_name, state, query FROM pg_stat_activity WHERE state = 'active' ORDER BY xact_start LIMIT 10;"
```

**关键发现**: 发现`pg_stat_activity`中有超过300个活跃（active）查询，且多数查询执行时间已超过30秒。查询内容多为涉及多表关联的报表类SQL。系统负载（`uptime`查看）的load average达到48（服务器为16核）。

**考虑的假设**: C2-RC-01, C2-RC-02, C1-RC-01
**排除的假设**: C2-RC-01: shared_buffers配置检查正常，OS cache充足。, C1-RC-01: 虽然CPU高，但`top`命令显示`%sys`不高，`%usr`高，且I/O等待更突出，判断CPU高是结果而非首要原因。

### 排查过程 [T+25m]

DBA怀疑是内存问题导致swap和I/O恶化。检查操作系统内存和数据库内存使用详情。发现系统日志（`/var/log/messages`）中有多条OOM Killer记录，终止了多个`gaussdb`进程。

**观察到的现象**: OB-019, OB-020, OB-002

**执行的命令**:

```sql
free -h
```

```sql
cat /var/log/messages | grep -i oom
```

```sql
gsql -p 25308 -d postgres -c "SELECT sum(used_memory) FROM dbe_perf.session_memory;"
```

```sql
gsql -p 25308 -d postgres -c "SELECT query, plan FROM dbe_perf.statement_history WHERE finish_time > now() - interval '30 min' AND query LIKE '%JOIN%' ORDER BY start_time DESC LIMIT 5;"
```

**关键发现**: 物理内存几乎耗尽，Swap使用率高达40%。`dbe_perf.session_memory`显示所有会话内存使用总和超过50GB。分析`dbe_perf.statement_history`中近30分钟的慢查询计划，发现多个查询的执行计划显示使用了`Hash Join`，且哈希表侧的数据量估计较大（几十万行）。

**考虑的假设**: C2-RC-05, B1-RC-10

### 根因确认 [T+40m]

综合所有证据，确认根本原因。

**确认根因**: C2-RC-05, B1-RC-10
**证据**: 1. **C2-RC-05**: 分析活跃会话的查询计划（通过`EXPLAIN ANALYZE`抽样）确认，至少20个并发查询正在执行Hash Join操作，每个Hash Join为构建哈希表申请了数十MB到上百MB的工作内存（受`work_mem`限制，但实际使用接近上限）。并发叠加导致瞬时内存需求远超物理内存。2. **B1-RC-10**: 检查`pg_stat_activity`和连接池配置，发现应用端连接池最大连接数设置为800，实际活跃连接数峰值超过300，远高于日常水平（约50）。过高的并发连接数直接导致了大量查询（包括Hash Join）同时执行，争抢CPU和内存资源。两个根因共同作用：高并发（B1-RC-10）使得大量Hash Join（C2-RC-05）同时出现，瞬间耗光内存，触发OOM和Swap，进而引发严重的I/O等待和性能恶化。

### 修复措施

采取紧急限流和优化措施。

**修复操作**:

- 1. 紧急联系业务方，暂时降低应用端连接池最大连接数至200，减少并发压力。
- 2. 对识别出的使用Hash Join的慢查询，在业务低峰期为其创建合适的索引，将Hash Join优化为Nested Loop Join或Merge Join，减少内存消耗。
- 3. 考虑调整`work_mem`为更动态的设置，或对特定会话使用`SET LOCAL work_mem`。
- 4. 建议业务将部分报表查询迁移至只读备库，并错峰执行。
