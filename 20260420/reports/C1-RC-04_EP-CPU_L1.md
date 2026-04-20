# 因全局并行度配置过高导致数据库节点CPU持续饱和

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `C1-RC-04_EP-CPU_L1` |
| 生成模式 | direct |
| 根因 | C1-RC-04 — 不合理并行查询配置 |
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
  - `max_active_global_statements` = `128`
  - `cpu_cores` = `32`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| C1-RC-04 | RC | 不合理并行查询配置 | root_cause |
| OB-017 | OB | load average超过CPU核数 | intermediate |
| OB-016 | OB | CPU使用率持续超过90% | surface |

### 因果边

- **C1-RC-04** → **OB-017**: 全局并行度参数 `max_active_global_statements` 被设置为远大于物理CPU核心数，导致大量查询计划同时启用并行执行，创建了远超系统处理能力的并行工作线程，系统负载急剧升高。
- **OB-017** → **OB-016**: 大量并行工作线程在操作系统调度队列中争抢CPU时间片，导致CPU上下文切换开销巨大，CPU资源被完全用于调度和计算，使用率持续处于高位。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发告警，显示数据库集群中一个CN节点的CPU使用率持续超过95%，持续时间超过10分钟。通过gsql连接到该CN节点，执行top命令确认数据库进程 `gaussdb` 占用了绝大部分CPU资源。

**观察到的现象**: OB-016

### 排查过程 [T+5m]

首先怀疑是业务高峰或特定慢查询导致。通过gsql连接到问题CN，查询当前活跃会话和语句执行情况。

**观察到的现象**: OB-017, OB-018

**执行的命令**:

```sql
gsql -d postgres -p 25308 -c "SELECT pid, query, state, wait_event_type, wait_event FROM dbe_perf.session WHERE state='active' ORDER BY pid;"
```

```sql
gsql -d postgres -p 25308 -c "SELECT datname, usename, application_name, client_addr, state, count(*) FROM dbe_perf.session GROUP BY 1,2,3,4,5 ORDER BY count(*) DESC;"
```

```sql
top -H -p `pidof gaussdb` | head -20
```

**关键发现**: 1. `dbe_perf.session` 显示有大量状态为 `active` 的会话，但查询语句各异，无明显单一热点SQL。2. `top -H` 显示有大量名为 `gaussdb: parallel worker` 的线程，且CPU占用率都很高。3. 操作系统 `load average` 显示为 45.21, 48.33, 49.01，远超该节点32个物理CPU核心数。

**考虑的假设**: C1-RC-01, C1-RC-02, C1-RC-04
**排除的假设**: C1-RC-01：未发现大量 `Seq Scan` 的执行计划。C1-RC-02：会话数并未达到配置上限，且查询并非全是短查询。

### 根因确认 [T+15m]

聚焦于并行工作线程过多的问题。检查数据库并行查询相关配置，并与系统资源进行对比。

**确认根因**: C1-RC-04
**证据**: 执行 `gs_guc check -I all -N all -c max_active_global_statements` 并查询系统视图，确认该参数在所有节点上被统一设置为128。该参数控制全局可同时执行的并行查询数量。结合 `top` 观察到的海量并行工作线程和高达128的配置值（远超32核），确认是过高的并行度配置导致系统创建了远超其处理能力的并行任务，引发CPU资源耗尽和负载飙升。通过 `EXPLAIN (VERBOSE) ` 分析几个活跃查询的计划，确认它们都因该全局配置而启用了并行执行。

### 修复措施

动态调整并行度参数至合理范围，并优化相关查询。

**修复操作**:

- 使用 `gs_guc set -Z coordinator -I all -N all -c 'max_active_global_statements=16'` 命令，将全局并行语句数上限从128动态调整为16（约为CPU核数的一半）。
- 重启CN节点使配置生效（或等待会话重连）。
- 观察监控，CPU使用率和Load Average在5分钟内迅速下降至正常水平（CPU<40%， Load ~10）。
- 制定计划，对特定大查询使用 `SET max_parallel_workers_per_gather = N;` 在会话级进行精细控制，而非依赖过高的全局配置。
