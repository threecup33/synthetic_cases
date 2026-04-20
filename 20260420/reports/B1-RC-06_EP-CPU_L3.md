# 高并发业务表死元组堆积引发连锁性能劣化

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `B1-RC-06_EP-CPU_L3` |
| 生成模式 | direct |
| 根因 | B1-RC-06 — autovacuum清理速率追不上写入产生死元组速率 |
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
  - `autovacuum` = `on`
  - `autovacuum_vacuum_cost_limit` = `200`
  - `autovacuum_vacuum_cost_delay` = `20ms`
  - `shared_buffers` = `32GB`
  - `work_mem` = `64MB`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| B1-RC-06 | RC | autovacuum清理速率追不上写入产生死元组速率 | root_cause |
| OB-007 | OB | 死元组比例超过阈值 | intermediate |
| OB-001 | OB | 全表扫描（Seq Scan） | intermediate |
| OB-028 | OB | 磁盘I/O等待率高（await持续高） | intermediate |
| OB-017 | OB | load average超过CPU核数 | intermediate |
| OB-016 | OB | CPU使用率持续超过90% | surface |

### 因果边

- **B1-RC-06** → **OB-007**: 由于业务存在持续高并发的UPDATE/DELETE操作，产生了大量死元组。而autovacuum进程的清理速度（受autovacuum_vacuum_cost_limit和autovacuum_vacuum_cost_delay限制）无法跟上死元组的生成速度，导致死元组在表中持续累积，比例超过阈值。
- **OB-007** → **OB-001**: 表中死元组比例过高，导致表的物理大小远大于有效数据量。当执行需要扫描全表的查询时，优化器基于统计信息估算的代价可能失真，但仍可能选择全表扫描。更重要的是，即使使用索引，由于需要访问大量无效的死元组页面，I/O效率极低，在某些情况下，优化器可能退而选择全表扫描，或者查询执行过程中大量时间浪费在读取无效数据页上，表现为大量的顺序读操作。
- **OB-001** → **OB-028**: 大量的全表扫描操作需要从磁盘读取海量数据页（包含大量死元组），给存储子系统带来了巨大的、持续的随机I/O负载（尽管是顺序扫描，但数据页在磁盘上物理分布是随机的）。这导致磁盘I/O队列深度增加，平均服务时间（await）持续处于高位。
- **OB-028** → **OB-017**: 高磁盘I/O等待导致大量进程（包括后端会话和autovacuum worker）阻塞在I/O系统调用上，处于不可中断睡眠（D状态）。这些进程计入系统的load average，使得平均负载持续超过CPU物理核心数，反映出系统资源（主要是I/O）的严重争用。
- **OB-017** → **OB-016**: 虽然load高主要由I/O等待导致，但系统中仍有大量活跃的进程（如正在执行全表扫描的会话、并发的autovacuum worker）在争夺CPU时间片以处理数据（如解压、计算WHERE条件、聚合等）。高I/O等待导致CPU调度效率下降，上下文切换频繁，且当I/O就绪的数据返回时，CPU需要集中处理，导致CPU使用率也持续处于高位，形成CPU和I/O互相拖累的恶性循环。

## 误导假设

### 假设 1: B1-RC-01 — 缺少必要索引

- 支持该假设的 OB: OB-001, OB-004
- 排除证据: DBA首先怀疑缺少索引导致全表扫描。通过gsql连接数据库，查询`dbe_perf.statement`视图发现慢SQL，并使用`EXPLAIN (ANALYZE, BUFFERS)`分析其执行计划。分析结果显示，关键查询语句确实使用了全表扫描（Seq Scan），但进一步检查`pg_catalog.pg_index`确认相关查询字段上已存在索引。深入分析执行计划发现，优化器估算的返回行数（rows）与实际行数（actual rows）偏差不大，但计划中显示`Filter:`条件过滤掉了大量行。结合`pg_catalog.pg_stat_user_tables`查询该表的`n_dead_tup`和`n_live_tup`，发现死元组比例(n_dead_tup/(n_live_tup+n_dead_tup))高达45%，远超10%的常见阈值。这表明全表扫描的低效主要源于需要遍历大量无效的死元组，而非缺少访问路径（索引）。

## 诊断过程

### 告警触发 [T+0m]

监控平台触发主机CPU使用率持续超过90%的告警，同时伴随数据库平均事务响应时间（TP99）显著上升。登录服务器，使用top命令确认gaussdb进程CPU使用率合计达95%，系统load average为48（机器为32核）。

**观察到的现象**: OB-016, OB-017, OB-004

### 排查过程 [T+10m]

使用gsql连接数据库，首先排查是否有慢查询或锁等待。查询`dbe_perf.session_wait`视图发现大量等待事件为`DataFileRead`。查询`pg_catalog.pg_stat_activity`发现大量活跃会话状态为`active`，其`wait_event_type`为`IO`。执行`iostat -x 1`观察磁盘，发现`%util`接近100%，`await`高达150ms以上。初步判断I/O是瓶颈。

**观察到的现象**: OB-028, OB-018

**执行的命令**:

```sql
top -c -p `pidof gaussdb`
```

```sql
gsql -d postgres -c "SELECT pid, query, state, wait_event_type, wait_event FROM pg_catalog.pg_stat_activity WHERE state='active' AND pid <> pg_backend_pid();"
```

```sql
iostat -x 1
```

**关键发现**: 大量后端会话在等待`DataFileRead`，磁盘I/O等待极高，await持续超过150ms。

**考虑的假设**: B1-RC-01, C4-RC-01
**排除的假设**: C4-RC-01 (随机读负载突增)：检查近期业务变更，无新增大量随机读查询的特性上线。`dbe_perf.statement`历史视图也未发现新的高频点查询模式。

### 根因确认 [T+25m]

聚焦于识别导致高I/O读的SQL。从`dbe_perf.statement`中选取几个累计执行时间最长的查询，使用EXPLAIN分析。发现多个查询涉及同一张核心业务表`t_order`，且执行计划为Seq Scan。检查该表索引情况，确认存在索引。但执行计划显示`Rows Removed by Filter`数值巨大。进而检查该表的统计信息：

**执行的命令**:

```sql
gsql -d postgres -c "SELECT schemaname, relname, n_live_tup, n_dead_tup, round(n_dead_tup::numeric/(n_live_tup+n_dead_tup),3) as dead_ratio, last_autovacuum, last_autoanalyze FROM pg_catalog.pg_stat_user_tables WHERE relname = 't_order';"
```

```sql
gsql -d postgres -c "SELECT query, calls, total_exec_time, rows FROM dbe_perf.statement ORDER BY total_exec_time DESC LIMIT 5;"
```

**确认根因**: B1-RC-06
**证据**: 表`t_order`的`n_dead_tup`为4.5亿，`n_live_tup`为5.5亿，死元组比例高达45%。`last_autovacuum`显示最近一次自动清理发生在2小时前，但死元组数在清理后很快又回升。查询`pg_catalog.pg_stat_progress_vacuum`发现当前有autovacuum worker正在清理该表，但进度缓慢。结合业务侧确认，该时段正进行高并发促销活动，对`t_order`表的更新（状态变更）极其频繁。计算死元组产生速率（根据业务峰值QPS估算）远高于当前autovacuum配置（cost_limit=200, delay=20ms）所能提供的清理速率。

### 修复措施

临时措施与长期优化结合。临时增加该表的autovacuum清理速度，并考虑业务低峰期手动清理。长期需要优化autovacuum配置并审视业务数据生命周期。

**修复操作**:

- 1. 临时调整：`ALTER TABLE t_order SET (autovacuum_vacuum_cost_limit = 1000, autovacuum_vacuum_scale_factor=0.01);` 以提高该表的清理优先级和触发阈值。
- 2. 在业务低峰期（次日凌晨），使用`VACUUM (VERBOSE, ANALYZE) t_order;`进行一次性彻底清理。
- 3. 长期优化：根据业务负载模式，在`postgresql.conf`中全局调高`autovacuum_vacuum_cost_limit`（例如从200调整至800），并评估降低`autovacuum_vacuum_cost_delay`。
- 4. 建议业务方：对历史订单进行归档，减少核心业务表的数据量和更新频率。
