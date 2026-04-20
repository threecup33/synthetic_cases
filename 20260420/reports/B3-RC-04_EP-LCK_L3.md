# 大批量更新致锁竞争与死锁事件

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `B3-RC-04_EP-LCK_L3` |
| 生成模式 | direct |
| 根因 | B3-RC-04 — 大批量更新未分批执行 |
| 表象入口 | OB-011 — 死锁日志出现 |
| 入口组 | EP-LCK |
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
  - `thread_pool_attr` = `'16,2, (cn,256)'`
  - `update_lockwait_timeout` = `120s`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| B3-RC-04 | RC | 大批量更新未分批执行 | root_cause |
| OB-004 | OB | 查询响应时间异常升高 | intermediate |
| OB-010 | OB | 锁等待出现 | intermediate |
| OB-012 | OB | 锁等待时间超过lock_timeout | intermediate |
| OB-014 | OB | 线程池队列积压 | intermediate |
| OB-011 | OB | 死锁日志出现 | surface |

### 因果边

- **B3-RC-04** → **OB-004**: 应用发起大批量更新（UPDATE ... WHERE ...），单事务锁定大量行，导致相关表的其他查询（如SELECT）因等待行锁而响应变慢。
- **OB-004** → **OB-010**: 响应时间变慢的查询在pg_stat_activity中表现为`waiting`状态，等待类型为`transactionid`或`tuple`，表明它们在等待大批量更新事务持有的行锁。
- **OB-010** → **OB-012**: 锁等待时间累积，超过了数据库参数`lock_timeout`（默认0，未设置）或应用连接池设置的超时时间，导致部分前端应用报出锁超时错误，但事务仍在后台等待。
- **OB-012** → **OB-014**: 前端应用因锁超时断开连接或重试，但数据库后端会话因持有锁或等待锁并未立即释放，持续占用线程池工作线程，导致新连接请求在队列中积压。
- **OB-014** → **OB-011**: 线程池队列积压，新请求处理延迟。当多个被阻塞的事务因超时或应用重试机制以不同顺序尝试获取对方已持有的锁时，形成了循环等待条件，最终触发数据库死锁检测并记录死锁日志。

## 误导假设

### 假设 1: B3-RC-01 — 长事务未及时提交持锁

- 支持该假设的 OB: OB-010, OB-012
- 排除证据: 通过gsql连接数据库，查询`dbe_perf.session_stat_activity`视图，发现持有锁的主要事务（blocking_pid）其`xact_start`时间并不特别久远（仅几分钟），且其SQL为明确的`UPDATE`语句，并非长时间空闲不提交的事务。同时，检查`pg_stat_activity`中`state`='idle in transaction'的会话数量极少，排除了普遍性长事务持锁的假设。

## 诊断过程

### 告警触发 [T+0m]

监控平台收到应用侧大量‘死锁’错误告警。DBA登录数据库主节点，在`/gaussdb/data/pg_log/postgresql-2024-05-27_10*.log`中发现多条死锁日志，内容显示涉及对`user_balance`表的更新操作。同时，业务反馈相关页面加载超时。

**观察到的现象**: OB-011

### 排查过程 [T+5m]

DBA首先检查当前锁和会话状态。通过gsql执行命令，查看锁等待链和活跃会话。

**观察到的现象**: OB-004, OB-010, OB-012, OB-017

**执行的命令**:

```sql
gsql -d postgres -c "SELECT pid, locktype, relation::regclass, mode, granted, fastpath FROM pg_locks WHERE relation = 'user_balance'::regclass AND granted = false;"
```

```sql
gsql -d postgres -c "SELECT waiting_pid, waiting_query, blocking_pid, blocking_query FROM dbe_perf.waiting_on_lock WHERE blocking_pid IS NOT NULL;"
```

```sql
gsql -d postgres -c "SELECT pid, usename, application_name, client_addr, xact_start, query_start, state, query FROM dbe_perf.session_stat_activity WHERE state != 'idle' ORDER BY xact_start;"
```

```sql
gsql -d postgres -c "SELECT current_timestamp - xact_start AS xact_duration, * FROM pg_stat_activity WHERE state = 'idle in transaction';"
```

**关键发现**: 发现大量会话在等待`user_balance`表上的`RowExclusiveLock`。阻塞者（blocking_pid）是一个正在执行`UPDATE user_balance SET amount = amount - 100 WHERE user_id IN (...一个超长列表...)`的会话。该事务已运行2分钟。等待锁的会话中，部分`state`显示为`active`，但`wait_event_type`为`Lock`。`idle in transaction`会话很少。系统`load average`达到8（4核CPU）。

**考虑的假设**: B3-RC-01, B3-RC-04
**排除的假设**: B3-RC-01。排查发现，持有锁的阻塞事务本身执行时间仅为2分钟，并非‘长时间’不提交。且系统中不存在大量`idle in transaction`会话，因此排除了普遍性‘长事务未及时提交持锁’的根因。

### 根因确认 [T+15m]

DBA进一步分析阻塞事务的SQL细节和应用逻辑。联系应用开发人员，获取了该批量更新作业的代码。

**确认根因**: B3-RC-04
**证据**: 应用日志显示，一个定时对账补偿作业启动，其SQL为：`UPDATE user_balance SET amount = amount + ? WHERE user_id IN (SELECT user_id FROM temp_compensation_list)`。`temp_compensation_list`临时表包含了近50万条用户ID。该更新在一个事务内完成，未使用分页或分批提交。通过`EXPLAIN (VERBOSE, COSTS OFF)`分析该UPDATE语句，其计划显示将对`user_balance`表的主键索引进行顺序扫描并更新，预计锁定50万行。这直接导致了OB-004和OB-010。同时，线程池监控显示活跃线程数达到上限（16），队列中有积压请求（OB-014），为死锁（OB-011）创造了并发争抢的条件。

### 修复措施

1. 短期：与业务方确认后，使用`gsql`以`superuser`身份查杀（`SELECT pg_terminate_backend(pid)`）了那个大批量更新的事务，立即缓解锁等待。2. 长期：推动应用改造，将大批量更新拆分为多个批次（例如每批1000条），每批作为一个独立事务提交，并在批次间添加短暂间隔。同时，建议在业务低峰期执行此类作业，并评估对`user_balance`表使用`SELECT ... FOR UPDATE SKIP LOCKED`的可能性。

**修复操作**:

- 终止阻塞进程
- 推动应用代码改造，实现分批更新
