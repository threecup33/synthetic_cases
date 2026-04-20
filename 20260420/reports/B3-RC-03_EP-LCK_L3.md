# 并发转账业务因锁顺序不一致触发死锁导致服务延迟

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `B3-RC-03_EP-LCK_L3` |
| 生成模式 | direct |
| 根因 | B3-RC-03 — 锁获取顺序不一致致死锁 |
| 表象入口 | OB-011 — 死锁日志出现 |
| 入口组 | EP-LCK |
| 复杂度等级 | L2 (score=7) |
| 链路深度 | 4 |
| 涉及 OB 数 | 5 |
| 误导假设数 | 1 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 主备
- 节点数: 2
- 数据库版本: openGauss 5.0.0
- 关键配置:
  - `deadlock_timeout` = `1s`
  - `max_connections` = `500`
  - `thread_pool_attr` = `'16,2,0'`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| B3-RC-03 | RC | 锁获取顺序不一致致死锁 | root_cause |
| OB-010 | OB | 锁等待出现 | intermediate |
| OB-005 | OB | 语句长时间running无进展 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | intermediate |
| OB-014 | OB | 线程池队列积压 | intermediate |
| OB-011 | OB | 死锁日志出现 | surface |

### 因果边

- **B3-RC-03** → **OB-010**: 两个并发事务以不同的顺序请求对相同两行数据的行级排他锁（FOR UPDATE），导致每个事务都持有一个锁并等待另一个锁，形成循环等待。
- **OB-010** → **OB-005**: 事务因等待对方持有的锁而进入阻塞状态，无法继续执行，在 pg_stat_activity 中显示为 `waiting` 状态且持续时间不断增长。
- **OB-005** → **OB-004**: 被死锁阻塞的事务无法完成，导致依赖这些事务返回结果的客户端请求超时或响应时间显著变长，整体业务接口延迟升高。
- **OB-004** → **OB-014**: 前端应用因查询未返回而不断重试或发起新请求，新连接持续建立并执行查询，这些新查询因等待锁或资源而排队，导致线程池队列长度增加。
- **OB-010** → **OB-011**: GaussDB 的死锁检测器（deadlock_timeout 后触发）检测到锁的循环等待依赖关系，主动终止其中一个事务并记录死锁详细信息到 pg_log 中。

## 误导假设

### 假设 1: B3-RC-01 — 长事务未及时提交持锁

- 支持该假设的 OB: OB-010, OB-005
- 排除证据: 通过 gsql 连接数据库，查询 `SELECT pid, usename, application_name, state, xact_start, query_start, query FROM dbe_perf.session_stat_activity WHERE state = 'active' AND waiting = 't';` 发现阻塞会话的 `xact_start` 时间并不长（均在几分钟内），且应用日志显示事务逻辑设计为短事务。同时，检查 `pg_stat_activity` 中未发现持有锁但长时间 idle in transaction 的会话，排除了长事务持锁导致阻塞的假设。

## 诊断过程

### 告警触发 [T+0m]

监控系统显示核心转账服务的平均响应时间从正常的50ms飙升至超过2秒，告警触发。同时，应用日志中开始出现 `ERROR:  deadlock detected` 的数据库报错信息。

**观察到的现象**: OB-004, OB-011

### 排查过程 [T+5m]

DBA 首先登录主库，检查当前活动会话和锁等待情况。

**观察到的现象**: OB-010, OB-005, OB-011

**执行的命令**:

```sql
gsql -d postgres -c "SELECT pid, usename, application_name, state, wait_event_type, wait_event, query FROM dbe_perf.session_stat_activity WHERE state NOT LIKE 'idle%' ORDER BY query_start;"
```

```sql
gsql -d postgres -c "SELECT w1.pid AS waiting_pid, w1.usename AS waiting_user, w1.query AS waiting_query, w2.pid AS blocking_pid, w2.usename AS blocking_user, w2.query AS blocking_query FROM dbe_perf.waiting_locks w1 JOIN dbe_perf.waiting_locks w2 ON w1.locktype = w2.locktype AND w1.database = w2.database AND w1.relation = w2.relation AND w1.page = w2.page AND w1.tuple = w2.tuple AND w1.virtualxid = w2.virtualxid AND w1.transactionid = w2.transactionid AND w1.classid = w2.classid AND w1.objid = w2.objid AND w1.objsubid = w2.objsubid WHERE NOT w1.granted AND w2.granted;"
```

```sql
tail -n 50 /gaussdb/data/pg_log/postgresql-*.log | grep -A 5 -B 2 "deadlock detected"
```

**关键发现**: 1. 发现多个活跃会话处于 `active` 且 `waiting` 状态，等待事件为 `Lock`。2. 锁等待查询显示存在循环等待：会话A等待会话B持有的行锁，会话B等待会话A持有的另一个行锁。3. 日志中确认了死锁信息，涉及两个更新 `accounts` 表的转账事务。事务1试图先锁用户1再锁用户2，事务2试图先锁用户2再锁用户1。

**考虑的假设**: B3-RC-01, B3-RC-03
**排除的假设**: B3-RC-01：检查后发现阻塞会话的事务开始时间都很短，并非长事务。

### 根因确认 [T+20m]

分析死锁日志和应用代码逻辑，确认根本原因。

**确认根因**: B3-RC-03
**证据**: 1. 死锁日志详细显示了两条 `UPDATE accounts SET balance = ... WHERE user_id = ...` 语句形成的锁等待环。2. 与开发人员核对代码，发现实现“双向转账”和“多笔收款合并”的两个后台服务，在处理涉及相同两个用户账户的场景时，由于业务逻辑不同，对 `user_id` 的更新排序策略不一致：服务A总是按 `user_id` 升序处理，服务B总是按交易时间关联的 `user_id` 顺序处理。当高并发时，两者以相反顺序请求行锁，触发了经典的双线程死锁条件。

### 修复措施

修复锁获取顺序，消除死锁条件，并临时缓解影响。

**修复操作**:

- 紧急方案：通知应用侧暂时降低相关服务的并发度。
- 根本方案：推动应用开发修改代码，对于 `accounts` 表的行锁获取，统一约定按照 `user_id` 升序的固定顺序进行。例如，在业务逻辑层先对需要更新的 `user_id` 列表进行排序。
- 验证：修改发布后，在测试环境进行高并发压测，使用 `pg_stat_activity` 和死锁日志监控，确认未再出现同类死锁。
