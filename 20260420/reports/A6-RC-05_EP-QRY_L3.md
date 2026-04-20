# 分布式 GaussDB 集群因线程池耗尽导致查询大面积超时

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `A6-RC-05_EP-QRY_L3` |
| 生成模式 | direct |
| 根因 | A6-RC-05 — 线程池耗尽新请求无法处理 |
| 表象入口 | OB-004 — 查询响应时间异常升高 |
| 入口组 | EP-QRY |
| 复杂度等级 | L2 (score=7) |
| 链路深度 | 4 |
| 涉及 OB 数 | 5 |
| 误导假设数 | 1 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 分布式
- 节点数: 3
- 数据库版本: GaussDB 6.0
- 关键配置:
  - `thread_pool_workers` = `64`
  - `max_connections` = `1000`
  - `session_timeout` = `10min`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| A6-RC-05 | RC | 线程池耗尽新请求无法处理 | root_cause |
| OB-014 | OB | 线程池队列积压 | intermediate |
| OB-015 | OB | 活跃线程数达到配置上限 | intermediate |
| OB-018 | OB | pg_stat_activity显示大量active查询 | intermediate |
| OB-005 | OB | 语句长时间running无进展 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | surface |

### 因果边

- **A6-RC-05** → **OB-014**: 线程池（thread_pool）中所有工作线程（worker）均被占用，新到达的客户端连接请求无法立即获得处理线程，只能在队列中等待，导致队列长度持续增长。
- **OB-014** → **OB-015**: 由于线程池队列积压，意味着所有配置的线程池工作线程（thread_pool_workers）都处于忙碌状态，已达到配置的并发处理上限。
- **OB-015** → **OB-018**: 活跃线程数达到上限，意味着每个工作线程都在处理一个客户端会话，这些会话对应的查询在系统视图 pg_stat_activity 中均显示为 active 状态。
- **OB-018** → **OB-005**: 大量查询处于 active 状态，但系统处理能力已达上限，新查询和部分已分配的查询因CPU时间片争抢和调度延迟，执行进度极其缓慢，表现为长时间 running 但无实际进展。
- **OB-005** → **OB-004**: 大量查询执行停滞，无法在预期时间内返回结果，导致应用端感知到的平均查询响应时间（P99/P95）异常升高，最终触发应用超时告警。

## 误导假设

### 假设 1: A6-RC-02 — 长事务未提交持续占用资源

- 支持该假设的 OB: OB-005, OB-018
- 排除证据: 通过 gsql 连接数据库，执行 `SELECT pid, state, xact_start, query_start, query FROM dbe_perf.session_stat_activity WHERE state = 'active' ORDER BY xact_start;` 检查。发现虽然有很多 active 查询，但事务开始时间（xact_start）并不古老，且大部分是短查询。同时，检查 `pg_locks` 视图，未发现大量行锁或表锁被少数几个长事务长期持有。排除了长事务阻塞大量其他查询的假设。

## 诊断过程

### 告警触发 [T+0m]

DBA 收到应用监控告警，显示业务关键接口 P99 响应时间从平时的 200ms 飙升至 30 秒以上，大量请求超时。登录到应用服务器，查看日志确认超时错误码与数据库连接或查询执行超时相关。

**观察到的现象**: OB-004

### 排查过程 [T+5m]

首先通过 cm_ctl 检查集群状态，确认所有 CN 和 DN 节点在线，无节点故障告警。然后使用 gsql 连接到其中一个 CN，检查当前活动会话。

**观察到的现象**: OB-018, OB-005

**执行的命令**:

```sql
cm_ctl query -Cvid
```

```sql
gsql -p 25308 -d postgres -c "SELECT count(*), state FROM dbe_perf.session_stat_activity GROUP BY state;"
```

**关键发现**: 集群状态正常（排除 OB-040, OB-041）。但发现 active 状态的会话数量高达 60 多个，且持续不降。同时，观察到大量查询在 pg_stat_activity 中显示为 ‘active’ 但执行时间（duration）已远超平时。

**考虑的假设**: A6-RC-02, B3-RC-01
**排除的假设**: A6-RC-02 (证据见 red_herrings), B3-RC-01 (通过检查 pg_locks 未发现严重的锁等待链)

### 根因确认 [T+15m]

排除锁和长事务后，怀疑是资源调度问题。检查线程池状态和操作系统负载。

**确认根因**: A6-RC-05
**证据**: 1. 执行 `gsql -c \"SELECT sum(waiting) waiting_count, sum(working) working_count FROM dbe_perf.threadpool_status;\"`，发现 working_count 恒定为 64（等于 thread_pool_workers 配置），waiting_count 持续在 20 以上，表明线程池已满且有队列积压（OB-014, OB-015）。
2. 执行 `gsql -c \"SELECT * FROM dbe_perf.threadpool_status;\"`，确认所有线程组（group）的 worker 都在忙碌。
3. 结合之前观察到的 active 会话数（~60）与线程池 worker 数（64）基本吻合，确认新会话无法获取工作线程，只能在队列等待，导致查询响应时间飙升。根本原因是业务高峰期的并发请求量超过了线程池的并发处理能力。

### 修复措施

临时扩容线程池并优化业务查询，长期规划调整线程池配置。

**修复操作**:

- 1. 业务低峰期，动态调整线程池参数：`gs_guc reload -Z coordinator -N all -I all -c \"thread_pool_workers=96\"`。
- 2. 联合开发团队，对监控中发现的几个执行时间最长的 SQL 进行优化，减少单个查询的资源占用时间。
- 3. 制定容量规划，根据业务并发模型，将 thread_pool_workers 的默认值从 64 调整为 96，并监控线程池队列长度指标。
