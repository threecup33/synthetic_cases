# 长事务持锁引发连锁阻塞与CPU饱和

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `B3-RC-01_EP-CPU_L3` |
| 生成模式 | direct |
| 根因 | B3-RC-01 — 长事务未及时提交持锁 |
| 表象入口 | OB-016 — CPU使用率持续超过90% |
| 入口组 | EP-CPU |
| 复杂度等级 | L3 (score=7) |
| 链路深度 | 4 |
| 涉及 OB 数 | 5 |
| 误导假设数 | 1 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 主备
- 节点数: 3
- 数据库版本: openGauss 5.0.0
- 关键配置:
  - `max_connections` = `1000`
  - `lockwait_timeout` = `20min`
  - `autovacuum` = `on`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| B3-RC-01 | RC | 长事务未及时提交持锁 | root_cause |
| OB-013 | OB | 事务平均持续时间异常长 | intermediate |
| OB-010 | OB | 锁等待出现 | intermediate |
| OB-005 | OB | 语句长时间running无进展 | intermediate |
| OB-018 | OB | pg_stat_activity显示大量active查询 | intermediate |
| OB-016 | OB | CPU使用率持续超过90% | surface |

### 因果边

- **B3-RC-01** → **OB-013**: 一个或多个事务长时间未提交，持续持有锁资源，导致系统监控到的平均事务持续时间显著增长。
- **OB-013** → **OB-010**: 长事务持有的锁（如行锁、表锁）阻塞了其他并发事务对相同数据对象的访问请求，导致大量锁等待事件产生。
- **OB-010** → **OB-005**: 被阻塞的事务在等待锁释放期间，其SQL语句状态持续为‘active’但无实际进展，表现为长时间running。
- **OB-005** → **OB-018**: 大量被阻塞的SQL语句长时间处于‘active’状态，导致`pg_stat_activity`视图中积压了大量活跃查询记录。
- **OB-018** → **OB-016**: 虽然这些活跃查询大部分在等待锁，但数据库后台进程（如autovacuum、WAL writer）以及部分未被阻塞的查询仍在竞争CPU资源，同时锁管理本身也消耗CPU，导致整体CPU使用率持续高位。

## 误导假设

### 假设 1: B3-RC-02 — DDL操作与DML争AccessExclusiveLock

- 支持该假设的 OB: OB-010, OB-005
- 排除证据: 通过查询`pg_catalog.pg_stat_activity`和`pg_catalog.pg_locks`视图，发现阻塞链的源头是一个普通的`UPDATE`事务（`locktype`为`transactionid`和`relation`，`mode`为`RowExclusiveLock`），并未发现任何正在执行或等待`AccessExclusiveLock`的DDL操作（如`ALTER TABLE`, `DROP TABLE`）。同时检查`pg_catalog.pg_stat_all_tables`，近期没有`n_tup_upd`或`n_tup_del`的异常突增，排除了DDL与大批量DML冲突的场景。

## 诊断过程

### 告警触发 [T+0m]

监控平台触发CPU使用率告警，显示数据库主节点CPU使用率持续超过95%，持续时间超过10分钟。同时，业务侧反馈多个关键交易接口响应缓慢。

**观察到的现象**: OB-016

### 排查过程 [T+5m]

DBA登录主节点，首先使用系统命令（top）确认是数据库进程导致CPU高。随后通过gsql连接数据库，检查当前活动会话。

**观察到的现象**: OB-016, OB-018

**执行的命令**:

```sql
top -c -p `head -1 /proc/`pidof gaussdb`/task/ | awk '{print $2}'`
```

```sql
gsql -p 5432 -d postgres -c "SELECT count(*), state FROM dbe_perf.session GROUP BY state;"
```

**关键发现**: `gaussdb`进程CPU占用率高达92%。`dbe_perf.session`显示有超过150个会话状态为‘active’，远超平时水平。

**考虑的假设**: B3-RC-01, B3-RC-02, C1-RC-02
**排除的假设**: C1-RC-02: 高并发短查询CPU争抢。证据：检查`dbe_perf.session`中`active`状态的查询，发现其`wait_event`字段多为‘lock’，且执行时间（`duration`）很长，并非短查询特征。

### 排查过程 [T+15m]

聚焦于锁等待问题。查询锁等待链，试图找出阻塞源头。同时，为了排除DDL操作导致表级强锁的可能性，检查了锁的类型和关联的查询。

**观察到的现象**: OB-010, OB-005, OB-013

**执行的命令**:

```sql
gsql -p 5432 -d postgres -c "SELECT pid, locktype, relation::regclass, mode, granted, fastpath FROM pg_catalog.pg_locks WHERE NOT granted ORDER BY pid;"
```

```sql
gsql -p 5432 -d postgres -c "SELECT blocked_locks.pid AS blocked_pid, blocked_activity.query AS blocked_query, blocking_locks.pid AS blocking_pid, blocking_activity.query AS blocking_query, blocking_activity.xact_start AS blocking_xact_start FROM pg_catalog.pg_locks blocked_locks JOIN pg_catalog.pg_stat_activity blocked_activity ON blocked_locks.pid = blocked_activity.pid JOIN pg_catalog.pg_locks blocking_locks ON blocking_locks.locktype = blocked_locks.locktype AND blocking_locks.DATABASE IS NOT DISTINCT FROM blocked_locks.DATABASE AND blocking_locks.relation IS NOT DISTINCT FROM blocked_locks.relation AND blocking_locks.page IS NOT DISTINCT FROM blocked_locks.page AND blocking_locks.tuple IS NOT DISTINCT FROM blocked_locks.tuple AND blocking_locks.virtualxid IS NOT DISTINCT FROM blocked_locks.virtualxid AND blocking_locks.transactionid IS NOT DISTINCT FROM blocked_locks.transactionid AND blocking_locks.classid IS NOT DISTINCT FROM blocked_locks.classid AND blocking_locks.objid IS NOT DISTINCT FROM blocked_locks.objid AND blocking_locks.objsubid IS NOT DISTINCT FROM blocked_locks.objsubid AND blocking_locks.pid != blocked_locks.pid JOIN pg_catalog.pg_stat_activity blocking_activity ON blocking_locks.pid = blocking_activity.pid WHERE NOT blocked_locks.granted;"
```

```sql
gsql -p 5432 -d postgres -c "SELECT schemaname, relname, n_tup_upd, n_tup_del FROM pg_catalog.pg_stat_all_tables WHERE schemaname NOT LIKE 'pg_%' AND schemaname != 'information_schema' ORDER BY (n_tup_upd+n_tup_del) DESC LIMIT 5;"
```

**关键发现**: 发现一个明确的锁等待链：一个PID为`8842`的事务阻塞了数十个其他事务。阻塞查询是一个对核心业务表的`UPDATE`操作。该阻塞事务的开始时间（`xact_start`）在2小时前。未发现任何`AccessExclusiveLock`锁或相关的DDL操作。被阻塞的查询均显示为‘active’但无进展。

**考虑的假设**: B3-RC-02
**排除的假设**: B3-RC-02: DDL操作与DML争AccessExclusiveLock。证据：阻塞源`8842`持有的锁模式为`RowExclusiveLock`，非DDL所需的`AccessExclusiveLock`。且统计信息显示相关表近期更新/删除量平稳，无DDL操作迹象。

### 根因确认 [T+25m]

深入分析阻塞源事务`8842`。检查其完整SQL、客户端信息和事务状态。

**确认根因**: B3-RC-01
**证据**: 通过`dbe_perf.session`视图查询PID `8842`的详细信息：`application_name`显示为某后台批处理作业，其`state`为‘idle in transaction’，`xact_start`时间为2小时前，且其最后执行的SQL正是一个未提交的`UPDATE`语句。这表明一个批处理事务在更新数据后未及时提交，长时间处于‘idle in transaction’状态，持有着行锁，从而引发了大规模的锁等待连锁反应。被阻塞的查询不断重试或等待，积压了大量活跃会话，并连带导致后台进程资源竞争，最终表现为CPU饱和。

### 修复措施

与业务开发团队确认后，该长事务可被终止。随后执行恢复操作。

**修复操作**:

- 使用`SELECT pg_catalog.pg_terminate_backend(8842);`终止阻塞源头事务。
- 监控锁等待链解除情况，确认被阻塞的查询陆续完成。
- 观察CPU使用率逐渐回落至正常水平（<30%）。
- 与开发团队复盘，要求优化批处理作业逻辑，避免开启长事务，并设置合理的语句超时(`statement_timeout`)和事务超时(`idle_in_transaction_session_timeout`)。
