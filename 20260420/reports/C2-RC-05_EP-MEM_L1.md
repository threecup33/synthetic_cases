# 业务高峰并发分析查询触发OOM，根因为大量Hash Join耗尽内存

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `C2-RC-05_EP-MEM_L1` |
| 生成模式 | direct |
| 根因 | C2-RC-05 — 大量并发hash join同时持有内存 |
| 表象入口 | OB-019 — OOM Killer触发 |
| 入口组 | EP-MEM |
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
| OB-019 | OB | OOM Killer触发 | surface |

### 因果边

- **C2-RC-05** → **OB-020**: 多个并发查询同时执行Hash Join操作，每个Hash Join根据其work_mem配置在内存中构建哈希表，导致进程总内存需求急剧增加，物理内存耗尽，操作系统开始将内存页交换（swap）到磁盘以腾出空间，引发swap使用率持续上升。
- **OB-020** → **OB-019**: 持续的高swap使用率导致系统I/O负载剧增，内存访问性能急剧下降。当系统内存压力达到内核设定的阈值时，OOM Killer被触发，选择并终止占用内存最多的进程（通常是某个或多个GaussDB DN进程），以回收内存，防止系统完全僵死。

## 诊断过程

### 告警触发 [T+0m]

监控系统告警显示，集群中一个DN节点（dn_6001）的进程被OOM Killer终止，导致该DN实例重启。客户端报告连接到该DN的查询出现大量连接中断错误。节点操作系统日志（/var/log/messages）确认存在‘Out of memory: Killed process’记录，受害者进程为GaussDB的DN主进程。

**观察到的现象**: OB-019

### 排查过程 [T+5m]

登录故障节点，首先检查系统资源历史。使用 `free -h` 和 `sar -r` 查看内存使用情况，发现故障前物理内存使用率接近100%，且swap使用率从10%在几分钟内飙升到80%。使用 `dmesg | grep -i oom` 确认OOM事件详情。

**观察到的现象**: OB-020

**执行的命令**:

```sql
free -h
```

```sql
sar -r -f /var/log/sa/saXX
```

```sql
dmesg | tail -50 | grep -i oom
```

```sql
gs_ctl query -D /gaussdb/data/dn1
```

**关键发现**: 内存使用率在故障前急剧上升，swap使用率同步飙升。DN进程已重启，当前状态正常。

**考虑的假设**: C2-RC-02, C2-RC-03, C2-RC-05
**排除的假设**: C2-RC-02 (work_mem过大致并发内存消耗): 检查postgresql.conf，work_mem=64MB，属于常规配置，并非异常巨大。, C2-RC-03 (长连接内存泄漏未释放): 查询dbe_perf.session_memory和dbe_perf.session_memory_detail视图，在故障时间点附近，未发现单个会话内存异常累积数GB的情况。内存增长是多个会话同时发生的。

### 根因确认 [T+25m]

深入分析故障时间点的数据库活动。从集群管理节点拉取故障时间段的活跃会话历史快照和SQL执行信息。

**确认根因**: C2-RC-05
**证据**: 1. 查询 `dbe_perf.session_history` 和 `dbe_perf.statement_history`，过滤故障时间窗口和故障DN。发现当时有超过20个并发会话正在执行复杂的多表关联分析查询。
2. 分析这些查询的执行计划（通过 `EXPLAIN (ANALYZE, BUFFERS) ` 重放典型SQL）。确认其关联操作大量使用了 `Hash Join`，且关联的表数据量较大（每个Hash表估计大小在50MB-200MB之间）。
3. 计算理论内存消耗：20个并发查询 * 每个查询可能使用多个Hash Join（平均2个）* 每个Hash表约100MB ≈ 4GB。这远超了为操作系统和其他进程预留的内存，且work_mem是每个排序或哈希操作可使用的内存，并发操作会叠加。
4. 检查 `pg_stat_statements`（如果启用）或历史视图，确认这些高内存消耗的查询在故障时间点集中出现，与内存和swap使用率曲线完全吻合。

### 修复措施

采取短期规避和长期优化结合的策略。

**修复操作**:

- 短期：通过连接池或应用层限制针对大表的复杂分析查询的并发度。在业务低峰期，调整 `work_mem` 参数至一个更保守的值（如16MB），并重启DN使配置生效，以降低单个Hash操作的内存上限。
- 长期：1. 优化SQL语句和索引，引导优化器对部分大表关联使用 `NestLoop` 或 `Merge Join`，减少大哈希表的使用。2. 考虑升级节点物理内存。3. 对ETL或报表类查询实施资源队列管理，限制其总内存使用。
