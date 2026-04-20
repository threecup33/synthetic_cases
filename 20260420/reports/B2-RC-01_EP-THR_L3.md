# 长事务持锁阻塞业务更新致线程池饱和

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `B2-RC-01_EP-THR_L3` |
| 生成模式 | direct |
| 根因 | B2-RC-01 — 等待行锁被其他事务阻塞 |
| 表象入口 | OB-014 — 线程池队列积压 |
| 入口组 | EP-THR |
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
  - `thread_pool_worker` = `100`
  - `lock_timeout` = `1min`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| B2-RC-01 | RC | 等待行锁被其他事务阻塞 | root_cause |
| OB-010 | OB | 锁等待出现 | intermediate |
| OB-005 | OB | 语句长时间running无进展 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | intermediate |
| OB-015 | OB | 活跃线程数达到配置上限 | intermediate |
| OB-014 | OB | 线程池队列积压 | surface |

### 因果边

- **B2-RC-01** → **OB-010**: 一个长事务持有对关键业务表（如订单表）的行级排他锁（FOR UPDATE）且未提交，后续大量并发更新/删除同一批订单行的业务事务因等待该行锁而被阻塞，在 pg_stat_activity 中显示为 waiting 状态。
- **OB-010** → **OB-005**: 被阻塞的事务（waiting 状态）在等待锁释放期间，其 SQL 语句执行时间持续累加，但在 pg_stat_activity 中状态保持为 'active'，从应用角度看就是语句长时间 running 但没有任何进展。
- **OB-005** → **OB-004**: 大量业务事务因锁等待而执行时间变长，导致应用端感知的查询（或事务）整体响应时间（P99）显著升高，业务监控触发慢查询告警。
- **OB-004** → **OB-015**: 由于每个被阻塞的事务都占用一个数据库连接和对应的后端线程（在 GaussDB 线程池模式下），且这些事务因等待锁而长时间无法完成，导致活跃线程数（dbe_perf.session_stat）持续保持在 thread_pool_worker 配置的上限值。
- **OB-015** → **OB-014**: 当活跃线程数达到上限后，新的客户端连接请求无法立即分配到工作线程进行处理，只能进入线程池的等待队列。监控系统检测到连接排队时间超过阈值，触发线程池队列积压告警。

## 误导假设

### 假设 1: B2-RC-02 — 存储子系统被并发任务挤占致I/O排队

- 支持该假设的 OB: OB-004, OB-005
- 排除证据: DBA 使用 iostat -x 1 命令观察磁盘 I/O 指标，发现 await 和 %util 均处于正常水平，未出现持续高位。同时，查询 dbe_perf.session_stat 视图，发现大量会话的 wait_status 为 'waiting' 且 wait_event 与锁相关（如 'Lock'），而非 'IO' 或 'DataFileRead'。这排除了存储 I/O 瓶颈导致语句 Hang 的假设。

## 诊断过程

### 告警触发 [T+0m]

DBA 收到监控告警，提示数据库连接池队列积压，大量应用请求超时。通过 gsql 连接数据库时也感觉响应缓慢。

**观察到的现象**: OB-014

### 排查过程 [T+5m]

首先检查数据库整体状态和资源使用情况。

**观察到的现象**: OB-015

**执行的命令**:

```sql
gsql -d postgres -c "SELECT count(*), state FROM dbe_perf.session_stat WHERE pid != pg_backend_pid() GROUP BY state;"
```

```sql
gsql -d postgres -c "SELECT count(*) as active_threads FROM dbe_perf.session_stat WHERE state='active';"
```

```sql
top -b -n 1 | head -20
```

```sql
iostat -x 1 5
```

**关键发现**: 1. 活跃会话数达到100（等于thread_pool_worker配置）。2. CPU使用率约60%，不算极端。3. 磁盘I/O指标（await, %util）正常，未发现瓶颈。初步怀疑是大量慢查询或锁争用。

**考虑的假设**: B2-RC-01, B2-RC-02
**排除的假设**: B2-RC-02：磁盘I/O指标正常，排除存储子系统瓶颈。

### 排查过程 [T+10m]

深入分析当前活动会话，寻找阻塞源头。

**观察到的现象**: OB-010, OB-005, OB-004

**执行的命令**:

```sql
gsql -d postgres -c "SELECT pid, state, query_start, query, wait_event, wait_event_type FROM dbe_perf.session_stat WHERE state='active' ORDER BY query_start LIMIT 20;"
```

```sql
gsql -d postgres -c "SELECT locktype, relation::regclass, mode, granted, pid, fastpath FROM pg_locks l JOIN dbe_perf.session_stat s ON l.pid = s.pid WHERE s.state='active' AND granted = false;"
```

```sql
gsql -d postgres -c "SELECT blocked_locks.pid AS blocked_pid, blocked_activity.query AS blocked_query, blocking_locks.pid AS blocking_pid, blocking_activity.query AS blocking_query FROM pg_catalog.pg_locks blocked_locks JOIN pg_catalog.pg_stat_activity blocked_activity ON blocked_locks.pid = blocked_activity.pid JOIN pg_catalog.pg_locks blocking_locks ON blocking_locks.locktype = blocked_locks.locktype AND blocking_locks.DATABASE IS NOT DISTINCT FROM blocked_locks.DATABASE AND blocking_locks.relation IS NOT DISTINCT FROM blocked_locks.relation AND blocking_locks.page IS NOT DISTINCT FROM blocked_locks.page AND blocking_locks.tuple IS NOT DISTINCT FROM blocked_locks.tuple AND blocking_locks.virtualxid IS NOT DISTINCT FROM blocked_locks.virtualxid AND blocking_locks.transactionid IS NOT DISTINCT FROM blocked_locks.transactionid AND blocking_locks.classid IS NOT DISTINCT FROM blocked_locks.classid AND blocking_locks.objid IS NOT DISTINCT FROM blocked_locks.objid AND blocking_locks.objsubid IS NOT DISTINCT FROM blocked_locks.objsubid AND blocking_locks.pid != blocked_locks.pid JOIN pg_catalog.pg_stat_activity blocking_activity ON blocking_locks.pid = blocking_activity.pid WHERE NOT blocked_locks.granted;"
```

**关键发现**: 1. 发现大量会话状态为 'active' 但 wait_event_type 为 'Lock'。2. 锁等待查询显示，超过50个会话在等待行锁（tuple）。3. 阻塞链分析定位到一个PID为 7890 的会话，其执行了一个长时间未提交的 `SELECT ... FOR UPDATE` 语句，锁定了订单表的大量行。该会话已运行超过30分钟。

**考虑的假设**: B2-RC-01

### 根因确认 [T+20m]

确认根因为长事务持锁。

**确认根因**: B2-RC-01
**证据**: 1. 明确的阻塞链：PID 7890（阻塞者）持有对表 `orders` 的行级排他锁（`FOR UPDATE`），且其事务开始时间远早于其他被阻塞会话。2. 被阻塞的会话（约50个）均在等待 `tuple` 锁，且其 SQL 均为对 `orders` 表的更新或删除操作，目标行与阻塞者锁定的行重叠。3. 阻塞会话的查询为后台批处理任务，因逻辑复杂且未设置合理的超时和提交点，导致长事务持锁。

### 修复措施

紧急终止阻塞源，优化批处理任务设计。

**修复操作**:

- 使用 `SELECT pg_terminate_backend(7890);` 终止阻塞源头会话，释放行锁。
- 观察线程池队列迅速清空，活跃线程数下降，业务恢复。
- 与开发团队复盘，要求对长时间运行的批处理任务进行改造：a) 使用更小的批次提交。b) 在 `SELECT ... FOR UPDATE` 后设置 `lock_timeout`。c) 避免在业务高峰时段执行大批量锁定操作。
