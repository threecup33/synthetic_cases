# 并发转账业务锁序不一致触发死锁，导致CPU持续高负载

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `B3-RC-03_EP-CPU_L3` |
| 生成模式 | direct |
| 根因 | B3-RC-03 — 锁获取顺序不一致致死锁 |
| 表象入口 | OB-016 — CPU使用率持续超过90% |
| 入口组 | EP-CPU |
| 复杂度等级 | L2 (score=7) |
| 链路深度 | 4 |
| 涉及 OB 数 | 5 |
| 误导假设数 | 1 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 主备
- 节点数: 3
- 数据库版本: openGauss 5.0.0
- 关键配置:
  - `max_connections` = `1000`
  - `thread_pool_workers` = `64`
  - `deadlock_timeout` = `1s`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| B3-RC-03 | RC | 锁获取顺序不一致致死锁 | root_cause |
| OB-011 | OB | 死锁日志出现 | intermediate |
| OB-005 | OB | 语句长时间running无进展 | intermediate |
| OB-014 | OB | 线程池队列积压 | intermediate |
| OB-017 | OB | load average超过CPU核数 | intermediate |
| OB-016 | OB | CPU使用率持续超过90% | surface |

### 因果边

- **B3-RC-03** → **OB-011**: 两个或多个并发事务以不一致的顺序请求行级锁，形成循环等待，数据库检测到死锁并记录日志。
- **OB-011** → **OB-005**: 死锁检测后，数据库会强制中止其中一个事务以打破死锁，被中止的事务回滚，其关联的会话可能重试或挂起，导致相关查询长时间处于运行状态但无实际进展。
- **OB-005** → **OB-014**: 大量查询因死锁回滚后重试或长时间挂起，持续占用数据库工作线程，导致新到达的查询请求无法立即获得线程资源，在队列中积压。
- **OB-014** → **OB-017**: 线程池队列积压导致大量查询处于可运行状态，操作系统调度器需要频繁切换上下文以处理这些等待线程，使得系统负载平均值（load average）显著升高，超过CPU物理核心数。
- **OB-017** → **OB-016**: 高系统负载意味着大量进程（包括数据库工作线程）处于可运行状态，争抢CPU时间片，导致CPU使用率持续处于高位。

## 误导假设

### 假设 1: B3-RC-01 — 长事务未及时提交持锁

- 支持该假设的 OB: OB-005, OB-010
- 排除证据: 通过查询 `dbe_perf.wait_events` 和 `pg_stat_activity`，发现存在大量锁等待，但进一步分析 `pg_locks` 视图，并未发现某个特定事务持有大量锁并长时间不提交。所有阻塞链的源头事务持续时间均在正常业务范围内，且 `pg_stat_activity` 中 `state` 为 'idle in transaction' 的会话数量极少，排除了长事务持锁导致大规模阻塞的假设。

## 诊断过程

### 告警触发 [T+0m]

监控平台触发CPU使用率告警，显示数据库主节点CPU使用率持续超过95%，持续10分钟。同时，业务侧反馈部分转账类交易响应时间显著变慢，偶尔出现超时。

**观察到的现象**: OB-016

### 排查过程 [T+5m]

DBA登录主节点，首先检查系统负载和数据库活跃会话。使用 `top` 命令确认系统负载平均值（load avg）高达48（机器为32核）。通过 `gsql` 连接数据库，查询当前活跃会话和等待事件。

**观察到的现象**: OB-017, OB-018, OB-010, OB-011

**执行的命令**:

```sql
top -b -n 1 | head -5
```

```sql
gsql -d postgres -c "SELECT count(*), state FROM pg_stat_activity WHERE pid <> pg_backend_pid() GROUP BY state;"
```

```sql
gsql -d postgres -c "SELECT wait_event, count(*) FROM dbe_perf.wait_events WHERE wait_event <> '' GROUP BY wait_event ORDER BY count DESC LIMIT 10;"
```

**关键发现**: 系统负载高达48。数据库中有超过50个会话状态为 'active'，且 `dbe_perf.wait_events` 显示大量会话在等待 'Lock' 事件。同时，在 `pg_log` 目录的最新日志中，发现了多条 'deadlock detected' 的日志记录。

**考虑的假设**: B3-RC-01, B3-RC-03
**排除的假设**: B3-RC-01 (排查过程见 red_herrings)

### 根因确认 [T+25m]

聚焦死锁日志。分析具体的死锁报告，并复现业务逻辑。发现核心问题在于一个批量处理作业中的两个并发线程，执行转账业务时更新账户表的顺序不一致。线程A先更新账户X后更新账户Y，线程B先更新账户Y后更新账户X。在高并发下，极易形成循环等待。同时检查线程池状态，发现工作线程已满，队列中有积压。

**执行的命令**:

```sql
tail -n 100 /var/log/gaussdb/pg_log/postgresql-*.log | grep -A 20 'deadlock detected'
```

```sql
gsql -d postgres -c "SELECT queued_requests, total_processed FROM dbe_perf.thread_pool_status;"
```

```sql
gsql -d postgres -c "SELECT query FROM pg_stat_activity WHERE wait_event_type = 'Lock' AND state = 'active' LIMIT 2;"
```

**确认根因**: B3-RC-03
**证据**: 1. 日志中明确的死锁报告显示事务T1持有账户X的锁、请求账户Y的锁，事务T2持有账户Y的锁、请求账户X的锁，形成典型的循环等待。2. 对相关业务代码（模拟查询）的审查证实，两个并发执行的存储过程在更新 `accounts` 表时，因输入参数顺序不同，导致了锁请求顺序不一致。3. `dbe_perf.thread_pool_status` 显示 `queued_requests` 持续大于0，证实线程池队列积压。

### 修复措施

修复措施分为紧急缓解和根本解决。

**修复操作**:

- 紧急措施：联系业务方，临时暂停触发死锁的批量作业，并重启部分长时间挂起的会话（`SELECT pg_terminate_backend(pid) FROM pg_stat_activity WHERE state = 'active' AND wait_event_type = 'Lock' AND now() - state_change > interval '5 min';`）。CPU使用率和负载迅速下降。
- 根本解决：1. 与开发团队协作，修改批量转账作业的逻辑，强制规定对所有账户ID的更新必须按照统一的排序规则（如按ID升序）进行，确保全局锁获取顺序一致。2. 在应用层为高频转账操作增加重试机制，并设置合理的重试间隔和次数。3. 评估并优化 `deadlock_timeout` 参数，避免过短的死锁检测间隔带来额外开销。
