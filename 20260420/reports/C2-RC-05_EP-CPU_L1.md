# 并发报表查询触发内存交换，导致数据库节点CPU持续高负载

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `C2-RC-05_EP-CPU_L1` |
| 生成模式 | direct |
| 根因 | C2-RC-05 — 大量并发hash join同时持有内存 |
| 表象入口 | OB-016 — CPU使用率持续超过90% |
| 入口组 | EP-CPU |
| 复杂度等级 | L2 (score=3) |
| 链路深度 | 2 |
| 涉及 OB 数 | 2 |
| 误导假设数 | 0 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 分布式
- 节点数: 3
- 数据库版本: GaussDB 6.0
- 关键配置:
  - `work_mem` = `64MB`
  - `max_active_statements` = `200`
  - `shared_buffers` = `16GB`
  - `maintenance_work_mem` = `1GB`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| C2-RC-05 | RC | 大量并发hash join同时持有内存 | root_cause |
| OB-020 | OB | OS swap使用率持续上升 | intermediate |
| OB-016 | OB | CPU使用率持续超过90% | surface |

### 因果边

- **C2-RC-05** → **OB-020**: 多个并发查询同时执行Hash Join操作，每个Hash Join根据work_mem配置在内存中构建哈希表。并发量超过work_mem*并发数的物理内存容量，导致操作系统内存耗尽，触发大量页面交换（swap out/in），swap使用率持续上升。
- **OB-020** → **OB-016**: 操作系统swap活动激增，导致大量CPU时间片被用于处理内存页面换入换出（page fault handling）和I/O等待调度，系统CPU使用率（sys%）飙升。同时，数据库进程因内存页被换出，访问内存时频繁触发缺页中断，需要等待磁盘I/O，进一步加剧CPU在等待状态和内核态处理的开销，整体CPU使用率持续超过90%。

## 诊断过程

### 告警触发 [T+0m]

监控平台触发CPU使用率告警，显示某数据节点（DN1）CPU使用率持续超过95%，持续时间超过10分钟。通过gsql连接该节点，执行简单查询也感觉响应迟缓。

**观察到的现象**: OB-016

### 排查过程 [T+5m]

初步排查，排除系统级病毒或异常进程。登录DN1节点，检查操作系统和数据库状态。

**观察到的现象**: OB-018, OB-020

**执行的命令**:

```sql
top -c -u omm
```

```sql
free -h
```

```sql
vmstat 2 5
```

```sql
gsql -p 25308 -d postgres -c "SELECT count(*) FROM pg_stat_activity WHERE state='active';"
```

```sql
gsql -p 25308 -d postgres -c "SELECT datname, usename, application_name, state, query FROM pg_stat_activity WHERE state='active' ORDER BY query_start LIMIT 10;"
```

**关键发现**: 1. top显示GaussDB进程CPU占用高，但wa（I/O等待）指标也较高。2. free显示可用内存极少，swap used持续增长。3. vmstat显示si（swap in）和so（swap out）数值很高。4. 数据库有约150个活跃会话，多数在执行包含多表JOIN的复杂报表查询。

**考虑的假设**: C1-RC-01, C1-RC-02, C2-RC-05
**排除的假设**: C1-RC-01 (大量并发全表扫描)：检查pg_stat_statements未发现大量seq scan激增。C1-RC-02 (高并发短查询)：活跃查询多为运行时间较长的报表SQL，非短查询模式。

### 根因确认 [T+20m]

深入分析活跃查询的内存使用模式。通过数据库内存视图和查询计划，确认内存压力的直接来源。

**确认根因**: C2-RC-05
**证据**: 1. 执行 `gsql -p 25308 -d postgres -c "SELECT pid, query, plan FROM dbe_perf.statement WHERE pid IN (SELECT pid FROM pg_stat_activity WHERE state='active');"` 采样多个活跃查询，发现其执行计划均包含 `Hash Join`，且估算的行数较大。
2. 查询 `SELECT pid, query, pg_stat_get_backend_memory_contexts(pid) as memctx FROM pg_stat_activity WHERE state='active' AND query LIKE '%JOIN%';` 并结合 `dbe_perf.local_memory_detail` 视图分析，确认大量会话在 `hash join` 上下文中申请了接近 `work_mem`（64MB）的内存。
3. 估算：150个活跃会话，假设其中80个正在做Hash Join，每个占用~60MB，总内存需求约4.8GB。该节点物理内存32GB，shared_buffers占16GB，剩余OS内存不足以支撑，触发swap。
4. 业务确认此时正是多个部门同时生成月度报表的时间点，查询模式吻合。

### 修复措施

临时限制并发，优化查询，并长期调整内存参数与查询模式。

**修复操作**:

- 1. 紧急通过应用侧或连接池限制同时连接到该DN的报表查询并发数。
- 2. 对几个最消耗资源的报表SQL进行优化，检查是否缺少关联条件索引导致Hash表过大。
- 3. 评估并适当调低 `work_mem` 参数（例如从64MB降至32MB），并考虑设置 `statement_mem` 对复杂查询进行单独限制。
- 4. 建议业务将报表查询错峰执行，或考虑使用物化视图提前计算。
