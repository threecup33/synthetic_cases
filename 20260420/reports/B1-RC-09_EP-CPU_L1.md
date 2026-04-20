# 并行查询配置过高导致CPU持续饱和

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `B1-RC-09_EP-CPU_L1` |
| 生成模式 | direct |
| 根因 | B1-RC-09 — 并行查询配置不当 |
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
  - `max_connections` = `1000`
  - `shared_buffers` = `16GB`
  - `work_mem` = `64MB`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| B1-RC-09 | RC | 并行查询配置不当 | root_cause |
| OB-017 | OB | load average超过CPU核数 | intermediate |
| OB-016 | OB | CPU使用率持续超过90% | surface |

### 因果边

- **B1-RC-09** → **OB-017**: `max_parallel_workers` 和 `parallel_workers_policy` 配置过高，导致大量并发查询请求并行执行，每个并行查询会启动多个工作进程，使得系统负载（load average）远超物理CPU核心数。
- **OB-017** → **OB-016**: 过高的系统负载意味着大量进程（包括并行工作进程）在CPU就绪队列中等待调度，CPU上下文切换开销剧增，且所有CPU核心持续处于高饱和度工作状态，导致整体CPU使用率持续超过90%。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发CPU使用率告警，显示数据库主节点CPU使用率持续超过95%，持续时间超过15分钟。

**观察到的现象**: OB-016

### 排查过程 [T+5m]

登录数据库主节点，首先检查操作系统层面负载和进程情况。

**观察到的现象**: OB-017

**执行的命令**:

```sql
top -H -b -n 1 | head -20
```

```sql
uptime
```

```sql
ps -ef | grep gaussdb | grep -v grep
```

**关键发现**: `uptime` 显示 load average 高达 48.5，而服务器物理CPU核心数为16。`top` 命令显示大量 `gaussdb: parallel worker` 进程占用CPU资源。

**考虑的假设**: C1-RC-01, C1-RC-02, B1-RC-09
**排除的假设**: C1-RC-01：未观察到大量全表扫描的典型I/O等待现象。, C1-RC-02：检查 `pg_stat_activity`，活跃会话数正常，并非海量短连接。

### 根因确认 [T+15m]

深入分析数据库内部并行查询配置和当前执行情况。

**确认根因**: B1-RC-09
**证据**: 使用 gsql 连接数据库，查询关键并行参数和当前活动会话的并行执行计划。
1. `SHOW max_parallel_workers;` 返回 `64`。
2. `SHOW parallel_workers_policy;` 返回 `auto`，但结合 `dbe_perf.session_stat_activity` 视图，发现大量会话的查询计划（通过 `EXPLAIN (analyze, verbose) <query>` 对慢SQL分析）都使用了并行度（`Workers Planned`）为8或16，远超实际需求。
3. 查询 `SELECT pid, query, parallel_workers FROM dbe_perf.session_stat_activity WHERE state = 'active';` 确认大量活跃查询都在使用高并行度。
结论：`max_parallel_workers` 设置过高（64），且优化器在`auto`策略下为许多本可快速完成的查询分配了过高的并行度，导致瞬间启动大量并行工作进程，耗尽CPU资源。

### 修复措施

动态调整并行查询参数，并优化相关查询。

**修复操作**:

- 1. 动态降低并行工作进程上限：`gsql -c "SET max_parallel_workers = 16;"` （立即生效，缓解当前压力）。
- 2. 分析业务SQL，对部分不必要使用并行或可优化的小表查询，在应用层或使用 `SET max_parallel_workers_per_gather = 0;` 在会话级禁用并行。
- 3. 永久性修改配置文件 `postgresql.conf`，将 `max_parallel_workers` 从64调整为16，`max_parallel_workers_per_gather` 从默认值8调整为4，并重启数据库服务使配置生效。
- 4. 建议业务方对关键报表SQL进行Review，确保并行度设置合理。
