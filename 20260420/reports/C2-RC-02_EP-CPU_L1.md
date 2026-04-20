# work_mem配置过高引发OOM，连锁反应导致CPU持续告警

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `C2-RC-02_EP-CPU_L1` |
| 生成模式 | direct |
| 根因 | C2-RC-02 — work_mem过大致并发内存消耗 |
| 表象入口 | OB-016 — CPU使用率持续超过90% |
| 入口组 | EP-CPU |
| 复杂度等级 | L2 (score=3) |
| 链路深度 | 2 |
| 涉及 OB 数 | 2 |
| 误导假设数 | 0 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 主备
- 节点数: 2
- 数据库版本: openGauss 5.0.0
- 关键配置:
  - `work_mem` = `256MB`
  - `max_connections` = `500`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| C2-RC-02 | RC | work_mem过大致并发内存消耗 | root_cause |
| OB-019 | OB | OOM Killer触发 | intermediate |
| OB-016 | OB | CPU使用率持续超过90% | surface |

### 因果边

- **C2-RC-02** → **OB-019**: work_mem参数设置过大（如256MB），当大量并发查询（如报表生成）同时执行排序、哈希连接等操作时，每个会话都会尝试申请其配置的work_mem内存。并发数乘以work_mem值远超节点物理内存，导致系统内存耗尽，触发Linux OOM Killer强制终止进程以回收内存。
- **OB-019** → **OB-016**: OOM Killer频繁终止关键数据库进程（如gaussdb主进程或其子进程），导致数据库服务中断或连接断开。应用端连接池会立即发起重连，并重新执行失败的查询。这种进程反复被杀和重启、查询反复失败和重试的循环，产生了大量短时、高CPU消耗的系统调用和进程创建销毁开销，使得系统CPU使用率持续处于高位。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发CPU使用率持续超过90%的告警，持续时间超过15分钟。通过操作系统命令top观察，发现系统load average（OB-017）也持续超过CPU核数，但用户感知的数据库查询响应时间（OB-004）并未普遍变慢，部分查询偶发连接中断。

**观察到的现象**: OB-016, OB-017, OB-004

### 排查过程 [T+10m]

DBA首先怀疑是业务高峰或慢查询导致。使用gsql连接数据库，查询dbe_perf.session_stat视图，发现活跃会话数（OB-018）并未达到max_connections上限，且多数查询执行时间正常。检查pg_stat_activity，未发现明显的锁等待（OB-010）或长事务（OB-013）。同时，检查系统日志/var/log/messages，发现了关键线索。

**观察到的现象**: OB-018, OB-010, OB-013, OB-019

**执行的命令**:

```sql
top -c
```

```sql
gsql -d postgres -c "SELECT count(*) FROM dbe_perf.session_stat WHERE state='active';"
```

```sql
gsql -d postgres -c "SELECT query, state, wait_event_type, wait_event FROM pg_stat_activity WHERE state NOT LIKE 'idle' ORDER BY xact_start;"
```

```sql
grep -i 'killed process' /var/log/messages | tail -20
```

**关键发现**: 1. top显示系统sy（系统态）CPU占用异常高，而非us（用户态）。2. 数据库内活跃会话数约80个，远未达到配置上限。3. 系统日志中频繁出现'Out of memory: Killed process XXXX (gaussdb)'的记录，确认OOM Killer被触发（OB-019）。

**考虑的假设**: C1-RC-02, C2-RC-02
**排除的假设**: C1-RC-02（高并发短查询CPU争抢）：虽然CPU高，但数据库内部并未观测到异常高的QPS或大量并发短查询，且CPU高主要是系统态，与业务查询直接导致用户态CPU高的特征不符。

### 根因确认 [T+25m]

OOM Killer触发表明存在内存不足问题。DBA进一步分析内存使用情况。首先检查数据库内存相关参数配置，然后结合OOM发生时间点，分析当时的数据库负载。

**确认根因**: C2-RC-02
**证据**: 1. 执行 `gsql -d postgres -c 'SHOW work_mem;'` 显示 work_mem 配置为 256MB。2. 查询历史监控，发现在告警前一刻，有约30个并发会话同时启动了包含大规模排序（ORDER BY）和哈希连接（HASH JOIN）的复杂报表查询。3. 估算峰值内存需求：30个会话 * 256MB work_mem ≈ 7.5GB，这还不包括shared_buffers和操作系统等其他内存开销，而该节点总物理内存为8GB。这直接导致了系统内存耗尽，触发OOM Killer。

### 修复措施

临时降低work_mem参数，并优化查询，长期规划增加内存或调整架构。

**修复操作**:

- 使用gsql执行：`ALTER SYSTEM SET work_mem TO '16MB';` 并 `SELECT pg_reload_conf();` 动态生效。
- 通知业务方将大批量报表查询错峰执行，避免高并发内存密集型操作同时发生。
- 对相关报表SQL进行复审，考虑增加索引以避免不必要的排序，或分页处理减少单次处理数据量。
- 制定容量规划，评估是否需为数据库节点增加物理内存。
