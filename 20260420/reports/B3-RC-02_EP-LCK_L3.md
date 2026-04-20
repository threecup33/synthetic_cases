# 业务高峰DDL加列触发锁等待链，最终导致偶发死锁

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `B3-RC-02_EP-LCK_L3` |
| 生成模式 | direct |
| 根因 | B3-RC-02 — DDL操作与DML争AccessExclusiveLock |
| 表象入口 | OB-011 — 死锁日志出现 |
| 入口组 | EP-LCK |
| 复杂度等级 | L3 (score=7) |
| 链路深度 | 4 |
| 涉及 OB 数 | 5 |
| 误导假设数 | 1 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 主备
- 节点数: 2
- 数据库版本: openGauss 5.0.0
- 关键配置:
  - `lock_timeout` = `0`
  - `thread_pool_attr` = `'16,2,0.5'`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| B3-RC-02 | RC | DDL操作与DML争AccessExclusiveLock | root_cause |
| OB-010 | OB | 锁等待出现 | intermediate |
| OB-012 | OB | 锁等待时间超过lock_timeout | intermediate |
| OB-005 | OB | 语句长时间running无进展 | intermediate |
| OB-014 | OB | 线程池队列积压 | intermediate |
| OB-011 | OB | 死锁日志出现 | surface |

### 因果边

- **B3-RC-02** → **OB-010**: 应用在业务高峰期间对核心表`t_order`执行了`ALTER TABLE ADD COLUMN`操作，该DDL需要获取表的AccessExclusiveLock。与此同时，多个并发的业务事务（DML）正在对该表进行读写，它们持有或正在等待ShareLock/RowExclusiveLock。DDL的AccessExclusiveLock与DML持有的锁互斥，导致DDL被阻塞，并阻塞后续所有试图获取锁的DML操作，形成锁等待链。
- **OB-010** → **OB-012**: DDL操作被阻塞，长时间无法获取锁。后续到达的DML事务也因等待DDL释放的锁（或等待被DDL阻塞的事务释放的锁）而进入锁等待。由于`lock_timeout`参数设置为默认的0（无限等待），这些锁等待会持续存在，直到超过应用或连接池设置的事务超时时间，但锁等待本身在数据库层面表现为长时间等待。
- **OB-012** → **OB-005**: 大量业务SQL（DML）因锁等待无法继续执行，在`pg_stat_activity`视图中显示为`active`状态且`wait_event_type`为`Lock`，执行时间持续增长，对应用表现为查询无响应。
- **OB-005** → **OB-014**: 线程池模型下，每个活跃查询占用一个工作线程。大量查询因锁等待而长时间处于`active`状态，导致工作线程被持续占用。当新的连接请求到达时，由于没有空闲线程可用，请求会在线程池队列中积压。
- **OB-014** → **OB-011**: 积压的请求在队列中等待。当某个被阻塞的事务因应用超时或连接池回收而断开连接时，其持有的锁会被释放。此时，队列中等待的多个事务可能被同时唤醒并尝试获取锁。如果这些事务对相同数据对象的加锁顺序不一致（例如，事务A先锁行1再锁行2，事务B先锁行2再锁行1），在并发争抢下就可能形成死锁环路，数据库检测到死锁后会终止其中一个事务并记录死锁日志。

## 误导假设

### 假设 1: B3-RC-01 — 长事务未及时提交持锁

- 支持该假设的 OB: OB-010, OB-005
- 排除证据: DBA首先怀疑是长事务持锁。通过gsql连接数据库，查询`dbe_perf.wait_events`和`pg_stat_activity`，发现大量会话在等待`relation`类型的锁，且`pg_locks`视图显示阻塞链的源头是一个`ALTER TABLE`语句（`query`字段可见），其`granted`为`f`。进一步查询`pg_stat_activity`中事务持续时间（`xact_start`），并未发现存在运行时间异常长（如数小时）的事务。所有被阻塞的DML事务的开始时间都晚于这个`ALTER TABLE`语句。这表明锁争端的源头是一个DDL，而非一个未提交的旧长事务。

## 诊断过程

### 告警触发 [T+0m]

DBA收到应用告警，显示数据库连接池满，大量业务请求超时。同时，在数据库服务器的`pg_log/postgresql-2024-xx-xx_xxxxxx.csv`日志中，发现多条`deadlock detected`错误记录。

**观察到的现象**: OB-011

### 排查过程 [T+5m]

DBA登录主库，首先检查当前活动会话和锁信息。

**观察到的现象**: OB-010, OB-012, OB-005, OB-014

**执行的命令**:

```sql
gsql -d postgres -c "SELECT pid, query_start, state, query, wait_event_type, wait_event FROM dbe_perf.wait_events WHERE wait_event_type = 'Lock' OR state = 'active' ORDER BY query_start;"
```

```sql
gsql -d postgres -c "SELECT locktype, database, relation::regclass, pid, mode, granted, fastpath FROM pg_locks WHERE pid IN (SELECT pid FROM pg_stat_activity WHERE state = 'active') ORDER BY pid;"
```

```sql
gsql -d postgres -c "SELECT blocked_locks.pid AS blocked_pid, blocked_activity.query AS blocked_query, blocking_locks.pid AS blocking_pid, blocking_activity.query AS blocking_query FROM pg_catalog.pg_locks blocked_locks JOIN pg_catalog.pg_stat_activity blocked_activity ON blocked_activity.pid = blocked_locks.pid JOIN pg_catalog.pg_locks blocking_locks ON blocking_locks.locktype = blocked_locks.locktype AND blocking_locks.DATABASE IS NOT DISTINCT FROM blocked_locks.DATABASE AND blocking_locks.relation IS NOT DISTINCT FROM blocked_locks.relation AND blocking_locks.page IS NOT DISTINCT FROM blocked_locks.page AND blocking_locks.tuple IS NOT DISTINCT FROM blocked_locks.tuple AND blocking_locks.virtualxid IS NOT DISTINCT FROM blocked_locks.virtualxid AND blocking_locks.transactionid IS NOT DISTINCT FROM blocked_locks.transactionid AND blocking_locks.classid IS NOT DISTINCT FROM blocked_locks.classid AND blocking_locks.objid IS NOT DISTINCT FROM blocked_locks.objid AND blocking_locks.objsubid IS NOT DISTINCT FROM blocked_locks.objsubid AND blocking_locks.pid != blocked_locks.pid JOIN pg_catalog.pg_stat_activity blocking_activity ON blocking_activity.pid = blocking_locks.pid WHERE NOT blocked_locks.granted;"
```

**关键发现**: 发现一个`ALTER TABLE t_order ADD COLUMN new_col INT;`的会话处于`active`状态，等待`AccessExclusiveLock`。大量`UPDATE`和`SELECT`会话在等待`ShareLock`或`RowExclusiveLock`，阻塞链显示它们都在等待这个DDL会话（或其阻塞的事务）。线程池状态显示活跃线程数已达上限（16），且队列中有积压请求。

**考虑的假设**: B3-RC-01, B3-RC-02
**排除的假设**: B3-RC-01：检查了所有活动事务的`xact_start`，未发现远早于DDL开始时间的长事务。锁阻塞链的根节点明确是`ALTER TABLE`语句。

### 根因确认 [T+15m]

结合应用发布记录和锁分析，确认根因。

**确认根因**: B3-RC-02
**证据**: 1. 锁阻塞链源头是`ALTER TABLE t_order ADD COLUMN`。2. `pg_locks`显示该DDL请求`AccessExclusiveLock`且`granted=f`。3. 时间线吻合：DDL在业务高峰期间执行，与大量并发DML冲突。4. 应用发布记录确认在告警时间点附近有上线操作，包含该DDL语句。5. 死锁日志分析显示，死锁涉及的事务均试图修改`t_order`表，是在DDL引发的长时间锁等待环境中，因连接释放和队列事务并发唤醒后加锁顺序竞争导致的次级现象。

### 修复措施

立即终止阻塞源头的DDL会话，并制定DDL规范。

**修复操作**:

- 使用`SELECT pg_terminate_backend(pid);`终止执行`ALTER TABLE`的会话，立即解除锁阻塞链。
- 业务恢复后，与开发团队制定规范：所有DDL操作必须在业务低峰期（如凌晨）的维护窗口执行，并提前评估锁影响。
- 考虑对类似加列操作使用`ALTER TABLE ... ADD COLUMN ... DEFAULT ... NOT NULL`的快速加列方式（如果版本支持且业务允许），以减少锁持有时间。
- 建议应用设置合理的事务超时和`lock_timeout`，避免无限等待。
