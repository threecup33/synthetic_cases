# 并发转账业务死锁导致线程池队列积压

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `B3-RC-03_EP-THR_L1` |
| 生成模式 | direct |
| 根因 | B3-RC-03 — 锁获取顺序不一致致死锁 |
| 表象入口 | OB-014 — 线程池队列积压 |
| 入口组 | EP-THR |
| 复杂度等级 | L2 (score=3) |
| 链路深度 | 2 |
| 涉及 OB 数 | 2 |
| 误导假设数 | 0 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 分布式
- 节点数: 3
- 数据库版本: GaussDB 6.0
- 关键配置:
  - `thread_pool_attr` = `16, 1000`
  - `lock_timeout` = `1min`
  - `deadlock_timeout` = `1s`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| B3-RC-03 | RC | 锁获取顺序不一致致死锁 | root_cause |
| OB-011 | OB | 死锁日志出现 | intermediate |
| OB-014 | OB | 线程池队列积压 | surface |

### 因果边

- **B3-RC-03** → **OB-011**: 两个并发事务以相反顺序请求对同一组行加锁（例如，事务A先锁行R1再锁行R2，事务B先锁行R2再锁行R1），导致互相等待对方持有的锁，形成死锁。数据库检测到死锁后，会强制终止其中一个事务并记录死锁信息。
- **OB-011** → **OB-014**: 死锁检测与解除过程需要时间，在此期间，被死锁阻塞的事务持续占用线程池中的工作线程。同时，新到达的查询请求因线程池中无空闲线程而进入等待队列，导致队列积压。

## 诊断过程

### 告警触发 [T+0m]

监控系统告警显示，CN节点的线程池队列积压超过阈值，大量应用连接超时，业务出现间歇性卡顿。

**观察到的现象**: OB-014

### 排查过程 [T+5m]

登录问题CN节点，检查数据库状态。首先确认集群状态正常，排除集群级故障。然后检查当前活动会话和等待事件。

**观察到的现象**: OB-010, OB-011, OB-014

**执行的命令**:

```sql
gsql -d postgres -c "SELECT node_name, node_type, state FROM pgxc_node;"
```

```sql
gsql -d postgres -c "SELECT datname, usename, application_name, state, wait_event_type, wait_event, query FROM dbe_perf.session WHERE state != 'idle' ORDER BY state;"
```

```sql
gsql -d postgres -c "SELECT count(*) FROM dbe_perf.thread_wait_status WHERE wait_status = 'pending';"
```

```sql
tail -n 100 /gaussdb/data/db1/pg_log/postgresql-*.log | grep -i deadlock
```

**关键发现**: 1. 集群所有节点状态正常。2. `dbe_perf.session` 视图显示大量会话状态为 'active'，但 wait_event_type 为 'Lock'，等待关系锁。3. `dbe_perf.thread_wait_status` 显示大量线程状态为 'pending'，与告警相符。4. 数据库日志中频繁出现 'deadlock detected' 错误记录，涉及 `accounts` 表的行锁。

**考虑的假设**: B3-RC-01, B3-RC-02, B3-RC-03
**排除的假设**: B3-RC-01: 检查 `dbe_perf.transaction` 视图，未发现异常长事务。, B3-RC-02: 检查 `dbe_perf.locks` 视图，未发现 AccessExclusiveLock 等待。

### 根因确认 [T+15m]

分析死锁日志和业务逻辑，确认死锁根源。

**确认根因**: B3-RC-03
**证据**: 1. 死锁日志详细显示两个事务互相等待对方持有的 `accounts` 表行锁。事务A持有 `id=1` 的行锁，等待 `id=2` 的行锁；事务B持有 `id=2` 的行锁，等待 `id=1` 的行锁。2. 与开发人员确认，业务中存在一个高频的“批量转账”功能，其逻辑是遍历一个转账列表，对每笔转账执行 `UPDATE accounts SET balance = balance + :amount WHERE id = :from_id` 和 `UPDATE accounts SET balance = balance - :amount WHERE id = :to_id`。当两个并发请求处理的转账列表顺序恰好相反时（例如请求1处理 [账户1->账户2, 账户3->账户4]，请求2处理 [账户4->账户3, 账户2->账户1]），就会形成交叉的锁请求顺序，导致死锁。

### 修复措施

修复应用逻辑，消除死锁条件，并临时重启部分会话以清空线程池队列。

**修复操作**:

- 1. 紧急与开发团队沟通，要求立即修改“批量转账”功能，在应用层对需要更新的账户ID进行排序，确保所有事务都以相同的全局顺序（如按ID升序）获取行锁。
- 2. 执行 `SELECT pg_terminate_backend(pid) FROM dbe_perf.session WHERE wait_event_type = 'Lock' AND wait_event LIKE '%transactionid%' AND state = 'active';` 终止部分被死锁严重阻塞的会话，释放线程池资源。
- 3. 建议开发团队考虑使用 `SELECT ... FOR UPDATE` 在事务开始时一次性锁定所有相关行，或使用数据库的 ` advisory lock ` 功能进行应用层同步。
