# 大批量更新引发连锁锁超时与死锁

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `B3-RC-04_EP-LCK_L2` |
| 生成模式 | direct |
| 根因 | B3-RC-04 — 大批量更新未分批执行 |
| 表象入口 | OB-011 — 死锁日志出现 |
| 入口组 | EP-LCK |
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
  - `lock_timeout` = `1min`
  - `deadlock_timeout` = `1s`
  - `max_connections` = `500`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| B3-RC-04 | RC | 大批量更新未分批执行 | root_cause |
| OB-010 | OB | 锁等待出现 | intermediate |
| OB-012 | OB | 锁等待时间超过lock_timeout | intermediate |
| OB-011 | OB | 死锁日志出现 | surface |

### 因果边

- **B3-RC-04** → **OB-010**: 应用发起一个更新数百万行数据的大事务，该事务需要对目标表获取RowExclusiveLock。由于更新数据量大，执行时间长，导致该锁被长时间持有。在此期间，其他并发事务尝试对同一表或同一行进行更新或删除时，会因等待该RowExclusiveLock而阻塞，形成锁等待队列。
- **OB-010** → **OB-012**: 锁等待队列中的事务等待时间不断累积。当某个被阻塞事务的等待时间超过了数据库参数`lock_timeout`（例如默认的1分钟）后，该事务会因等待超时而被强制取消，释放其已持有的锁并回滚。这通常会在应用日志或数据库日志中留下超时错误信息。
- **OB-012** → **OB-011**: 锁等待超时的事务回滚时，会释放其持有的所有锁。如果此时有多个事务在复杂的锁依赖关系中互相等待（例如，事务A持有锁1等待锁2，事务B持有锁2等待锁1），其中一个事务因超时回滚释放锁，可能会打破原有的等待循环，但更常见的是，在高压并发下，新的锁请求和释放的时序交错，极易形成新的循环等待条件。数据库的死锁检测器（deadlock detector）会定期扫描锁等待图，一旦发现循环等待，就会选择牺牲其中一个事务（通常是代价最小的），并记录死锁详细信息到日志中。

## 诊断过程

### 告警触发 [T+0m]

应用监控告警显示，多个业务接口响应时间飙升并出现‘Deadlock detected’错误。登录数据库主节点，检查`pg_log`目录下的最新日志，发现大量`ERROR: deadlock detected`记录。

**观察到的现象**: OB-011

### 排查过程 [T+5m]

首先通过系统视图查看当前的锁和活跃会话状态。

**观察到的现象**: OB-010, OB-012

**执行的命令**:

```sql
gsql -d postgres -c "SELECT pid, usename, application_name, state, query FROM pg_stat_activity WHERE state NOT LIKE 'idle';"
```

```sql
gsql -d postgres -c "SELECT locktype, relation::regclass, mode, granted, pid, pg_blocking_pids(pid) AS blocking_pids FROM pg_locks WHERE NOT granted OR pid IN (SELECT unnest(pg_blocking_pids(pid)) FROM pg_locks) ORDER BY pid;"
```

```sql
gsql -d postgres -c "SELECT datname, pid, wait_event_type, wait_event, state, query_start, now() - query_start AS duration FROM dbe_perf.wait_events WHERE wait_event_type = 'Lock' AND state = 'active' ORDER BY duration DESC;"
```

**关键发现**: 发现大量会话处于‘active’状态，`wait_event_type`为‘Lock’。`pg_locks`视图显示存在大量未授予的`RowExclusiveLock`和`ExclusiveLock`，阻塞链指向少数几个长时间运行的会话。其中一个会话的查询是一个`UPDATE large_table SET status = 'processed' WHERE create_time < now() - interval '7 days';`，该表有数千万行数据。同时，在`pg_stat_activity`中观察到多个会话的查询因`lock timeout`而失败。

**考虑的假设**: B3-RC-01, B3-RC-03, B3-RC-04
**排除的假设**: B3-RC-01 (长事务未及时提交持锁)：虽然有大事务，但初步看它正在执行，并非空闲持锁。需要进一步确认事务内容。, B3-RC-03 (锁获取顺序不一致致死锁)：死锁日志确实存在，但初步的锁等待链显示有一个明显的源头（大批量UPDATE），锁顺序问题可能是衍生现象而非根本原因。

### 根因确认 [T+15m]

深入分析导致锁等待源头的会话。检查其执行计划和进度，并关联死锁日志的细节。

**执行的命令**:

```sql
gsql -d postgres -c "SELECT xact_start, query_start, state_change, state, query FROM pg_stat_activity WHERE pid = <源头PID>;"
```

```sql
gsql -d postgres -c "SELECT pg_size_pretty(pg_relation_size('large_table'));"
```

```sql
gsql -d postgres -c "SELECT schemaname, relname, n_live_tup, n_dead_tup, last_autovacuum FROM pg_stat_user_tables WHERE relname = 'large_table';"
```

```sql
tail -n 50 /var/lib/opengauss/data/pg_log/postgresql-*.log | grep -A 10 -B 5 'deadlock detected'
```

**确认根因**: B3-RC-04
**证据**: 1. 源头会话的`query_start`在30分钟前，执行一条全表范围更新，`large_table`表大小超过500GB。2. 该UPDATE语句未使用任何条件索引，且未设置`LIMIT`分批。3. 死锁日志详情显示，循环等待涉及`large_table`的多个行锁和页锁，等待方包括其他试图更新或删除该表少量记录的并发事务。4. 在源头长更新事务持锁期间，由于`lock_timeout`设置，部分被阻塞事务超时回滚，其锁释放与新的锁请求交织，触发了死锁检测。根本原因是单一大批量更新事务长时间持有表级和行级锁，成为系统的锁争用热点。

### 修复措施

立即终止源头批量更新事务以快速恢复，并指导应用方修改实现逻辑。

**修复操作**:

- 使用`SELECT pg_terminate_backend(<源头PID>);`终止长时间运行的批量UPDATE会话。
- 监控锁等待情况，确认系统锁争用迅速缓解。
- 建议应用开发将大批量更新改造为分批执行，例如使用`UPDATE ... WHERE ctid IN (SELECT ctid FROM ... LIMIT 10000)`循环，并在每批之间短暂提交。
- 评估并对`large_table`在`create_time`和`status`上创建复合索引，使UPDATE能使用索引扫描，减少锁范围和时间。
- 在业务低峰期重新执行分批更新任务。
