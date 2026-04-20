# 线程池配置不足引发CPU持续高负载

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `B4-RC-01_EP-CPU_L2` |
| 生成模式 | direct |
| 根因 | B4-RC-01 — 线程池大小配置不足 |
| 表象入口 | OB-016 — CPU使用率持续超过90% |
| 入口组 | EP-CPU |
| 复杂度等级 | L1 (score=4) |
| 链路深度 | 3 |
| 涉及 OB 数 | 3 |
| 误导假设数 | 0 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 分布式
- 节点数: 3
- 数据库版本: GaussDB 6.0
- 关键配置:
  - `thread_pool_attr` = `'16,2,(cpubind:0-3)'`
  - `max_connections` = `1000`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| B4-RC-01 | RC | 线程池大小配置不足 | root_cause |
| OB-015 | OB | 活跃线程数达到配置上限 | intermediate |
| OB-014 | OB | 线程池队列积压 | intermediate |
| OB-016 | OB | CPU使用率持续超过90% | surface |

### 因果边

- **B4-RC-01** → **OB-015**: 线程池最大线程数（thread_pool_attr）配置过低，当并发连接请求超过此限制时，所有可用的工作线程（worker）都被占用，导致活跃线程数达到上限。
- **OB-015** → **OB-014**: 由于所有工作线程都在处理现有请求，新到达的查询请求无法立即分配到工作线程，只能在监听线程（listener）管理的队列中等待，造成线程池队列积压。
- **OB-014** → **OB-016**: 监听线程需要持续轮询队列状态、管理请求分发，同时处理大量积压请求的上下文切换开销巨大。此外，已获得线程的查询在CPU上执行，而队列中的请求等待也消耗监听线程的CPU资源，导致整体CPU使用率持续高位。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发告警，显示某CN节点的CPU使用率持续超过95%，持续时间超过10分钟。通过操作系统命令top观察，占用CPU的主要是GaussDB的进程。

**观察到的现象**: OB-016

### 排查过程 [T+5m]

DBA登录问题CN节点，首先检查当前活跃会话和查询状态，以排除慢查询或锁等待导致CPU高的可能性。

**观察到的现象**: OB-018

**执行的命令**:

```sql
gsql -d postgres -p 25308 -c "SELECT count(*), state FROM dbe_perf.session_stat GROUP BY state;"
```

```sql
gsql -d postgres -p 25308 -c "SELECT query, state, duration FROM dbe_perf.session_stat WHERE state='active' ORDER BY duration DESC LIMIT 10;"
```

```sql
gsql -d postgres -p 25308 -c "SELECT wait_status, count(*) FROM dbe_perf.wait_events WHERE wait_status!='none' GROUP BY wait_status;"
```

**关键发现**: 发现大量会话状态为‘active’，但执行的查询多为简单的点查，单个查询耗时并不长（<100ms）。未发现明显的锁等待事件。这初步排除了由少数几个复杂慢查询（B4-RC-02）或锁竞争（B3-RC-01）导致CPU饱和的假设。

**考虑的假设**: B4-RC-02, B3-RC-01, C1-RC-02
**排除的假设**: B4-RC-02：未发现长期运行的慢查询。, B3-RC-01：wait_events中未显示显著的锁等待。

### 根因确认 [T+15m]

既然不是单个查询慢，则可能是并发调度问题。DBA检查线程池状态，并与当前连接数、CPU核数进行对比分析。

**确认根因**: B4-RC-01
**证据**: 执行命令 `gsql -d postgres -p 25308 -c "SELECT name, setting FROM pg_settings WHERE name LIKE 'thread_pool%';"` 发现 `thread_pool_attr` 配置为 ‘16,2,(cpubind:0-3)’，即最大工作线程数为16。同时，通过 `gsql -d postgres -p 25308 -c "SELECT count(*) FROM dbe_perf.thread_wait_status WHERE thread_name LIKE 'worker%' AND status='accepted';"` 查询到活跃的工作线程数持续为16（达到上限）。再通过 `gsql -d postgres -p 25308 -c "SELECT * FROM dbe_perf.threadpool_status;"` 观察到 `pending_request_count`（队列中等待的请求数）持续高达数百。结合业务反馈此时并发请求约300个，远超过16个工作线程的处理能力。根本原因是线程池最大线程数配置（16）相对于业务实际并发量（~300）严重不足，导致请求队列积压，监听线程和有限的工作线程在高并发调度下陷入繁忙，引发CPU使用率持续超过90%。

### 修复措施

根据服务器CPU核数（32核）和业务并发模式，动态调整线程池配置，并观察效果。

**修复操作**:

- 使用gsql连接数据库，执行：`ALTER SYSTEM SET thread_pool_attr TO '64,4,(cpubind:0-31)';`
- 执行 `SELECT pg_reload_conf();` 使配置生效（在线生效，无需重启）。
- 持续监控 `dbe_perf.threadpool_status` 视图和节点CPU使用率，确认 `pending_request_count` 下降至个位数，CPU使用率回落至正常水平（40%-60%）。
