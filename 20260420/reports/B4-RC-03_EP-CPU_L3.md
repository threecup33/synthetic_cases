# 长事务阻塞线程池导致CPU持续高负载

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `B4-RC-03_EP-CPU_L3` |
| 生成模式 | direct |
| 根因 | B4-RC-03 — 长事务持有线程不释放 |
| 表象入口 | OB-016 — CPU使用率持续超过90% |
| 入口组 | EP-CPU |
| 复杂度等级 | L2 (score=7) |
| 链路深度 | 4 |
| 涉及 OB 数 | 5 |
| 误导假设数 | 1 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 分布式
- 节点数: 3
- 数据库版本: GaussDB 6.0
- 关键配置:
  - `thread_pool_size` = `512`
  - `max_connections` = `2000`
  - `statement_timeout` = `0`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| B4-RC-03 | RC | 长事务持有线程不释放 | root_cause |
| OB-005 | OB | 语句长时间running无进展 | intermediate |
| OB-015 | OB | 活跃线程数达到配置上限 | intermediate |
| OB-014 | OB | 线程池队列积压 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | intermediate |
| OB-016 | OB | CPU使用率持续超过90% | surface |

### 因果边

- **B4-RC-03** → **OB-005**: 应用层长事务（如未提交的批量更新）持续持有数据库连接和线程，导致该线程上后续或关联的查询语句长时间处于running状态，等待事务提交或资源释放。
- **OB-005** → **OB-015**: 多个持有线程的长事务并发存在，导致数据库活跃线程数（gs_threadpool_status）持续处于高水位，最终达到thread_pool_size配置的上限。
- **OB-015** → **OB-014**: 活跃线程数达到上限后，新的客户端连接请求无法立即分配到工作线程，只能在队列（gs_threadpool_status.waiting）中等待，形成积压。
- **OB-014** → **OB-004**: 大量查询在队列中等待可用线程，导致查询的整体响应时间（从发起请求到开始执行）显著增加，表现为应用端感知的查询延迟异常升高。
- **OB-004** → **OB-016**: 应用端因查询响应慢而不断重试或发起更多并发请求，加剧了线程池队列的竞争和CPU调度开销；同时，数据库为处理积压的请求和维持大量活跃连接，CPU消耗持续处于高位。

## 误导假设

### 假设 1: B4-RC-01 — 线程池大小配置不足

- 支持该假设的 OB: OB-015, OB-014
- 排除证据: 通过 gsql 连接数据库，执行 `SHOW thread_pool_size;` 查看配置值为 512。同时查询 `SELECT * FROM dbe_perf.global_threadpool_status;` 发现历史峰值活跃线程数从未超过 300，远低于配置上限。这表明当前线程池容量对于历史正常负载是充足的，问题在于现有线程被异常占用，而非容量不足。

## 诊断过程

### 告警触发 [T+0m]

监控平台触发告警，显示业务数据库集群中一个CN节点的CPU使用率持续超过95%，持续时间超过10分钟。

**观察到的现象**: OB-016

### 排查过程 [T+5m]

DBA登录告警CN节点，首先检查系统负载和数据库整体状态。

**观察到的现象**: OB-017, OB-018

**执行的命令**:

```sql
top -H -p `head -1 /proc/`pidof gaussdb`/task/pid`
```

```sql
gsql -p 25308 -d postgres -c "SELECT count(*), state FROM pg_stat_activity WHERE pid != pg_backend_pid() GROUP BY state;"
```

**关键发现**: 系统 load average 达到 40（机器为32核）。数据库连接中 active 状态的会话数异常多，接近200个。大量gaussdb进程线程CPU使用率较高。

**考虑的假设**: C1-RC-02, B4-RC-01
**排除的假设**: C1-RC-02：虽然CPU高，但通过 `SELECT query FROM pg_stat_activity WHERE state='active' LIMIT 10;` 查看，活跃查询并非典型的短小高频查询模式，而是多种业务查询混杂。

### 排查过程 [T+15m]

怀疑线程池成为瓶颈，检查线程池状态和等待队列。同时注意到应用反馈查询响应变慢。

**观察到的现象**: OB-015, OB-014, OB-004

**执行的命令**:

```sql
gsql -p 25308 -d postgres -c "SELECT * FROM dbe_perf.global_threadpool_status;"
```

**关键发现**: `group_attached_threads`（活跃线程数）为512，已达到 `thread_pool_size` 配置上限。`group_waiting_query_count`（等待查询数）超过100且在增长。简单测试一个查询，响应时间从平时的毫秒级变为秒级。

**考虑的假设**: B4-RC-01
**排除的假设**: B4-RC-01：如 red_herrings 中所述，通过对比配置和历史峰值，排除了配置不足的可能性。

### 排查过程 [T+25m]

聚焦于为何活跃线程数达到上限。检查长时间运行的会话和事务。

**观察到的现象**: OB-005, OB-013

**执行的命令**:

```sql
gsql -p 25308 -d postgres -c "SELECT pid, query_start, xact_start, state, query FROM pg_stat_activity WHERE state='active' AND backend_type='client backend' ORDER BY xact_start ASC LIMIT 20;"
```

**关键发现**: 发现多个会话的 `xact_start`（事务开始时间）远早于当前时间，有的已超过1小时，且这些会话的 `state` 均为 ‘active’。它们的查询语句显示为不同的业务SELECT或UPDATE，但共同点是都隶属于一个很早开始的事务。

**考虑的假设**: B4-RC-03, B2-RC-01
**排除的假设**: B2-RC-01：检查 `pg_locks` 视图，这些长事务会话并未大量持有冲突的行锁（ExclusiveLock），其他会话的等待事件也非锁等待。

### 根因确认 [T+35m]

定位到具体的长事务源头。与应用开发确认，有一个后台批处理任务在凌晨启动了一个显式事务，进行大规模数据校验和修复，但代码逻辑缺陷导致事务一直未提交。该任务使用了连接池，并在事务中间歇性执行多个查询。

**确认根因**: B4-RC-03
**证据**: 1. 通过 `SELECT pg_terminate_backend(pid);` 终止其中一个最早的长事务PID后，`dbe_perf.global_threadpool_status` 中的 `group_attached_threads` 立即下降，`group_waiting_query_count` 快速减少。2. 应用日志确认该批处理任务启动后未完成也未报错退出，连接一直保持。3. 该任务使用了20个并发连接执行子任务，每个连接都持有一个长事务，正好消耗了大量线程池线程。

### 修复措施

紧急终止异常长事务，修复应用代码，并考虑增加事务超时防护。

**修复操作**:

- 使用 `SELECT pg_terminate_backend(pid) FROM pg_stat_activity WHERE state='active' AND xact_start < now() - interval '30 min';` 批量终止长时间未完成的事务。
- 联系应用团队修复批处理程序，确保事务及时提交，并增加事务超时和异常回滚机制。
- 评估并设置 `idle_in_transaction_session_timeout` 参数，自动清理空闲时间过长的长事务连接。
