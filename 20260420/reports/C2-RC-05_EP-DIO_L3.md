# GaussDB主节点因并发Hash Join导致内存耗尽触发OOM，进而引发磁盘I/O饱和

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `C2-RC-05_EP-DIO_L3` |
| 生成模式 | direct |
| 根因 | C2-RC-05 — 大量并发hash join同时持有内存 |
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
- 数据库版本: GaussDB 6.0
- 关键配置:
  - `shared_buffers` = `16GB`
  - `work_mem` = `64MB`
  - `max_connections` = `1000`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| C2-RC-05 | RC | 大量并发hash join同时持有内存 | root_cause |
| OB-019 | OB | OOM Killer触发 | intermediate |
| OB-020 | OB | OS swap使用率持续上升 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | intermediate |
| OB-005 | OB | 语句长时间running无进展 | intermediate |
| OB-028 | OB | 磁盘I/O等待率高（await持续高） | surface |

### 因果边

- **C2-RC-05** → **OB-019**: 多个并发查询同时执行hash join操作，每个hash join都需要在work_mem中构建哈希表，导致进程总内存需求瞬间超过节点物理内存上限，触发Linux OOM Killer强制终止进程以回收内存。
- **OB-019** → **OB-020**: OOM Killer虽然终止了部分进程，但内存压力并未完全解除。系统开始将不活跃的内存页交换（swap）到磁盘，以腾出物理内存给活跃进程，导致swap使用率持续上升。
- **OB-020** → **OB-004**: 由于大量内存页被交换到磁盘，当进程需要访问这些数据时，会产生大量的缺页中断（page fault），需要从swap分区读回数据，导致内存访问延迟急剧增加，表现为查询响应时间异常升高。
- **OB-004** → **OB-005**: 查询响应时间升高导致大量查询长时间处于执行状态，无法完成。这些查询在等待I/O（从swap读数据）或CPU调度，在pg_stat_activity中显示为长时间running且无进展。
- **OB-005** → **OB-028**: 大量长时间运行的查询持续产生I/O请求（从swap读数据、写WAL、写临时文件等），导致磁盘队列深度增加，I/O等待时间（await）持续处于高位，表现为磁盘I/O饱和。

## 误导假设

### 假设 1: C2-RC-01 — shared_buffers配置过高挤占OS cache

- 支持该假设的 OB: OB-020, OB-004
- 排除证据: 通过gsql连接数据库，查询当前shared_buffers配置：`SHOW shared_buffers;`，结果为`16GB`。服务器总内存为`128GB`，shared_buffers占比约12.5%，符合GaussDB最佳实践（通常建议为总内存的25%-40%）。同时，检查`/proc/meminfo`发现`Cached`字段仍有大量可用，表明OS cache并未被严重挤占。因此排除此假设。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发告警，显示数据库主节点磁盘I/O等待时间（await）持续超过200ms（阈值50ms），且持续了10分钟。同时，业务侧反馈多个应用接口响应超时。

**观察到的现象**: OB-028

### 排查过程 [T+5m]

DBA登录故障节点，首先检查系统资源状态和数据库活动会话。

**观察到的现象**: OB-028, OB-020, OB-004, OB-005

**执行的命令**:

```sql
iostat -x 1 5
```

```sql
free -h
```

```sql
vmstat 1 5
```

```sql
gsql -p 5432 -d postgres -c "SELECT pid, query_start, state, query FROM dbe_perf.session_statistics WHERE state='active' ORDER BY query_start;"
```

```sql
gsql -p 5432 -d postgres -c "SELECT datname, count(*) FROM pg_stat_activity WHERE state='active' GROUP BY 1;"
```

**关键发现**: 1. iostat显示sdb磁盘await高达250ms，util接近100%。2. free命令显示swap使用量从几乎为0增长到20GB且仍在上升。3. vmstat显示si（swap in）和so（swap out）持续非零。4. 数据库中有超过80个活跃会话，执行状态多为‘active’，且查询语句多为涉及多表关联的报表类SQL。

**考虑的假设**: C2-RC-01, C2-RC-05
**排除的假设**: C2-RC-01 — 通过检查shared_buffers配置（16GB）和系统缓存状态（Cached仍有大量），排除了shared_buffers配置过高挤占OS cache导致swap的假设。

### 根因确认 [T+20m]

进一步分析具体SQL的执行计划和系统日志，定位内存消耗源头。

**确认根因**: C2-RC-05
**证据**: 1. 查询系统日志`/var/log/messages`，发现约在告警开始前有多个`gaussdb`进程被OOM Killer终止的记录（OB-019）。2. 对几个长时间运行的活跃会话查询其执行计划：`gsql -c 'EXPLAIN (analyze, buffers) <具体查询文本>'`。发现多个查询的执行计划都包含`Hash Join`，且`Planning Time`中显示的`Planning Memory`预估均接近`work_mem`（64MB）。3. 估算并发量：80个活跃会话中，约30个正在执行包含Hash Join的查询。每个Hash Join预估消耗~64MB，30个并发则潜在峰值内存需求约1.92GB，这还不包括其他内存上下文。结合`dbe_perf.session_memory`视图查询，确认这些会话的`used_memory`和`peak_memory`都很高。结论：大量并发查询同时使用Hash Join，导致工作内存（work_mem）需求总和超过物理内存，触发OOM和swap，最终拖垮磁盘I/O。

### 修复措施

临时缓解与长期优化。

**修复操作**:

- 【临时】通过`pg_terminate_backend()`终止部分非关键且长时间运行的报表查询，快速降低内存压力和并发度。
- 【临时】在业务低峰期，动态调整`work_mem`为`32MB`：`gsql -c 'ALTER SYSTEM SET work_mem TO \"32MB\"; SELECT pg_reload_conf();'`，以降低单个Hash Join的内存开销。
- 【长期】与开发团队 review 报表SQL，对关联字段增加索引，将部分Hash Join转化为更高效的Nested Loop或Merge Join。
- 【长期】考虑引入查询队列或调整业务调度，避免大量内存密集型查询同时并发执行。
- 【长期】监控`dbe_perf.session_memory`和Hash Join使用情况，设置预警。
