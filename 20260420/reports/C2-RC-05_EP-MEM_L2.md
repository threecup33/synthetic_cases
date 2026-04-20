# 并发复杂查询耗尽内存触发OOM导致业务中断

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `C2-RC-05_EP-MEM_L2` |
| 生成模式 | direct |
| 根因 | C2-RC-05 — 大量并发hash join同时持有内存 |
| 表象入口 | OB-019 — OOM Killer触发 |
| 入口组 | EP-MEM |
| 复杂度等级 | L2 (score=4) |
| 链路深度 | 3 |
| 涉及 OB 数 | 3 |
| 误导假设数 | 0 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 主备
- 节点数: 2
- 数据库版本: openGauss 5.0.0
- 关键配置:
  - `work_mem` = `64MB`
  - `shared_buffers` = `16GB`
  - `max_connections` = `1000`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| C2-RC-05 | RC | 大量并发hash join同时持有内存 | root_cause |
| OB-023 | OB | 共享内存使用率接近上限 | intermediate |
| OB-020 | OB | OS swap使用率持续上升 | intermediate |
| OB-019 | OB | OOM Killer触发 | surface |

### 因果边

- **C2-RC-05** → **OB-023**: 多个并发会话同时执行包含大表Hash Join的复杂查询，每个会话的Hash表都需要在共享内存中分配work_mem大小的内存块，导致共享内存区域（特别是动态共享内存）被迅速耗尽，使用率飙升。
- **OB-023** → **OB-020**: 当共享内存使用率接近上限时，GaussDB进程无法再分配新的内存。操作系统为了满足进程的内存分配请求，开始将部分不活跃的内存页交换（swap）到磁盘上，以腾出物理内存，导致swap使用率持续上升。
- **OB-020** → **OB-019**: 持续的内存压力和高swap使用率导致系统物理内存严重不足。当系统内存耗尽且swap空间也趋于饱和时，Linux内核的OOM Killer被触发，选择并终止占用内存最多的进程（通常是某个GaussDB的backend进程）以回收内存，防止系统完全僵死。

## 诊断过程

### 告警触发 [T+0m]

监控系统发出告警，显示数据库主节点服务器触发OOM Killer，导致部分数据库连接中断，应用报错。登录服务器查看/var/log/messages，发现内核日志记录“Out of memory: Killed process XXXX (gaussdb)”。

**观察到的现象**: OB-019

### 排查过程 [T+5m]

首先检查系统资源状态，然后排查数据库内部的内存使用情况。

**观察到的现象**: OB-020, OB-023

**执行的命令**:

```sql
free -h
```

```sql
vmstat 2 5
```

```sql
gsql -d postgres -c "SELECT pid, query_start, state, query FROM dbe_perf.session_statistics WHERE state='active' ORDER BY query_start LIMIT 20;"
```

```sql
gsql -d postgres -c "SELECT nodename, memorytype, memorymbytes FROM dbe_perf.memory_node_detail ORDER BY memorymbytes DESC LIMIT 10;"
```

```sql
gsql -d postgres -c "SELECT datname, usename, pid, query_start, query FROM pg_stat_activity WHERE state='active' AND query LIKE '%HASH JOIN%' ORDER BY query_start;"
```

**关键发现**: 1. 系统swap使用率在告警前已从0%持续上升到80%（OB-020）。2. 数据库动态共享内存（Dynamic Shared Memory）使用率在告警时刻显示为98%（OB-023）。3. 活动会话中有超过30个会话正在执行类似的报表查询，SQL中包含多张大表的HASH JOIN操作。4. 这些查询的执行时间都集中在告警前几分钟开始。

**考虑的假设**: C2-RC-02, C2-RC-03, C2-RC-05
**排除的假设**: C2-RC-02：检查work_mem配置为64MB，对于单会话不算过高，但需要结合并发数评估。C2-RC-03：检查长连接会话，未发现异常的内存持续增长模式，且OOM发生在特定时间点，与报表任务启动时间吻合。

### 根因确认 [T+15m]

深入分析问题时间点的具体SQL和内存分配模式，确认根因。

**确认根因**: C2-RC-05
**证据**: 1. 通过历史监控回溯，发现OOM触发前，系统并发活跃会话数从平时50个左右激增至80个。2. 分析这些新增会话的SQL，均为来自同一报表系统的复杂查询，涉及3张超过千万行的大表进行HASH JOIN。3. 估算内存消耗：每个查询的Hash表预计需要约50MB（work_mem=64MB），30个并发查询理论上需要约1.5GB的动态共享内存。而当时系统可用内存（扣除shared_buffers等）已不足2GB。4. 查询`dbe_perf.session_memory`视图历史快照（如有）或结合`pg_stat_statements`估算的rows和width，证实这些HASH JOIN操作确实产生了巨大的内存中间结果。大量并发会话同时为Hash Join申请大块内存，瞬间耗尽了数据库可用的动态共享内存和操作系统内存，导致swap激增并最终触发OOM。

### 修复措施

临时缓解与长期优化。

**修复操作**:

- 【临时】通过gsql连接数据库，使用`SELECT pg_terminate_backend(pid)`终止部分正在执行报表查询的会话，快速释放内存。
- 【配置】与业务方协调，在数据库层面为报表用户设置资源池（Resource Pool），限制其最大并发数（如从30降至10）和总内存配额。
- 【优化】建议开发人员优化SQL，例如为JOIN条件添加索引将HASH JOIN转为NESTLOOP INDEX JOIN，或增加过滤条件减少参与JOIN的数据量。
- 【监控】加强对于`dbe_perf.memory_node_detail`中动态内存使用率的监控告警，设置阈值（如85%）。
