# 单表大批量更新引发级联锁等待，最终导致线程池饱和

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `B3-RC-04_EP-THR_L3` |
| 生成模式 | direct |
| 根因 | B3-RC-04 — 大批量更新未分批执行 |
| 表象入口 | OB-014 — 线程池队列积压 |
| 入口组 | EP-THR |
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
  - `max_connections` = `1000`
  - `lock_timeout` = `1min`
  - `thread_pool_attr` = `'16,2, (cn,128)'`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| B3-RC-04 | RC | 大批量更新未分批执行 | root_cause |
| OB-010 | OB | 锁等待出现 | intermediate |
| OB-012 | OB | 锁等待时间超过lock_timeout | intermediate |
| OB-005 | OB | 语句长时间running无进展 | intermediate |
| OB-015 | OB | 活跃线程数达到配置上限 | intermediate |
| OB-014 | OB | 线程池队列积压 | surface |

### 因果边

- **B3-RC-04** → **OB-010**: 一个应用会话执行了单条UPDATE语句，旨在更新数百万行数据。该语句在目标表上获取了RowExclusiveLock，并开始逐行扫描和更新。由于更新量大且未分批，该锁持有时间极长，阻塞了其他会话对同一表的并发DML操作（如INSERT、UPDATE、DELETE），导致这些会话进入锁等待状态。
- **OB-010** → **OB-012**: 被阻塞的会话持续等待RowExclusiveLock。由于持有锁的批量更新事务执行时间远超默认的lock_timeout（例如1分钟），多个被阻塞会话的等待时间陆续超过了此阈值，触发了锁等待超时错误。
- **OB-012** → **OB-005**: 锁等待超时后，应用通常不会立即终止连接或提交/回滚事务，导致会话状态卡在‘idle in transaction’或继续重试同一被阻塞的语句。这些会话的查询在pg_stat_activity中显示为长时间‘active’或‘idle in transaction’，但实际上因锁冲突而无法执行，表现为‘长时间running无进展’。
- **OB-005** → **OB-015**: 大量会话因锁问题而长时间处于‘active’或‘idle in transaction’状态，持续占用数据库服务线程（backend process）。由于每个会话对应一个线程，当此类会话数量达到max_connections或线程池最大工作线程数时，活跃线程数达到配置上限，新的连接请求无法立即获得服务线程。
- **OB-015** → **OB-014**: 当活跃线程数达到上限后，新的连接请求或新的SQL执行请求无法立即分配到工作线程，只能进入线程池的等待队列。监控系统检测到线程池队列长度持续增长，触发了‘线程池队列积压’的告警。

## 误导假设

### 假设 1: B3-RC-01 — 长事务未及时提交持锁

- 支持该假设的 OB: OB-010, OB-005
- 排除证据: DBA通过gsql连接数据库，查询`dbe_perf.wait_events`和`pg_stat_activity`，发现大量会话在等待`relation`类型的锁，且`wait_event`指向同一个表。进一步查询`pg_locks`与`pg_stat_activity`的关联信息，发现阻塞源（`blocking_pid`）是一个正在执行UPDATE语句的会话。检查该阻塞会话的事务开始时间（`xact_start`），发现其事务持续时间并不长（仅几分钟），远非‘长事务’（通常指数小时或数天）。因此，锁争抢的根源是‘一个正在执行中的、耗时极长的大批量更新操作’，而非‘一个开启后长时间不提交的事务’。

## 诊断过程

### 告警触发 [T+0m]

监控平台触发告警，显示数据库线程池队列积压，应用日志中出现大量连接超时或获取连接池连接失败的报错。通过gsql尝试连接数据库，发现连接建立缓慢。

**观察到的现象**: OB-014

### 排查过程 [T+5m]

DBA登录主库，首先检查数据库整体状态和资源使用情况。

**观察到的现象**: OB-015, OB-005, OB-010

**执行的命令**:

```sql
gsql -d postgres -c "SELECT count(*), state FROM pg_stat_activity WHERE pid <> pg_backend_pid() GROUP BY state;"
```

```sql
gsql -d postgres -c "SELECT * FROM dbe_perf.wait_events ORDER BY wait_count DESC LIMIT 10;"
```

```sql
gsql -d postgres -c "SHOW thread_pool_status;"
```

**关键发现**: 发现大量会话状态为‘active’和‘idle in transaction’。wait_events中‘Lock’事件等待计数最高。线程池状态显示所有工作线程繁忙，且有大量请求在队列中等待。

**考虑的假设**: B3-RC-01, B3-RC-04
**排除的假设**: 初步怀疑是长事务（B3-RC-01）持锁导致，需要进一步排查锁详情。

### 根因确认 [T+15m]

深入排查锁等待链，定位阻塞源头。

**执行的命令**:

```sql
gsql -d postgres -c "SELECT pid, locktype, relation::regclass, mode, granted, fastpath FROM pg_locks WHERE NOT granted ORDER BY pid;"
```

```sql
gsql -d postgres -c "SELECT waiting_pid, waiting_query, blocking_pid, blocking_query FROM dbe_perf.waiting_on_lock WHERE blocking_pid IS NOT NULL;"
```

```sql
gsql -d postgres -c "SELECT pid, usename, application_name, xact_start, query_start, state, query FROM pg_stat_activity WHERE pid = <blocking_pid>;"
```

```sql
gsql -d postgres -c "SELECT schemaname, relname, n_live_tup, n_dead_tup FROM pg_stat_user_tables WHERE relname = '<blocked_table_name>';";
```

**确认根因**: B3-RC-04
**证据**: 锁等待链显示，一个PID为`<blocking_pid>`的会话正在执行一条`UPDATE large_table SET status = 'processed' WHERE create_time < '2024-01-01';`的语句，该表有数千万行数据符合条件。该会话已运行约8分钟，其`xact_start`与`query_start`时间相近，表明事务是因这条更新语句而长时间运行，并非开启后闲置。`pg_stat_user_tables`显示该表有大量活元组。因此，根因是单条语句进行大批量更新，长时间持有行锁，阻塞了其他所有并发DML，引发级联等待和资源耗尽。

### 修复措施

紧急终止阻塞源，优化批量更新逻辑，并考虑调整相关配置。

**修复操作**:

- 使用`SELECT pg_terminate_backend(<blocking_pid>);`终止了源头批量更新会话（需与应用方确认可中断）。
- 线程池队列迅速清空，数据库连接恢复。
- 与应用开发团队沟通，将该大批量更新任务重写为分批执行（例如使用PL/pgSQL循环，每次更新一定数量行并短暂提交）。
- 建议在业务低峰期执行此类任务，并评估是否需要临时调整`lock_timeout`或使用`SELECT ... FOR UPDATE SKIP LOCKED`策略。
