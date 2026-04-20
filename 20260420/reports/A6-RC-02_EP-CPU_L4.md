# 长事务持锁引发连锁反应，导致集群CPU持续高负载

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `A6-RC-02_EP-CPU_L4` |
| 生成模式 | direct |
| 根因 | A6-RC-02 — 长事务未提交持续占用资源 |
| 表象入口 | OB-016 — CPU使用率持续超过90% |
| 入口组 | EP-CPU |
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
  - `max_thread_pool_size` = `1024`
  - `lock_timeout` = `1min`
  - `statement_timeout` = `0`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| A6-RC-02 | RC | 长事务未提交持续占用资源 | root_cause |
| B3-RC-01 | RC | 长事务未及时提交持锁 | root_cause |
| OB-013 | OB | 事务平均持续时间异常长 | intermediate |
| OB-010 | OB | 锁等待出现 | intermediate |
| OB-005 | OB | 语句长时间running无进展 | intermediate |
| OB-014 | OB | 线程池队列积压 | intermediate |
| OB-015 | OB | 活跃线程数达到配置上限 | intermediate |
| OB-018 | OB | pg_stat_activity显示大量active查询 | intermediate |
| OB-016 | OB | CPU使用率持续超过90% | surface |

### 因果边

- **A6-RC-02** → **OB-013**: 应用层事务逻辑缺陷或连接池配置不当，导致事务开启后长时间未提交，持续占用数据库连接和会话资源，使得事务平均持续时间统计指标异常升高。
- **B3-RC-01** → **OB-010**: 长事务持有了关键表的行锁或表锁，后续对该表的DML操作（如UPDATE/DELETE）需要等待这些锁释放，导致锁等待队列形成。
- **OB-013** → **OB-010**: 长事务持续时间长，增大了其与并发事务发生锁冲突的时间窗口和概率，导致锁等待现象频繁出现。
- **OB-010** → **OB-005**: 被阻塞的DML语句因等待锁资源而无法继续执行，在pg_stat_activity中呈现长时间running状态且无进度更新。
- **OB-005** → **OB-014**: 大量被锁阻塞的查询长时间占用数据库工作线程（worker threads），导致新的客户端连接请求无法立即获得工作线程，在线程池队列中积压。
- **OB-014** → **OB-015**: 线程池队列积压，意味着所有配置的工作线程都已被占用且仍有请求在排队，因此活跃线程数指标达到配置上限（max_thread_pool_size）。
- **OB-015** → **OB-018**: 活跃线程数达到上限，每个线程都在处理一个查询会话，导致pg_stat_activity视图中显示大量状态为‘active’的查询。
- **OB-018** → **OB-016**: 大量并发的‘active’查询（尽管部分在等待锁）持续消耗CPU资源进行计算（如解析、优化、部分执行），导致整个数据库节点的CPU使用率持续超过90%。

## 误导假设

### 假设 1: A6-RC-03 — 内核bug致进程卡在系统调用

- 支持该假设的 OB: OB-005, OB-047
- 排除证据: DBA使用strace -p <pid> 跟踪了几个长时间running的backend进程PID，发现它们并未卡在某个特定的系统调用上，而是周期性（约每秒一次）地执行futex或poll系统调用，这是等待锁或latch的典型模式，而非内核bug导致的永久挂起。同时，检查系统日志（/var/log/messages）未发现内核oops或相关bug报告。

### 假设 2: A6-RC-04 — 进程等待I/O响应无超时机制

- 支持该假设的 OB: OB-005, OB-031
- 排除证据: 通过查询dbe_perf.session_iostat视图，发现这些卡住会话的物理读I/O次数和耗时并不高。同时，使用iostat -x 1观察系统级磁盘I/O，发现await和utilization指标正常，未出现存储响应延迟突增。排除了因存储I/O无响应导致进程Hang的可能性。

## 诊断过程

### 告警触发 [T+0m]

监控平台触发CPU使用率告警，显示集群中一个DN（Data Node）节点的CPU使用率持续超过95%，持续时间超过10分钟。

**观察到的现象**: OB-016

### 排查过程 [T+5m]

DBA登录问题DN节点，首先使用top命令确认是gaussdb进程导致CPU高。随后通过gsql连接该DN，检查当前活动会话。

**观察到的现象**: OB-018, OB-005, OB-010

**执行的命令**:

```sql
gsql -p 40000 -d postgres -c "SELECT pid, query_start, state, query, wait_event_type, wait_event FROM dbe_perf.session_stat_activity WHERE state='active' ORDER BY query_start LIMIT 20;"
```

**关键发现**: 发现大量状态为‘active’的查询，其query_start时间很早，且很多查询的wait_event_type为‘Lock’。同时，通过gsql执行 `\l+` 时响应缓慢。

**考虑的假设**: A6-RC-03, A6-RC-04
**排除的假设**: A6-RC-03 (通过strace未发现卡在特定系统调用), A6-RC-04 (通过iostat和session_iostat排除I/O问题)

### 根因确认 [T+25m]

深入分析锁等待和长事务。首先查询锁等待链，发现源头是几个非常早开始的事务。然后检查长时间运行的事务。

**执行的命令**:

```sql
gsql -p 40000 -d postgres -c "SELECT locktype, database, relation::regclass, pid, mode, granted FROM dbe_perf.locks WHERE NOT granted ORDER BY pid;"
```

```sql
gsql -p 40000 -d postgres -c "SELECT pid, xact_start, now() - xact_start AS duration, query FROM dbe_perf.session_stat_activity WHERE state IN ('idle in transaction', 'active') AND now() - xact_start > interval '10 minutes' ORDER BY duration DESC;"
```

```sql
gsql -p 40000 -d postgres -c "SELECT COUNT(*) FROM dbe_perf.thread_wait_status WHERE wait_status = 'waiting in thread pool queue';"
```

```sql
gsql -p 40000 -d postgres -c "SHOW max_thread_pool_size;"
```

**确认根因**: A6-RC-02, B3-RC-01
**证据**: 1. 发现3个始于30分钟前的事务（状态为‘idle in transaction’），它们持有了某个核心业务表的AccessShareLock。2. 后续大量UPDATE语句在等待这些事务释放锁，形成长长的锁等待链。3. 线程池队列查询显示有超过200个请求在排队，且活跃线程数已达到max_thread_pool_size(1024)上限。4. 大量被阻塞的活跃查询持续进行重试或保持执行计划状态，消耗了大量CPU周期。根因是应用未提交的长事务(A6-RC-02)持有了锁(B3-RC-01)，引发连锁阻塞。

### 修复措施

首先终止阻塞源头——长事务，然后优化应用代码和配置。

**修复操作**:

- 使用 `SELECT pg_terminate_backend(pid);` 终止了3个‘idle in transaction’的长事务会话。
- 立即观察到锁等待链消失，线程池队列清空，CPU使用率在2分钟内降至正常水平（~20%）。
- 与开发团队沟通，修复应用逻辑，确保事务及时提交。
- 建议在连接池配置中增加‘idle_in_transaction_session_timeout’参数设置，并考虑对特定业务表使用更细粒度的锁或优化事务范围。
