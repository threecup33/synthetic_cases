# 未提交长事务阻塞更新导致线程池积压

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `B2-RC-01_EP-THR_L2` |
| 生成模式 | direct |
| 根因 | B2-RC-01 — 等待行锁被其他事务阻塞 |
| 表象入口 | OB-014 — 线程池队列积压 |
| 入口组 | EP-THR |
| 复杂度等级 | L2 (score=5) |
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
  - `thread_pool_attr` = `'16,2,64'`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| B2-RC-01 | RC | 等待行锁被其他事务阻塞 | root_cause |
| OB-010 | OB | 锁等待出现 | intermediate |
| OB-005 | OB | 语句长时间running无进展 | intermediate |
| OB-014 | OB | 线程池队列积压 | surface |

### 因果边

- **B2-RC-01** → **OB-010**: 一个长事务（如未提交的UPDATE）持有目标表的行锁（ROW EXCLUSIVE LOCK），后续对该行进行更新或删除的并发事务因无法获取锁而进入等待状态，在pg_stat_activity中表现为wait_event_type='Lock'，wait_event='transactionid'。
- **OB-010** → **OB-005**: 由于锁等待没有超时（或lock_timeout设置较大），被阻塞的事务会话会长时间处于‘active’状态，但其查询执行时间（query_start）远早于当前时间，且查询进度无任何进展，在dbe_perf.session_stat_activity中表现为state='active'但长时间无状态变化。
- **OB-005** → **OB-014**: 大量活跃会话因锁等待而长时间占用数据库工作线程（backend process），导致线程池中可用线程被耗尽。新的客户端连接请求无法立即分配到工作线程，只能在连接池或操作系统层面排队等待，表现为连接建立延迟或告警。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发告警，显示数据库连接池队列积压，大量应用连接请求超时。通过gsql连接数据库时也感到明显延迟。

**观察到的现象**: OB-014

### 排查过程 [T+5m]

登录主库，首先检查数据库整体状态和活跃会话。

**观察到的现象**: OB-005, OB-010

**执行的命令**:

```sql
gsql -d postgres -c "SELECT count(*), state FROM dbe_perf.session_stat_activity WHERE pid != pg_backend_pid() GROUP BY state;"
```

```sql
gsql -d postgres -c "SELECT datname, usename, application_name, state, query_start, now()-query_start as duration, wait_event_type, wait_event, query FROM dbe_perf.session_stat_activity WHERE state = 'active' ORDER BY duration DESC LIMIT 10;"
```

**关键发现**: 发现大量会话状态为‘active’，但其中多个会话的持续时间（duration）已超过10分钟。这些长时间运行的会话的wait_event_type均为‘Lock’，wait_event为‘transactionid’，且执行的SQL都是对某张核心业务表（例如`t_order`）的UPDATE操作。

**考虑的假设**: B2-RC-02, B2-RC-01
**排除的假设**: B2-RC-02：存储I/O排队。通过`iostat -x 1`检查磁盘await指标，发现并无持续高位，且这些被阻塞的会话wait_event并非‘IO’，因此排除。

### 根因确认 [T+15m]

深入分析锁等待链，定位阻塞源。

**执行的命令**:

```sql
gsql -d postgres -c "SELECT w.query as waiting_query, w.pid as waiting_pid, w.usename as waiting_user, b.query as blocking_query, b.pid as blocking_pid, b.usename as blocking_user, b.application_name as blocking_app, b.xact_start as blocking_tx_start, now() - b.xact_start as blocking_tx_duration FROM dbe_perf.session_stat_activity w JOIN pg_catalog.pg_locks l1 ON w.pid = l1.pid AND NOT l1.granted JOIN pg_catalog.pg_locks l2 ON l1.relation = l2.relation AND l1.locktype = l2.locktype AND l2.granted JOIN dbe_perf.session_stat_activity b ON l2.pid = b.pid WHERE w.wait_event_type = 'Lock';"
```

**确认根因**: B2-RC-01
**证据**: 锁等待查询结果显示，所有被阻塞的UPDATE会话都在等待同一个阻塞会话（pid=8848）。该阻塞会话于约30分钟前开始了一个事务（xact_start），执行了一条`UPDATE t_order SET status='PROCESSING' WHERE order_id=10086`的语句后一直未提交。该事务持有`t_order`表中`order_id=10086`这一行的行锁，导致后续所有尝试更新同一行的并发事务全部被阻塞。

### 修复措施

定位并终止阻塞源事务，恢复系统。

**修复操作**:

- 尝试联系阻塞事务对应的应用负责人，确认该事务可被终止。
- 在确认后，使用`SELECT pg_terminate_backend(8848);`命令强制终止阻塞会话。
- 观察监控，确认被阻塞的UPDATE语句迅速执行完成，线程池队列积压告警消除，连接恢复。
- 后续建议：1. 为应用设置合理的事务超时（statement_timeout/idle_in_transaction_session_timeout）。2. 优化业务逻辑，避免长事务持有行锁。
