# 高并发并行查询配置不当导致CPU持续过载

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `C1-RC-04_EP-CPU_L2` |
| 生成模式 | direct |
| 根因 | C1-RC-04 — 不合理并行查询配置 |
| 表象入口 | OB-016 — CPU使用率持续超过90% |
| 入口组 | EP-CPU |
| 复杂度等级 | L2 (score=4) |
| 链路深度 | 3 |
| 涉及 OB 数 | 3 |
| 误导假设数 | 0 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 分布式
- 节点数: 3
- 数据库版本: GaussDB 6.0
- 关键配置:
  - `max_connections` = `500`
  - `query_dop` = `32`
  - `max_active_global_statements` = `64`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| C1-RC-04 | RC | 不合理并行查询配置 | root_cause |
| OB-015 | OB | 活跃线程数达到配置上限 | intermediate |
| OB-017 | OB | load average超过CPU核数 | intermediate |
| OB-016 | OB | CPU使用率持续超过90% | surface |

### 因果边

- **C1-RC-04** → **OB-015**: 并行查询配置参数（如max_active_global_statements, query_dop）设置过高，导致单个查询会启动大量并行工作线程（workers）。当多个此类查询并发执行时，会迅速创建出远超CPU核心数的活跃线程，使活跃线程数达到或超过max_connections等配置上限。
- **OB-015** → **OB-017**: 大量超出物理CPU核心数的活跃线程在操作系统调度队列中轮转，导致大量线程处于可运行（Runnable）状态，等待CPU时间片。这种严重的线程过载直接反映为系统负载平均值（load average）持续、显著地超过CPU物理核心数。
- **OB-017** → **OB-016**: 极高的系统负载平均值意味着CPU调度队列积压严重。操作系统内核需要频繁进行上下文切换以服务这些过量的线程，上下文切换本身消耗CPU周期，且线程间的CPU时间片争抢导致CPU始终处于高利用率状态，无法进入空闲，因此CPU使用率持续超过90%。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发CPU使用率告警，显示某CN节点CPU使用率持续超过95%，持续时间超过15分钟。

**观察到的现象**: OB-016

### 排查过程 [T+5m]

登录告警CN节点，首先检查系统负载和进程状态。

**观察到的现象**: OB-017

**执行的命令**:

```sql
top -H -b -n 1 | head -20
```

```sql
uptime
```

**关键发现**: 系统负载平均值（load avg）高达48，而该节点CPU物理核心数为16。top命令显示大量名为‘gaussdb: worker process’的进程占用CPU。

**考虑的假设**: C1-RC-01, C1-RC-02, C1-RC-04
**排除的假设**: C1-RC-01：检查dbe_perf.statement发现，高CPU消耗的查询并非全是全表扫描，且部分查询计划显示使用了并行扫描。C1-RC-02：通过gsql连接数据库，查询dbe_perf.session_statistics，发现活跃会话数并未异常高，但每个会话下的线程数很多。

### 根因确认 [T+15m]

深入分析数据库内部线程和并行查询配置。

**执行的命令**:

```sql
gsql -d postgres -c "SELECT count(*), state FROM dbe_perf.thread_wait_status WHERE node_name = 'cn_001' GROUP BY state;"
```

```sql
gsql -d postgres -c "SHOW query_dop;"
```

```sql
gsql -d postgres -c "SHOW max_active_global_statements;"
```

```sql
gsql -d postgres -c "SELECT query, pid, query_dop FROM dbe_perf.session_statistics ss JOIN dbe_perf.global_threadpool_status gts ON ss.tid = gts.threadid WHERE ss.state = 'active' AND gts.node_name = 'cn_001';"
```

**确认根因**: C1-RC-04
**证据**: 1. `dbe_perf.thread_wait_status` 显示 `run` 状态的线程数超过800，远超 `max_connections`（500）。2. 参数 `query_dop` 被设置为32，`max_active_global_statements` 为64。3. 当前活跃的查询显示其 `query_dop` 值普遍较高（16-32）。计算表明：即使只有少数几个高dop查询并发，产生的worker线程数（查询数 * query_dop）也会轻松突破物理CPU核心数，导致线程过载。这证实了不合理的并行度配置是根源。

### 修复措施

临时降低并行度以缓解CPU压力，并制定长期优化策略。

**修复操作**:

- 在业务低峰期，通过gsql动态调整会话级和全局级并行度参数：`SET query_dop = 4;` 对应用会话进行引导。
- 评估业务查询特征，将全局参数 `query_dop` 从32调整为更合理的值8（`gs_guc reload -Z coordinator -N cn_001 -I all -c 'query_dop=8'`）。
- 建议应用对适合并行的复杂分析型查询显式指定并行度，对OLTP类短查询避免使用并行。
- 将 `max_active_global_statements` 与 `query_dop` 的乘积纳入容量规划监控，确保其值不超过（CPU核数 * 一个合理系数，如2-3）。
