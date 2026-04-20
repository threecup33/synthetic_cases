# 长事务与锁等待叠加导致线程池饱和与请求积压

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `B4-RC-03_EP-THR_L4` |
| 生成模式 | direct |
| 根因 | B4-RC-03 — 长事务持有线程不释放 |
| 表象入口 | OB-014 — 线程池队列积压 |
| 入口组 | EP-THR |
| 复杂度等级 | L3 (score=11) |
| 链路深度 | 5 |
| 涉及 OB 数 | 7 |
| 误导假设数 | 2 |
| 根因汇聚数 | 2 |

## 环境信息

- 集群类型: 分布式
- 节点数: 6
- 数据库版本: GaussDB 6.0
- 关键配置:
  - `max_connections` = `500`
  - `thread_pool_size` = `64`
  - `lock_timeout` = `1min`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| B4-RC-03 | RC | 长事务持有线程不释放 | root_cause |
| B3-RC-01 | RC | 长事务未及时提交持锁 | root_cause |
| OB-013 | OB | 事务平均持续时间异常长 | intermediate |
| OB-010 | OB | 锁等待出现 | intermediate |
| OB-012 | OB | 锁等待时间超过lock_timeout | intermediate |
| OB-005 | OB | 语句长时间running无进展 | intermediate |
| OB-015 | OB | 活跃线程数达到配置上限 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | intermediate |
| OB-014 | OB | 线程池队列积压 | surface |

### 因果边

- **B4-RC-03** → **OB-013**: 应用端存在未提交的长事务，这些事务持续占用数据库连接和线程资源，导致统计信息中事务平均持续时间显著增加。
- **B3-RC-01** → **OB-010**: 长事务持有表锁或行锁，阻塞了其他并发事务对相同数据的访问，导致锁等待队列形成。
- **OB-010** → **OB-012**: 被长事务阻塞的会话等待锁的时间持续累积，最终超过了数据库配置的 lock_timeout 参数值，但会话因等待锁而未被终止。
- **OB-012** → **OB-005**: 由于锁等待超时但会话未结束，这些会话的查询状态持续显示为 'running'，但实际上在等待锁，没有任何执行进展。
- **OB-013** → **OB-015**: 长事务持续占用线程池中的工作线程，导致活跃线程数长时间维持在配置的最大值，新连接无法立即获得线程资源。
- **OB-005** → **OB-015**: 大量因锁等待而卡住的查询同样长期占用其工作线程，进一步加剧了活跃线程数的饱和状态。
- **OB-015** → **OB-004**: 新到达的查询请求因无法立即分配到空闲线程而进入排队状态，从客户端感知到的查询响应时间（包含排队时间）因此异常升高。
- **OB-004** → **OB-014**: 查询响应时间变长导致单位时间内处理的请求数下降，而新请求持续到达，在线程池已满的情况下，请求开始在队列中积压，队列长度持续增长。

## 误导假设

### 假设 1: B4-RC-01 — 线程池大小配置不足

- 支持该假设的 OB: OB-015
- 排除证据: 通过 gsql 连接数据库，查询 `SHOW max_connections;` 和 `SHOW thread_pool_size;`，并与 `dbe_perf.global_threadpool_status` 视图中的配置值对比，发现 `thread_pool_size` 配置为 64，`max_connections` 为 500，而业务高峰期的并发连接数监控历史显示从未超过 300。同时，检查 `gs_guc check` 确认近期未修改过相关参数，排除了配置突然变小的可能。因此，配置本身是充足的。

### 假设 2: B4-RC-02 — 大量慢查询长期占用线程

- 支持该假设的 OB: OB-005, OB-004
- 排除证据: 通过查询 `dbe_perf.session_stat_activity` 视图，筛选状态为 'active' 且执行时间较长的会话。发现大部分长时间运行的会话，其 `wait_event_type` 为 'Lock'，`wait_event` 显示为 'transactionid' 或 'tuple'。进一步使用 `pg_catalog.pg_locks` 视图关联查询，确认这些会话正在等待其他事务持有的锁，而非在进行复杂的计算或 I/O 操作（如 Seq Scan、Sort）。因此，根本原因是锁等待，而非查询本身执行慢。

## 诊断过程

### 告警触发 [T+0m]

监控平台触发告警：应用侧大量请求超时，数据库连接池出现排队。登录数据库管理界面，发现线程池队列长度（thread_pool_queue_size）持续超过 100，且有增长趋势。

**观察到的现象**: OB-014

### 排查过程 [T+5m]

首先检查数据库整体状态和资源使用情况。使用 gsql 连接到 Coordinator Node (CN)，执行一系列诊断命令。

**观察到的现象**: OB-015, OB-005, OB-010

**执行的命令**:

```sql
gsql -d postgres -p 25308 -c "SELECT * FROM dbe_perf.global_threadpool_status;"
```

```sql
gsql -d postgres -p 25308 -c "SELECT count(*), state FROM dbe_perf.session_stat_activity WHERE pid <> pg_backend_pid() GROUP BY state;"
```

```sql
gsql -d postgres -p 25308 -c "SELECT datname, usename, pid, state, query_start, now()-query_start as duration, wait_event_type, wait_event, query FROM dbe_perf.session_stat_activity WHERE state = 'active' AND pid <> pg_backend_pid() ORDER BY duration DESC LIMIT 20;"
```

```sql
gsql -d postgres -p 25308 -c "SHOW max_connections; SHOW thread_pool_size;"
```

```sql
top -b -n 1 | grep gaussdb
```

**关键发现**: 1. `global_threadpool_status` 显示 `pooler_conn_cnt` 和 `thread_pool_busy_ratio` 接近 100%。2. `session_stat_activity` 中大量会话状态为 'active'，且 `duration` 很长，但 `wait_event_type` 多为 'Lock'。3. `max_connections` 和 `thread_pool_size` 配置值充足。4. 系统 CPU 使用率正常，未达到瓶颈。

**考虑的假设**: B4-RC-01, B4-RC-02
**排除的假设**: B4-RC-01 (配置检查充足), B4-RC-02 (慢查询实为锁等待)

### 排查过程 [T+15m]

聚焦于锁等待和长事务分析。尝试找出阻塞源头和长时间运行的事务。

**观察到的现象**: OB-012, OB-013

**执行的命令**:

```sql
gsql -d postgres -p 25308 -c "SELECT pg_blocking_pids(pid) as blocking_pids, pid as blocked_pid, state, wait_event_type, wait_event, now()-query_start as blocked_duration, query FROM dbe_perf.session_stat_activity WHERE wait_event_type = 'Lock' ORDER BY blocked_duration DESC LIMIT 10;"
```

```sql
gsql -d postgres -p 25308 -c "SELECT pid, xact_start, now()-xact_start as xact_duration, query_start, state, query FROM dbe_perf.session_stat_activity WHERE pid IN (SELECT unnest(pg_blocking_pids(pid)) FROM dbe_perf.session_stat_activity WHERE wait_event_type = 'Lock') ORDER BY xact_duration DESC;"
```

```sql
gsql -d postgres -p 25308 -c "SELECT schemaname, relname, pg_relation_size(schemaname||'.'||relname) as size, n_live_tup, n_dead_tup, last_autovacuum, last_autoanalyze FROM pg_catalog.pg_stat_user_tables WHERE n_dead_tup > 1000 ORDER BY n_dead_tup DESC LIMIT 5;"
```

**关键发现**: 1. 锁等待链条清晰，指向少数几个特定的 `blocking_pids`。2. 这些阻塞源会话的 `xact_start` 时间非常早，事务持续时间（`xact_duration`）已超过 30 分钟，且其执行的 SQL 是一个未提交的批量数据导入操作。3. 相关表的死元组比例不高，autovacuum 运行正常，排除因清理不及时导致的锁竞争加剧。

**考虑的假设**: B3-RC-01, B1-RC-03
**排除的假设**: B1-RC-03 (autovacuum正常)

### 根因确认 [T+25m]

综合所有证据，确认根因。联系应用团队确认了在故障发生前，有一个后台数据同步任务启动，该任务使用了一个未设置超时和分批提交的事务。

**确认根因**: B4-RC-03, B3-RC-01
**证据**: 1. 存在明确的事务源头（特定 PID），其 `xact_duration` 异常长（>30min），直接对应 `B4-RC-03`。2. 该长事务持有锁（通过 `pg_locks` 视图关联确认持有 ExclusiveLock），阻塞了大量后续对相同数据行的更新/删除操作，对应 `B3-RC-01`。3. 这两个根因共同作用：长事务占用线程（B4-RC-03）并持有锁（B3-RC-01）-> 引发锁等待和更多线程被占用 -> 线程池饱和 -> 新请求排队。证据链完整。

### 修复措施

采取紧急恢复和长期预防措施。

**修复操作**:

- 紧急措施：通过 `SELECT pg_terminate_backend(pid);` 终止了源头长事务的会话。观察线程池队列迅速下降，应用请求恢复。
- 长期措施：1. 与应用团队制定规范，禁止在业务库运行未设置超时和未分批的大事务。2. 在数据库层面，对特定业务用户设置 `idle_in_transaction_session_timeout` 参数。3. 加强监控，对长事务（`xact_duration > 10min`）和锁等待超时进行告警。
