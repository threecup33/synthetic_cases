# 长事务持锁引发连锁反应，导致系统CPU持续高负载

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `B3-RC-01_EP-CPU_L2` |
| 生成模式 | direct |
| 根因 | B3-RC-01 — 长事务未及时提交持锁 |
| 表象入口 | OB-016 — CPU使用率持续超过90% |
| 入口组 | EP-CPU |
| 复杂度等级 | L2 (score=4) |
| 链路深度 | 3 |
| 涉及 OB 数 | 3 |
| 误导假设数 | 0 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 主备
- 节点数: 2
- 数据库版本: openGauss 5.0.0
- 关键配置:
  - `max_connections` = `1000`
  - `lockwait_timeout` = `20min`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| B3-RC-01 | RC | 长事务未及时提交持锁 | root_cause |
| OB-010 | OB | 锁等待出现 | intermediate |
| OB-005 | OB | 语句长时间running无进展 | intermediate |
| OB-016 | OB | CPU使用率持续超过90% | surface |

### 因果边

- **B3-RC-01** → **OB-010**: 一个长时间运行的事务（例如，一个未提交的批量数据修改操作）持有对关键业务表的排他锁（ExclusiveLock）。后续到达的并发查询（如SELECT或UPDATE）需要获取共享锁（AccessShareLock）或行锁，但被该长事务阻塞，在pg_stat_activity中形成锁等待队列。
- **OB-010** → **OB-005**: 被阻塞的会话在等待锁资源释放期间，其查询状态持续显示为‘active’且‘wait_event_type’为‘Lock’。由于锁持有者（长事务）未提交，这些被阻塞的查询无法获得执行所需的锁，因此长时间处于‘running’状态但无实际进展，查询响应时间急剧升高。
- **OB-005** → **OB-016**: 大量并发查询被阻塞并长时间占用数据库连接和线程资源。应用端因未收到响应而不断重试或发起新的连接/查询，导致活跃会话数激增。数据库需要持续调度和管理这些大量处于等待或活跃状态的会话/线程，上下文切换和进程管理开销巨大，最终表现为系统级CPU使用率持续超过90%。

## 诊断过程

### 告警触发 [T+0m]

监控平台触发CPU使用率告警，显示数据库主节点CPU使用率持续在95%以上，持续时间超过10分钟。通过操作系统命令top观察，占用CPU的主要是多个gaussdb进程。

**观察到的现象**: OB-016

### 排查过程 [T+5m]

DBA首先登录数据库，检查当前活跃会话和慢查询，试图定位消耗CPU的SQL。

**观察到的现象**: OB-005, OB-010

**执行的命令**:

```sql
gsql -d postgres -c "SELECT pid, query_start, state, query, wait_event_type, wait_event FROM pg_stat_activity WHERE state != 'idle' ORDER BY query_start;"
```

```sql
gsql -d postgres -c "SELECT count(*) FROM pg_stat_activity WHERE state = 'active';"
```

**关键发现**: 发现pg_stat_activity中有超过200个活跃会话（state='active'），其中大量会话的查询语句是简单的业务SELECT，但已运行数分钟未返回。这些会话的wait_event_type均为'Lock'。同时，发现一个运行时间超过30分钟的事务，其查询是一个复杂的UPDATE ... WHERE ... 语句。

**考虑的假设**: C1-RC-02, B1-RC-10
**排除的假设**: C1-RC-02 (高并发短查询CPU争抢)：虽然并发高，但观察到的会话大多在等待，而非处于‘running’并消耗CPU的执行状态，与典型CPU争抢场景不符。, B1-RC-10 (连接数过高致资源争抢)：连接数确实高，但根本原因是大量连接被阻塞在锁等待上，而非纯粹的连接数超过处理能力。

### 根因确认 [T+15m]

进一步分析锁等待链，确认阻塞源头。

**确认根因**: B3-RC-01
**证据**: 执行查询 `SELECT pg_blocking_pids(pid), pid, query FROM pg_stat_activity WHERE wait_event_type = 'Lock';` 发现，几乎所有被阻塞的会话都在等待同一个PID（即那个运行了30分钟的UPDATE事务）。进一步检查该长事务的详细信息（使用 `SELECT * FROM pg_stat_activity WHERE pid = <blocking_pid>;`），确认其处于‘idle in transaction’状态，且开始时间很早。该事务持有了目标表的排他锁，但一直未提交，导致后续所有需要访问该表的操作全部被阻塞。

### 修复措施

定位到问题事务后，采取紧急措施恢复业务，并制定预防策略。

**修复操作**:

- 1. 尝试联系应用负责人，确认该长事务是否可以强制结束。在获得授权后，使用 `SELECT pg_terminate_backend(<blocking_pid>);` 终止该阻塞事务。
- 2. 事务终止后，观察到被阻塞的会话迅速获得锁并开始执行，系统CPU使用率在几分钟内回落至正常水平（~30%）。
- 3. 事后分析：审查应用代码，发现该UPDATE操作在一个未设置超时的事务中执行，且业务逻辑复杂。建议修改：a) 为批量操作设置合理的语句超时（statement_timeout）。b) 将大事务拆分为小批次提交。c) 在非高峰时段执行此类维护性操作。
