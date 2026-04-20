# 长事务持锁引发连锁阻塞，最终导致线程池队列积压

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `A6-RC-02_EP-THR_L4` |
| 生成模式 | direct |
| 根因 | A6-RC-02 — 长事务未提交持续占用资源 |
| 表象入口 | OB-014 — 线程池队列积压 |
| 入口组 | EP-THR |
| 复杂度等级 | L3 (score=11) |
| 链路深度 | 5 |
| 涉及 OB 数 | 7 |
| 误导假设数 | 2 |
| 根因汇聚数 | 2 |

## 环境信息

- 集群类型: 分布式
- 节点数: 3
- 数据库版本: GaussDB 6.0
- 关键配置:
  - `thread_pool_worker_threads` = `64`
  - `max_connections` = `1000`
  - `lock_timeout` = `1min`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| A6-RC-02 | RC | 长事务未提交持续占用资源 | root_cause |
| B3-RC-01 | RC | 长事务未及时提交持锁 | root_cause |
| OB-013 | OB | 事务平均持续时间异常长 | intermediate |
| OB-010 | OB | 锁等待出现 | intermediate |
| OB-005 | OB | 语句长时间running无进展 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | intermediate |
| OB-015 | OB | 活跃线程数达到配置上限 | intermediate |
| OB-018 | OB | pg_stat_activity显示大量active查询 | intermediate |
| OB-014 | OB | 线程池队列积压 | surface |

### 因果边

- **A6-RC-02** → **OB-013**: 应用层长事务（如未提交的BEGIN...SELECT）长时间持有连接和快照，导致事务平均持续时间统计指标异常升高。
- **B3-RC-01** → **OB-010**: 长事务持有了关键表的AccessExclusiveLock（例如未提交的ALTER TABLE），阻塞了后续所有需要访问该表的DML操作，导致锁等待链形成。
- **OB-010** → **OB-005**: 被阻塞的DML语句在等待锁释放期间，状态保持为‘active’但无实际进展，表现为长时间running。
- **OB-005** → **OB-004**: 大量被阻塞的查询无法完成，整体应用端感知的查询响应时间（P99）显著升高。
- **OB-013** → **OB-018**: 长事务本身及其引发的锁等待，导致pg_stat_activity视图中长时间处于‘active’状态的会话数量激增。
- **OB-018** → **OB-015**: 每个‘active’状态的会话都占用一个线程池工作线程。大量活跃会话持续占用线程，使得活跃线程数达到thread_pool_worker_threads配置的上限。
- **OB-015** → **OB-014**: 当所有工作线程都被占用且无空闲线程时，新的连接请求无法立即获得处理线程，只能在队列中等待，形成线程池队列积压。

## 误导假设

### 假设 1: A6-RC-03 — 内核bug致进程卡在系统调用

- 支持该假设的 OB: OB-005, OB-004
- 排除证据: 使用strace -p <pid> 跟踪几个长时间running的会话后端进程，发现其并未卡在某个特定的系统调用（如read/write/poll），而是在频繁执行futex系统调用（锁等待的典型表现），且进程状态为‘S’（可中断睡眠），而非‘D’（不可中断睡眠，通常与I/O或内核bug相关）。同时，检查系统日志（/var/log/messages）未发现与GaussDB相关的内核Oops或panic信息。

### 假设 2: A6-RC-04 — 进程等待I/O响应无超时机制

- 支持该假设的 OB: OB-005, OB-004
- 排除证据: 检查系统级I/O监控（iostat -x 1），发现磁盘utilization和await均在正常范围内，未出现持续高I/O等待。查询dbe_perf.session_stat视图，观察相关后端进程的物理读（physical_reads）在锁等待期间并未显著增长，说明进程并非在等待慢I/O。结合pg_stat_activity中的wait_event_type和wait_event字段，显示大量会话在等待‘Lock’类型事件，而非‘IO’或‘LWLock’事件。

## 诊断过程

### 告警触发 [T+0m]

监控平台触发告警：业务应用大量连接超时，连接池报告获取连接等待时间超过30秒。同时，GaussDB集群监控显示CN节点的线程池队列长度持续超过100。

**观察到的现象**: OB-014

### 排查过程 [T+5m]

登录问题CN节点，首先检查线程池状态和活跃会话。

**观察到的现象**: OB-015, OB-018, OB-013, OB-010, OB-005

**执行的命令**:

```sql
gsql -p 25308 -d postgres -c "SELECT * FROM dbe_perf.threadpool_status;"
```

```sql
gsql -p 25308 -d postgres -c "SELECT count(*), state FROM pg_stat_activity WHERE pid <> pg_backend_pid() GROUP BY state;"
```

```sql
gsql -p 25308 -d postgres -c "SELECT now() - xact_start AS xact_duration, now() - query_start AS query_duration, pid, state, query, wait_event_type, wait_event FROM pg_stat_activity WHERE state = 'active' AND pid <> pg_backend_pid() ORDER BY xact_duration DESC LIMIT 10;"
```

**关键发现**: 1. threadpool_status显示worker线程全忙，队列积压。2. pg_stat_activity中有超过60个会话状态为‘active’。3. 发现两个关键会话：会话A（pid=1001）事务已开启超过2小时，执行了一条SELECT后未提交，当前状态‘idle in transaction’。会话B（pid=1002）事务开启1.5小时，执行了ALTER TABLE t1 ADD COLUMN new_col INT，状态为‘active’，wait_event_type为‘Lock’。大量其他会话的wait_event_type也为‘Lock’，且被阻塞的锁模式与表t1相关。

**考虑的假设**: A6-RC-03, A6-RC-04, B3-RC-01
**排除的假设**: A6-RC-03（通过strace和系统日志排除内核卡死）, A6-RC-04（通过I/O监控和wait_event排除I/O等待）

### 根因确认 [T+25m]

深入分析锁依赖关系和事务源头。

**确认根因**: A6-RC-02, B3-RC-01
**证据**: 1. 使用gsql查询锁依赖：`SELECT w.pid AS waiting_pid, w.query AS waiting_query, b.pid AS blocking_pid, b.query AS blocking_query, b.xact_start AS blocking_xact_start FROM dbe_perf.waiting_locks w JOIN dbe_perf.locks b ON w.locktag = b.locktag AND w.locktype = b.locktype WHERE b.granted = true AND w.granted = false;` 结果显示一个清晰的锁等待链，源头是pid=1002（ALTER TABLE持有AccessExclusiveLock），而pid=1002又在等待pid=1001。2. 进一步查询发现，pid=1001（长SELECT事务）持有了表t1上的AccessShareLock。虽然AccessShareLock与AccessExclusiveLock不直接冲突，但ALTER TABLE需要等待所有现有事务结束以确保元数据变更安全。因此，pid=1002的DDL被pid=1001的长事务阻塞。3. 所有后续需要修改或访问表t1（甚至需要获取表级意向锁）的DML都被pid=1002的DDL阻塞。最终确认根因：应用层长事务（A6-RC-02）未提交，间接导致DDL长事务持锁（B3-RC-01），两者叠加引发大规模阻塞。

### 修复措施

采取紧急措施恢复业务，并制定长期预防策略。

**修复操作**:

- 1. 紧急操作：通过`SELECT pg_terminate_backend(1001);`和`SELECT pg_terminate_backend(1002);`终止两个源头长事务。阻塞链立即解除，线程池队列快速消化。
- 2. 优化配置：调整`idle_in_transaction_session_timeout`参数为10分钟，自动清理空闲长事务。
- 3. 应用整改：推动业务方修改代码逻辑，避免在事务中执行长时间查询或交互后不提交/回滚。增加对DDL操作的时间窗口限制和前置检查。
- 4. 监控增强：在监控平台增加对长事务（xact_start超过5分钟）和长等待锁（wait_event_type='Lock'且持续时间超过lock_timeout）的实时告警。
