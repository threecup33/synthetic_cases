# 长事务阻塞并发致线程池饱和与CPU告警

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `A6-RC-02_EP-CPU_L3` |
| 生成模式 | direct |
| 根因 | A6-RC-02 — 长事务未提交持续占用资源 |
| 表象入口 | OB-016 — CPU使用率持续超过90% |
| 入口组 | EP-CPU |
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
  - `max_connections` = `1000`
  - `thread_pool_attr` = `'16,64'`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| A6-RC-02 | RC | 长事务未提交持续占用资源 | root_cause |
| OB-013 | OB | 事务平均持续时间异常长 | intermediate |
| OB-010 | OB | 锁等待出现 | intermediate |
| OB-014 | OB | 线程池队列积压 | intermediate |
| OB-015 | OB | 活跃线程数达到配置上限 | intermediate |
| OB-016 | OB | CPU使用率持续超过90% | surface |

### 因果边

- **A6-RC-02** → **OB-013**: 一个应用事务由于业务逻辑或程序bug，长时间未提交或回滚，导致其生命周期远超正常范围，在pg_stat_activity中表现为长事务。
- **OB-013** → **OB-010**: 长事务持有的锁（如表锁、行锁）长时间不释放，阻塞了后续需要访问相同数据对象的并发事务，导致这些事务进入锁等待状态。
- **OB-010** → **OB-014**: 大量事务因锁等待而无法快速完成，持续占用数据库连接和线程池中的工作线程。新到达的查询请求因线程池中无空闲线程可用，只能在队列中等待，形成积压。
- **OB-014** → **OB-015**: 线程池队列中的请求持续得不到处理，而持有锁的长事务及其阻塞链上的事务又持续占用线程，导致活跃工作线程数长时间维持在配置的最大值，无法释放。
- **OB-015** → **OB-016**: 所有活跃线程都在处理被阻塞或正在等待的查询（例如，不断重试获取锁、执行被阻塞的查询逻辑），导致CPU被这些高负载的数据库进程持续占用，使用率居高不下。

## 误导假设

### 假设 1: A6-RC-03 — 内核bug致进程卡在系统调用

- 支持该假设的 OB: OB-016, OB-015
- 排除证据: 使用 `strace -p <pid>` 检查几个高CPU占用进程的系统调用，未发现进程卡在某个特定系统调用（如futex、poll、read）上。同时，`top -H` 显示这些进程下的线程状态为 `R` (running) 或 `S` (sleeping)，而非 `D` (uninterruptible sleep)，排除了内核级阻塞导致进程Hang的假设。

## 诊断过程

### 告警触发 [T+0m]

监控平台触发告警，显示数据库集群中一个CN节点的CPU使用率持续超过95%，持续时间超过10分钟。告警级别为严重。

**观察到的现象**: OB-016

### 排查过程 [T+5m]

DBA登录告警CN节点，首先使用操作系统命令确认CPU负载。随后连接数据库，检查当前活动会话和线程池状态。

**观察到的现象**: OB-018, OB-014, OB-015, OB-013, OB-010

**执行的命令**:

```sql
top -c
```

```sql
gsql -d postgres -c "SELECT count(*), state FROM dbe_perf.session group by state;"
```

```sql
gsql -d postgres -c "SELECT * FROM dbe_perf.thread_wait_status WHERE node_name = 'cn_001';"
```

```sql
gsql -d postgres -c "SELECT pid, query_start, state, query, xact_start, now()-xact_start as xact_duration FROM pg_stat_activity WHERE state != 'idle' ORDER BY xact_duration DESC LIMIT 10;"
```

**关键发现**: 1. `top` 显示多个 `gaussdb` 进程CPU占用高。2. `dbe_perf.session` 显示大量会话状态为 `active`。3. `dbe_perf.thread_wait_status` 显示线程池活跃线程数已达64（配置上限），且等待队列中有请求积压。4. `pg_stat_activity` 发现一个事务已持续运行超过2小时，其 `xact_start` 时间很早，且该事务的查询是一个简单的 `SELECT * FROM large_table WHERE id=1 FOR UPDATE;`，但后续未提交。同时观察到多个其他会话的 `wait_event_type` 为 `Lock`，`wait_event` 为 `transactionid` 或 `tuple`，且 `query` 涉及对 `large_table` 的更新。

**考虑的假设**: A6-RC-03, A6-RC-02, B4-RC-02
**排除的假设**: A6-RC-03: 通过strace检查高CPU进程，未发现卡在特定系统调用。进程状态为R/S，非D状态。

### 根因确认 [T+25m]

结合排查信息，确认根因为一个被遗忘的长事务。该事务持有 `large_table` 中某行的排他锁（`FOR UPDATE`）但未提交，导致所有后续试图更新该行或在该表上获取更强锁的DML操作被阻塞。被阻塞的事务占满了线程池的工作线程，新请求在队列中堆积。所有活跃线程都在处理这些被阻塞或等待的查询逻辑（包括应用可能的重试机制），导致CPU持续高负载。

**确认根因**: A6-RC-02
**证据**: 1. `pg_stat_activity` 中存在事务持续时间（`now()-xact_start`）超过2小时的会话（PID: 8848）。2. 该会话的SQL为 `SELECT ... FOR UPDATE`。3. 大量其他会话的 `wait_event_type` 为 `Lock`，且 `pg_blocking_pids(pid)` 函数指向PID 8848，形成清晰的锁等待链。4. 杀死PID 8848后，锁等待链迅速解除，线程池队列清空，CPU使用率在1分钟内回落至正常水平（<20%）。

### 修复措施

1. 紧急处理：在业务低峰期，使用 `SELECT pg_terminate_backend(8848);` 强制终止阻塞源头长事务。2. 预防措施：a) 在数据库中设置 `idle_in_transaction_session_timeout = '10min'`，自动终止空闲事务。b) 优化应用代码，确保事务边界清晰，避免在事务中执行长时间的业务逻辑或等待用户输入。c) 加强监控，对 `pg_stat_activity` 中事务持续时间超过阈值的会话进行告警。

**修复操作**:

- 使用gsql执行 pg_terminate_backend(8848)
- 修改postgresql.conf，设置 idle_in_transaction_session_timeout = '10min' 并重启生效
- 部署脚本定期检查并告警长事务
