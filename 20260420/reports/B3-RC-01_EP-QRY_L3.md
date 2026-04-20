# 长事务持锁导致核心业务查询大面积超时

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `B3-RC-01_EP-QRY_L3` |
| 生成模式 | direct |
| 根因 | B3-RC-01 — 长事务未及时提交持锁 |
| 表象入口 | OB-004 — 查询响应时间异常升高 |
| 入口组 | EP-QRY |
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
  - `lock_timeout` = `0`
  - `session_timeout` = `10min`
  - `max_connections` = `1000`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| B3-RC-01 | RC | 长事务未及时提交持锁 | root_cause |
| OB-013 | OB | 事务平均持续时间异常长 | intermediate |
| OB-010 | OB | 锁等待出现 | intermediate |
| OB-012 | OB | 锁等待时间超过lock_timeout | intermediate |
| OB-005 | OB | 语句长时间running无进展 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | surface |

### 因果边

- **B3-RC-01** → **OB-013**: 一个批处理任务中的事务由于逻辑错误或外部依赖，长时间未执行COMMIT或ROLLBACK，导致该事务在系统中持续活跃。
- **OB-013** → **OB-010**: 该长事务持有了对核心业务表（如`orders`）的AccessExclusiveLock（例如执行了`ALTER TABLE`或长时间持有`SELECT FOR UPDATE`），阻塞了后续需要访问该表的DML操作（如`INSERT`, `UPDATE`, `SELECT`）。
- **OB-010** → **OB-012**: 被阻塞的DML操作在等待锁释放时，其等待时间超过了数据库会话或语句级别设置的`lock_timeout`参数（例如默认的0，即无限等待，或设置为30秒）。
- **OB-012** → **OB-005**: 由于锁等待超时，这些被阻塞的查询在`pg_stat_activity`视图中持续显示为`active`状态，但实际执行时间（`query_start`）已远超其正常执行时间，表现为长时间running但无任何进展。
- **OB-005** → **OB-004**: 大量前端应用发起的查询因等待锁而挂起，无法返回结果，导致应用端监控到的查询平均响应时间（P99）从毫秒级飙升至数十秒甚至分钟级，触发应用超时告警和用户投诉。

## 误导假设

### 假设 1: B3-RC-02 — DDL操作与DML争AccessExclusiveLock

- 支持该假设的 OB: OB-010, OB-012
- 排除证据: 通过查询`dbe_perf.wait_events`和`pg_stat_activity`，发现阻塞链的源头是一个`SELECT ... FOR UPDATE`语句，而非`ALTER TABLE`、`CREATE INDEX`等DDL操作。同时检查`pg_stat_user_tables`，在问题时间段内没有`n_tup_upd`, `n_tup_del`等DDL相关统计信息的突增。排除了DDL操作导致锁争抢的假设。

## 诊断过程

### 告警触发 [T+0m]

DBA收到应用监控告警，显示核心订单查询接口的P99响应时间从平时的50ms突增至超过30秒，大量用户请求超时。登录数据库主节点，通过`gsql`执行简单查询也感觉明显卡顿。

**观察到的现象**: OB-004

### 排查过程 [T+5m]

首先检查数据库负载和活动会话。

**观察到的现象**: OB-005, OB-010

**执行的命令**:

```sql
gsql -d postgres -c "SELECT pid, usename, application_name, state, query_start, now()-query_start as duration, query FROM pg_stat_activity WHERE state='active' AND backend_type='client backend' ORDER BY duration DESC LIMIT 20;"
```

**关键发现**: 发现大量`state`为`active`的会话，其`duration`已超过5分钟，但查询是简单的`SELECT * FROM orders WHERE user_id=?`。这些会话的`wait_event`字段显示为`Lock`。

**考虑的假设**: B3-RC-01, B3-RC-02

### 排查过程 [T+10m]

深入分析锁等待链，排查是何种锁以及谁持有了锁。

**观察到的现象**: OB-012, OB-013

**执行的命令**:

```sql
gsql -d postgres -c "SELECT w1.pid as waiting_pid, w1.usename as waiting_user, w1.query as waiting_query, w2.pid as blocking_pid, w2.usename as blocking_user, w2.query as blocking_query, w2.query_start as blocking_start, now()-w2.query_start as blocking_duration FROM dbe_perf.wait_events w1 JOIN pg_locks l1 ON w1.pid = l1.pid AND NOT l1.granted JOIN pg_locks l2 ON l1.relation = l2.relation AND l2.granted AND l1.locktype = l2.locktype JOIN dbe_perf.wait_events w2 ON l2.pid = w2.pid WHERE w1.wait_event = 'Lock' LIMIT 5;"
```

```sql
gsql -d postgres -c "SELECT relname, locktype, mode, granted, pid, pg_blocking_pids(pid) FROM pg_locks l JOIN pg_class c ON l.relation = c.oid WHERE relname = 'orders';"
```

**关键发现**: 锁等待链清晰显示，所有等待`orders`表的会话都在等待PID为`8848`的会话。该会话持有一个`AccessExclusiveLock`，其执行的查询是`SELECT * FROM orders FOR UPDATE`（作为某个批处理事务的一部分），且该查询已运行了超过8小时（`blocking_duration`）。检查`lock_timeout`参数为0（无限等待）。

**考虑的假设**: B3-RC-02
**排除的假设**: B3-RC-02 (通过`blocking_query`字段确认是`SELECT FOR UPDATE`，而非DDL语句，且无近期DDL记录)

### 根因确认 [T+15m]

定位到阻塞源并分析其上下文。

**执行的命令**:

```sql
gsql -d postgres -c "SELECT xact_start, now()-xact_start as xact_duration, * FROM pg_stat_activity WHERE pid = 8848;"
```

```sql
gsql -d postgres -c "SELECT pg_terminate_backend(8848);"
```

**确认根因**: B3-RC-01
**证据**: PID 8848的会话`xact_start`时间与`query_start`时间一致，均为8小时前，表明这是一个开启了事务但从未提交的长事务。该事务在开始时对`orders`表执行了`SELECT ... FOR UPDATE`并一直持有锁。应用日志确认，这是一个夜间批处理任务，因调用外部API失败且代码中未设置事务超时和回滚机制，导致事务一直挂起。终止该会话后，锁等待链立即消失，业务查询响应时间恢复正常。

### 修复措施

实施短期和长期修复措施。

**修复操作**:

- 1. 紧急操作：使用`pg_terminate_backend(8848)`终止阻塞源头长事务。
- 2. 参数优化：在业务库级别设置`idle_in_transaction_session_timeout = '10min'`，自动清理空闲长事务。
- 3. 应用改造：审查批处理任务代码，增加事务超时设置、完善的异常处理与回滚逻辑。
- 4. 监控增强：将`pg_stat_activity`中`xact_duration`超过5分钟的事务纳入监控告警。
