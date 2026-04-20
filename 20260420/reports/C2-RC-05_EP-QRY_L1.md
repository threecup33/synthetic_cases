# 并发报表查询触发内存交换导致响应时间飙升

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `C2-RC-05_EP-QRY_L1` |
| 生成模式 | direct |
| 根因 | C2-RC-05 — 大量并发hash join同时持有内存 |
| 表象入口 | OB-004 — 查询响应时间异常升高 |
| 入口组 | EP-QRY |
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
  - `max_process_memory` = `32GB`
  - `shared_buffers` = `8GB`
  - `max_connections` = `1000`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| C2-RC-05 | RC | 大量并发hash join同时持有内存 | root_cause |
| OB-020 | OB | OS swap使用率持续上升 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | surface |

### 因果边

- **C2-RC-05** → **OB-020**: 多个并发查询同时执行Hash Join操作，每个Hash Join根据其work_mem配置在内存中构建哈希表，导致总内存需求远超物理内存容量，触发操作系统大量使用swap交换空间。
- **OB-020** → **OB-004**: 由于大量内存页被交换到磁盘，当查询需要访问这些数据时，会产生严重的磁盘I/O等待，导致查询执行时间从毫秒级骤增至秒级甚至分钟级，响应时间异常升高。

## 诊断过程

### 告警触发 [T+0m]

上午10点业务高峰时段，DBA收到应用监控告警，显示多个核心报表查询响应时间从平时的1-2秒飙升至30秒以上，大量用户操作超时。通过gsql连接到CN节点，查询dbe_perf.session_history发现大量活跃查询状态为‘active’，但执行时间远超历史基线。

**观察到的现象**: OB-004

### 排查过程 [T+5m]

首先怀疑是锁等待或I/O瓶颈。检查锁信息，未发现大量阻塞。检查磁盘I/O，发现await指标在部分时段偏高，但并非持续。随后检查操作系统资源，发现一个关键现象。

**观察到的现象**: OB-020

**执行的命令**:

```sql
gsql -d postgres -c "SELECT query, state, duration FROM dbe_perf.session_history WHERE state='active' ORDER BY duration DESC LIMIT 10;"
```

```sql
gsql -d postgres -c "SELECT locktype, relation::regclass, mode, granted FROM pg_locks WHERE NOT granted;"
```

```sql
iostat -x 1 5
```

```sql
free -h
```

```sql
vmstat 1 5
```

**关键发现**: 1. 大量活跃查询的执行计划都包含Hash Join。2. 操作系统free命令显示可用内存极低，swap使用率从平时的1%快速上升到60%并持续增长。3. vmstat显示si（swap in）和so（swap out）活动频繁。

**考虑的假设**: B2-RC-02, C4-RC-01
**排除的假设**: B2-RC-02：锁等待不是主要原因，pg_locks视图显示无大量未授予的锁。, C4-RC-01：磁盘I/O等待是结果而非原因，iostat显示await高发生在swap活动之后。

### 根因确认 [T+15m]

深入分析具体查询的内存使用。通过系统视图检查当前会话的内存使用情况，并结合查询执行计划确认。

**确认根因**: C2-RC-05
**证据**: 1. 执行 `gsql -d postgres -c "SELECT pid, query_start, query, (pg_stat_get_backend_memory_contexts(pid)).* FROM pg_stat_activity WHERE state='active' AND query LIKE '%JOIN%';"` 发现超过20个会话正在执行包含大表Hash Join的复杂报表查询。
2. 通过 `EXPLAIN (ANALYZE, BUFFERS) ` 分析其中一个慢查询，显示其Hash Join节点预估需要构建超过50MB的哈希表。
3. 计算并发内存消耗：20个查询 * 64MB (work_mem) = 1.28GB，这仅是work_mem部分，实际Hash表可能更大，加上shared_buffers和其他内存，总需求远超物理内存，直接导致操作系统启用swap。

### 修复措施

临时措施是终止部分消耗内存大的查询以快速恢复业务。长期方案是调整work_mem配置、优化查询、增加物理内存。

**修复操作**:

- 使用 `SELECT pg_terminate_backend(pid) FROM pg_stat_activity WHERE state='active' AND query LIKE '%特定报表%' AND pid <> pg_backend_pid();` 终止部分并发报表查询，立即降低内存压力。
- 监控显示swap使用率下降，查询响应时间逐渐恢复正常。
- 后续优化：1. 将报表系统的work_mem从64MB调整为16MB，并设置语句级内存限制。2. 对频繁使用的报表查询，优化SQL或增加索引，引导优化器使用Merge Join或Nested Loop替代Hash Join。3. 规划业务错峰执行报表任务。
