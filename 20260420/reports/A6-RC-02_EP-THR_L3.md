# 长事务持锁阻塞导致线程池饱和与连接排队

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `A6-RC-02_EP-THR_L3` |
| 生成模式 | direct |
| 根因 | A6-RC-02 — 长事务未提交持续占用资源 |
| 表象入口 | OB-014 — 线程池队列积压 |
| 入口组 | EP-THR |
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
  - `thread_pool_worker` = `64`
  - `lock_timeout` = `1min`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| A6-RC-02 | RC | 长事务未提交持续占用资源 | root_cause |
| OB-013 | OB | 事务平均持续时间异常长 | intermediate |
| OB-010 | OB | 锁等待出现 | intermediate |
| OB-005 | OB | 语句长时间running无进展 | intermediate |
| OB-015 | OB | 活跃线程数达到配置上限 | intermediate |
| OB-014 | OB | 线程池队列积压 | surface |

### 因果边

- **A6-RC-02** → **OB-013**: 一个或多个事务长时间未提交（例如，应用BUG或人为忘记提交），导致这些事务在系统视图中持续显示为活动状态，显著拉高了事务平均持续时间。
- **OB-013** → **OB-010**: 长事务持有了某些行锁或表锁，后续对相同数据行的DML操作（如UPDATE/DELETE）或DDL操作（如ALTER TABLE）需要等待这些锁被释放，从而产生锁等待。
- **OB-010** → **OB-005**: 被阻塞的会话（pg_stat_activity.state='active'）在等待锁资源释放期间，其查询语句会一直显示为‘running’状态，但实际执行无进展。
- **OB-005** → **OB-015**: 大量被锁阻塞的会话（状态为active）持续占用着数据库工作线程（backend thread），导致活跃线程数达到max_connections或thread_pool_worker配置的上限。
- **OB-015** → **OB-014**: 当所有工作线程都被活跃会话（包括被阻塞的会话）占满后，新的连接请求无法立即分配到工作线程，只能进入线程池的等待队列，形成队列积压，表现为连接缓慢或被拒绝。

## 误导假设

### 假设 1: A6-RC-03 — 内核bug致进程卡在系统调用

- 支持该假设的 OB: OB-005, OB-015
- 排除证据: DBA使用strace -p <pid>检查了几个长时间running的会话对应的后端进程PID，发现进程并未卡在某个特定的系统调用（如read/write/poll），而是在正常地执行nanosleep系统调用（这是锁等待的典型表现）。同时，检查操作系统内核日志（/var/log/messages）未发现相关panic或Oops信息。这排除了内核bug导致进程hang死的可能性。

## 诊断过程

### 告警触发 [T+0m]

监控平台触发告警，显示应用连接数据库超时，连接池报告大量连接获取失败。DBA登录CN节点，尝试使用gsql连接时，发现连接建立缓慢，偶尔超时。

**观察到的现象**: OB-014

### 排查过程 [T+5m]

DBA首先检查集群状态和资源使用情况。
1. 使用cm_ctl query确认所有CN和DN节点在线，集群状态正常，排除集群级故障。
2. 使用top命令查看CN节点负载，CPU和内存使用率正常，但load average略高。
3. 通过gsql连接到数据库（成功连接后），查询线程池状态。

**观察到的现象**: OB-017, OB-018, OB-014, OB-015

**执行的命令**:

```sql
cm_ctl query -Cvid
```

```sql
top -n 1 -b
```

```sql
gsql -d postgres -c "SELECT * FROM dbe_perf.thread_wait_status WHERE node_name = 'cn_5001';"
```

```sql
gsql -d postgres -c "SELECT count(*), state FROM pg_stat_activity WHERE pid <> pg_backend_pid() GROUP BY state;"
```

**关键发现**: cm_ctl显示集群状态为Normal。top显示load average为8（CPU核数为4）。thread_wait_status视图显示大量会话状态为‘waiting in thread pool’。pg_stat_activity查询显示有超过60个会话状态为‘active’，远高于平时水平，且大量会话的state_change时间与query_start时间相差很大。

**考虑的假设**: A6-RC-05, A6-RC-03
**排除的假设**: A6-RC-05：线程池耗尽本身是现象，需要找到根本原因。

### 根因确认 [T+15m]

DBA深入分析活跃会话，寻找阻塞源头。
1. 查询锁等待关系。
2. 追溯阻塞链顶端的会话。
3. 分析该会话正在执行的操作。

**执行的命令**:

```sql
gsql -d postgres -c "SELECT w.query as waiting_query, w.pid as waiting_pid, b.query as blocking_query, b.pid as blocking_pid, b.xact_start as blocking_txn_start FROM pg_stat_activity w JOIN pg_locks l1 ON w.pid = l1.pid AND NOT l1.granted JOIN pg_locks l2 ON l1.relation = l2.relation AND l1.locktype = l2.locktype AND l2.granted JOIN pg_stat_activity b ON l2.pid = b.pid WHERE w.pid <> b.pid LIMIT 10;"
```

```sql
gsql -d postgres -c "SELECT pid, usename, application_name, client_addr, xact_start, query_start, state, query FROM pg_stat_activity WHERE pid = <blocking_pid>;"
```

**确认根因**: A6-RC-02
**证据**: 锁等待查询显示存在一个清晰的阻塞链，源头是一个PID为‘12345’的会话。该会话的xact_start（事务开始时间）显示为2小时前，但其query_start（当前语句开始时间）很近。其当前执行的语句是一个简单的SELECT，但事务却一直未提交。进一步与应用团队确认，该会话来自一个批处理应用，该应用在开启事务后执行了SELECT，但后续逻辑因异常未执行COMMIT或ROLLBACK，导致事务和其持有的锁（可能是快照或访问过的表的锁）一直未释放。这完全符合‘长事务未提交持续占用资源’的根因。

### 修复措施

1. 紧急措施：在业务低峰期，由DBA在数据库层面终止阻塞源头会话。
2. 根本解决：修复应用代码，确保事务边界清晰，在任何异常路径上都执行回滚。增加事务超时机制。
3. 优化：考虑调整lock_timeout参数，避免单个锁等待过久；加强监控，对长时间未完成的事务进行告警。

**修复操作**:

- gsql -d postgres -c "SELECT pg_terminate_backend(12345);"
- 与应用团队协作修复代码逻辑，添加事务回滚机制。
- 部署脚本定期监控长事务：SELECT pid, xact_start, now() - xact_start AS duration, query FROM pg_stat_activity WHERE state = 'active' AND pid <> pg_backend_pid() AND now() - xact_start > interval '10 minutes';
