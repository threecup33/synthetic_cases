# 长事务持锁引发连锁等待最终触发死锁检测

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `B3-RC-01_EP-LCK_L3` |
| 生成模式 | direct |
| 根因 | B3-RC-01 — 长事务未及时提交持锁 |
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
  - `lock_timeout` = `2min`
  - `max_connections` = `500`
  - `session_timeout` = `10min`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| B3-RC-01 | RC | 长事务未及时提交持锁 | root_cause |
| OB-013 | OB | 事务平均持续时间异常长 | intermediate |
| OB-010 | OB | 锁等待出现 | intermediate |
| OB-005 | OB | 语句长时间running无进展 | intermediate |
| OB-012 | OB | 锁等待时间超过lock_timeout | intermediate |
| OB-011 | OB | 死锁日志出现 | surface |

### 因果边

- **B3-RC-01** → **OB-013**: 一个长时间运行且未提交的事务（例如，一个未提交的批量数据修改或分析事务）会持续持有其获取的锁，导致数据库层面统计到的事务平均持续时间显著升高。
- **OB-013** → **OB-010**: 长事务持有的锁（如行锁、页锁）会阻塞其他并发事务对相同数据对象的访问请求，导致这些事务进入等待状态，在 pg_stat_activity 等视图中观察到 lock 等待事件。
- **OB-010** → **OB-005**: 被阻塞的事务在等待锁释放期间，其 SQL 语句状态会持续显示为 'active' 或 'idle in transaction'，但实际执行无进展，表现为长时间 running。
- **OB-005** → **OB-012**: 当锁等待时间超过数据库配置的 lock_timeout 参数（例如默认的 0，即无限等待，或一个设定的阈值）时，系统会记录锁等待超时事件。在等待队列中，事务可能因超时设置而进入临界状态。
- **OB-012** → **OB-011**: 在复杂的并发场景下，多个事务因等待长事务持有的锁而形成环形等待依赖。当其中一个等待事务因 lock_timeout 或其他原因（如应用重试）被终止或回滚时，可能打破环形依赖的平衡，触发数据库的死锁检测机制，从而在日志中生成死锁报告。长事务是形成环形等待的稳定锚点。

## 误导假设

### 假设 1: B3-RC-02 — DDL操作与DML争AccessExclusiveLock

- 支持该假设的 OB: OB-010, OB-005
- 排除证据: DBA 通过查询 dbe_perf.wait_events 和 pg_stat_activity，发现大量等待事件是 `transactionid` 和 `tuple` 锁，而非 `relation` 锁。同时，查询 pg_locks 视图，未发现对表或索引的 AccessExclusiveLock 等待。检查近期操作日志，也未发现与问题时间点重合的 CREATE INDEX、ALTER TABLE 等 DDL 操作。因此排除了 DDL 操作导致锁竞争的可能性。

## 诊断过程

### 告警触发 [T+0m]

监控系统告警显示数据库主节点 pg_log 中出现死锁错误日志。应用侧反馈部分订单更新操作间歇性失败，报错信息包含 'deadlock detected'。

**观察到的现象**: OB-011

### 排查过程 [T+5m]

DBA 登录主库，首先检查死锁日志详情，发现涉及多张核心业务表（orders, order_items）的行锁竞争。随后检查当前锁和会话状态。

**观察到的现象**: OB-013, OB-010, OB-005, OB-012

**执行的命令**:

```sql
gsql -d postgres -c "SELECT * FROM dbe_perf.wait_events WHERE wait_event LIKE '%lock%' LIMIT 10;"
```

```sql
gsql -d postgres -c "SELECT pid, state, query, xact_start, now()-xact_start AS duration FROM pg_stat_activity WHERE state IN ('active', 'idle in transaction') ORDER BY duration DESC LIMIT 20;"
```

```sql
gsql -d postgres -c "SELECT locktype, relation::regclass, mode, granted, pid, fastpath FROM pg_locks WHERE NOT granted ORDER BY pid;"
```

```sql
gsql -d postgres -c "SELECT schemaname, relname, n_dead_tup, last_autovacuum FROM pg_stat_user_tables WHERE relname IN ('orders', 'order_items');"
```

**关键发现**: 1. 发现一个 PID 为 3345 的会话，其事务已持续运行超过 1 小时，状态为 'idle in transaction'，其持有的锁阻塞了其他多个会话。2. pg_locks 显示大量会话在等待 `transactionid` 锁，且被阻塞的会话（如 PID 4012）等待时间已接近配置的 lock_timeout (2分钟)。3. 相关表的死元组数量正常，autovacuum 近期有执行记录。

**考虑的假设**: B3-RC-01, B3-RC-02, B1-RC-03
**排除的假设**: B3-RC-02: 未发现 AccessExclusiveLock 等待和近期 DDL 操作。, B1-RC-03: 相关表 autovacuum 运行正常，死元组比例未超标。

### 根因确认 [T+25m]

深入分析长事务 3345 的来源。通过其应用连接信息和历史查询片段，追溯到是一个后台数据分析脚本开启事务后，因网络问题导致客户端僵死，未发送 COMMIT 或 ROLLBACK，使事务一直处于打开状态。该事务在初期对 orders 表进行了大范围的 SELECT ... FOR UPDATE 操作，持有了大量行锁。

**确认根因**: B3-RC-01
**证据**: 1. 通过 `SELECT pg_blocking_pids(4012);` 确认阻塞链的源头是 PID 3345。2. 查询 `SELECT * FROM pg_stat_activity WHERE pid = 3345;` 显示其 `backend_start` 和 `xact_start` 时间相同，且 `client_addr` 对应后台任务服务器。3. 该会话的 `state` 为 'idle in transaction'，`query` 字段为空，符合客户端异常断开但事务未结束的特征。4. 结合应用日志，确认该数据分析任务在死锁发生前已启动超过1小时且无完成记录。

### 修复措施

终止长事务以释放锁，并优化应用连接管理。

**修复操作**:

- 1. 在确认业务影响后，使用 `SELECT pg_terminate_backend(3345);` 强制终止长事务会话。
- 2. 观察 pg_stat_activity，确认锁等待链解除，被阻塞会话恢复正常。
- 3. 与开发团队沟通，为后台长时任务设置合理的 statement_timeout 和 idle_in_transaction_session_timeout。
- 4. 建议在应用层增加事务状态监控和异常自动回滚机制。
