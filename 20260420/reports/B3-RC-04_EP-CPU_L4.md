# 大批量更新与复杂查询并发导致CPU饱和与锁超时

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `B3-RC-04_EP-CPU_L4` |
| 生成模式 | direct |
| 根因 | B3-RC-04 — 大批量更新未分批执行 |
| 表象入口 | OB-016 — CPU使用率持续超过90% |
| 入口组 | EP-CPU |
| 复杂度等级 | L3 (score=11) |
| 链路深度 | 5 |
| 涉及 OB 数 | 7 |
| 误导假设数 | 2 |
| 根因汇聚数 | 2 |

## 环境信息

- 集群类型: 分布式
- 节点数: 3
- 数据库版本: GaussDB 6.0
- 关键配置:
  - `max_connections` = `1000`
  - `lock_timeout` = `1min`
  - `work_mem` = `16MB`
  - `shared_buffers` = `32GB`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| B3-RC-04 | RC | 大批量更新未分批执行 | root_cause |
| C1-RC-05 | RC | 大量复杂排序/聚合并发执行 | root_cause |
| OB-004 | OB | 查询响应时间异常升高 | intermediate |
| OB-010 | OB | 锁等待出现 | intermediate |
| OB-012 | OB | 锁等待时间超过lock_timeout | intermediate |
| OB-014 | OB | 线程池队列积压 | intermediate |
| OB-015 | OB | 活跃线程数达到配置上限 | intermediate |
| OB-017 | OB | load average超过CPU核数 | intermediate |
| OB-016 | OB | CPU使用率持续超过90% | surface |

### 因果边

- **B3-RC-04** → **OB-010**: 一个未分批的大批量UPDATE语句（如UPDATE t SET col=val WHERE condition），会一次性锁定大量行（RowExclusiveLock）。这些锁的获取和持有时间很长，阻塞了其他并发事务对相同行的DML操作，导致锁等待队列形成。
- **OB-010** → **OB-012**: 由于大批量更新事务持锁时间过长，被阻塞的事务等待锁的时间超过了数据库配置的lock_timeout参数（例如默认的1分钟），导致这些事务因锁等待超时而报错或回滚。
- **OB-012** → **OB-014**: 大量事务因锁等待超时而失败，应用端通常会重试。重试的请求与新的业务请求一起涌入，超过了数据库线程池的即时处理能力，导致请求在队列中积压。
- **C1-RC-05** → **OB-004**: 同时，业务报表系统启动了多个并发复杂查询，涉及大表关联和聚合排序。这些查询消耗大量CPU和内存资源，执行时间显著变长，导致整体查询响应时间升高。
- **OB-004** → **OB-015**: 长时间运行的复杂查询和因锁等待而变慢的事务，持续占用数据库工作线程（backend process）。由于线程执行时间变长，释放速度慢于新请求到达速度，导致活跃线程数很快达到max_connections配置上限。
- **OB-014** → **OB-015**: 线程池队列中的请求需要等待活跃线程释放后才能被处理。队列积压意味着有大量待处理的会话/请求，它们虽然尚未分配工作线程，但已建立连接，进一步加剧了活跃线程资源的紧张，并可能因连接池配置导致活跃线程数达到上限。
- **OB-015** → **OB-017**: 活跃线程数达到上限，意味着大量线程处于可运行状态（R状态），在操作系统调度层面竞争CPU时间片。这导致系统的运行队列长度（load average）持续超过物理CPU核心数。
- **OB-017** → **OB-016**: 高负载（load average）直接表现为CPU在用户态和内核态的处理时间占比极高。大量数据库工作线程（执行复杂查询、处理锁逻辑、进行I/O系统调用）和操作系统调度开销，使得CPU使用率持续超过90%。

## 误导假设

### 假设 1: B3-RC-01 — 长事务未及时提交持锁

- 支持该假设的 OB: OB-010, OB-012
- 排除证据: 通过查询`dbe_perf.session_stat_activity`视图，发现持有锁的`UPDATE`事务状态为`active`，其`xact_start`时间并不长（仅几分钟），且其查询文本显示为单条`UPDATE`语句，并非由多个操作组成的未提交长事务。同时，`pg_stat_activity`中未发现状态为`idle in transaction`且启动时间很长的会话。

### 假设 2: B3-RC-02 — DDL操作与DML争AccessExclusiveLock

- 支持该假设的 OB: OB-010, OB-012
- 排除证据: 检查`pg_locks`和`pg_stat_activity`，未发现`locktype`为`relation`且`mode`为`AccessExclusiveLock`的锁等待。同时查询`dbe_perf.thread_wait_status`，等待事件主要为`transactionid`和`tuple`级别，而非`relation`级别。检查`pg_stat_activity`中近期语句历史，也未发现`ALTER TABLE`、`CREATE INDEX`等DDL操作。

## 诊断过程

### 告警触发 [T+0m]

监控平台触发CPU使用率持续超过95%的告警，对应节点为CN1。同时，业务侧反馈部分交易响应缓慢，偶现超时错误。

**观察到的现象**: OB-016

### 排查过程 [T+5m]

DBA登录问题CN节点，首先使用操作系统命令查看资源状态，然后连接数据库检查活动会话和锁信息。

**观察到的现象**: OB-010, OB-012, OB-004, OB-015, OB-017

**执行的命令**:

```sql
top -c -u omm
```

```sql
gsql -p 25308 -d postgres -c "SELECT count(*), state FROM dbe_perf.session_stat_activity GROUP BY state;"
```

```sql
gsql -p 25308 -d postgres -c "SELECT wait_event, wait_event_type, count(*) FROM dbe_perf.thread_wait_status WHERE wait_event IS NOT NULL GROUP BY 1,2 ORDER BY 3 DESC LIMIT 10;"
```

```sql
gsql -p 25308 -d postgres -c "SELECT locktype, database, relation::regclass, mode, granted, pid, query FROM pg_locks l JOIN dbe_perf.session_stat_activity a ON l.pid = a.pid WHERE NOT granted ORDER BY query_start;"
```

```sql
gsql -p 25308 -d postgres -c "SELECT query, xact_start, now()-xact_start as duration, state FROM dbe_perf.session_stat_activity WHERE state='active' ORDER BY xact_start;"
```

```sql
gsql -p 25308 -d postgres -c "SELECT datname, usename, client_addr, state, count(*) FROM dbe_perf.session_stat_activity GROUP BY 1,2,3,4;"
```

**关键发现**: 1. `top`命令显示`gaussdb`进程CPU占用率98%，load average为48（机器32核）。2. `session_stat_activity`显示大量`active`状态会话。3. `thread_wait_status`显示大量会话在`transactionid`事件上等待。4. `pg_locks`发现大量`RowExclusiveLock`锁等待，被一个正在执行`UPDATE large_table SET status='processed' WHERE create_time < '2024-01-01'`的会话阻塞。该UPDATE涉及数千万行。5. 同时发现多个执行复杂`SELECT ... GROUP BY ... ORDER BY ...`的会话运行时间很长。

**考虑的假设**: B3-RC-01, B3-RC-02, B3-RC-04, C1-RC-05
**排除的假设**: B3-RC-01, B3-RC-02

### 根因确认 [T+25m]

深入分析锁持有者和慢查询，并与应用团队确认业务逻辑。

**确认根因**: B3-RC-04, C1-RC-05
**证据**: 1. 确认持有锁的`UPDATE`语句是数据清理任务，一次性更新约5000万行，未使用分批提交（如LIMIT子句或游标循环）。该语句已执行15分钟，持有大量行锁，是锁等待的源头。2. 确认同时运行的复杂报表查询（C1-RC-05）来自另一个系统，与数据清理任务时间重叠。这些查询消耗大量CPU进行排序和哈希聚合，加剧了CPU竞争和线程占用。两者共同作用导致系统负载雪崩。应用日志确认了锁超时错误和查询超时。

### 修复措施

立即终止影响最大的批量更新会话，优化任务设计；调整业务计划，错峰执行资源消耗型任务。

**修复操作**:

- 使用`SELECT pg_terminate_backend(pid);`终止了持有锁的批量UPDATE会话，立即缓解锁等待。
- 与开发团队协作，将数据清理任务重写为分批执行（例如，每次更新1万行并提交）。
- 协调业务方，将复杂报表查询的执行时间与批量数据维护窗口错开。
- 评估并优化了相关表的索引，以加速UPDATE语句的WHERE条件筛选。
