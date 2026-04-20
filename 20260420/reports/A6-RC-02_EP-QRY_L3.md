# 长事务持锁致线程池队列积压引发查询响应飙升

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `A6-RC-02_EP-QRY_L3` |
| 生成模式 | direct |
| 根因 | A6-RC-02 — 长事务未提交持续占用资源 |
| 表象入口 | OB-004 — 查询响应时间异常升高 |
| 入口组 | EP-QRY |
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
  - `thread_pool_attr` = `'16,2'`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| A6-RC-02 | RC | 长事务未提交持续占用资源 | root_cause |
| OB-013 | OB | 事务平均持续时间异常长 | intermediate |
| OB-010 | OB | 锁等待出现 | intermediate |
| OB-014 | OB | 线程池队列积压 | intermediate |
| OB-005 | OB | 语句长时间running无进展 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | surface |

### 因果边

- **A6-RC-02** → **OB-013**: 一个或多个事务长时间未提交，导致 `pg_stat_activity` 中 `state='idle in transaction'` 的事务持续时间远超正常业务水平，拉高了事务平均持续时间。
- **OB-013** → **OB-010**: 长事务持有表或行的锁（如 AccessShareLock, RowExclusiveLock）不释放，后续需要访问相同数据对象的查询或 DML 操作被阻塞，在 `pg_locks` 视图中出现等待关系。
- **OB-010** → **OB-014**: 大量查询因锁等待而无法快速完成，持续占用数据库连接和线程池中的工作线程。新的连接请求到达时，由于活跃线程数已达上限，新请求被迫在队列中等待，导致线程池队列积压。
- **OB-014** → **OB-005**: 队列中的查询请求需要等待前面的锁等待查询释放线程资源后才能被调度执行，因此在队列中长时间处于 `waiting` 状态，从应用角度看就是语句长时间 running 无进展。
- **OB-005** → **OB-004**: 大量查询在队列中等待或等待锁释放，导致整体查询响应时间（从客户端发起请求到收到响应的耗时）显著升高，触发应用超时告警和用户投诉。

## 误导假设

### 假设 1: A6-RC-03 — 内核bug致进程卡在系统调用

- 支持该假设的 OB: OB-005, OB-004
- 排除证据: 使用 `strace -p <pid>` 检查多个长时间运行的数据库后端进程，未发现进程卡在某个特定的系统调用（如 `poll`, `read`, `write`）上。同时，`dbe_perf.wait_events` 视图显示主要的等待事件为 `Lock` 和 `LWLock`，而非 `IO` 或 `IPC` 相关的系统调用等待，排除了内核bug导致进程卡住的假设。

## 诊断过程

### 告警触发 [T+0m]

DBA收到应用监控告警，显示核心交易接口平均响应时间从正常的50ms飙升至5秒以上，大量请求超时。用户开始投诉页面加载缓慢。

**观察到的现象**: OB-004

### 排查过程 [T+10m]

DBA登录主库，首先检查当前活动会话和系统负载。

**观察到的现象**: OB-013, OB-010, OB-005

**执行的命令**:

```sql
gsql -d postgres -c "SELECT count(*), state FROM pg_stat_activity WHERE pid <> pg_backend_pid() GROUP BY state;"
```

```sql
gsql -d postgres -c "SELECT * FROM dbe_perf.wait_events ORDER BY wait_count DESC LIMIT 5;"
```

```sql
gsql -d postgres -c "SELECT datname, usename, pid, state, query_start, xact_start, now()-xact_start as xact_duration, query FROM pg_stat_activity WHERE state = 'idle in transaction' AND now() - xact_start > interval '10 min' ORDER BY xact_start;"
```

```sql
top -b -n 1 | head -20
```

**关键发现**: 1. `pg_stat_activity` 中有超过20个会话状态为 `idle in transaction`，且事务开始时间（`xact_start`）在30分钟前。2. `dbe_perf.wait_events` 中 `Lock` 等待事件数量最高。3. CPU使用率正常（~30%），load average为8（机器为16核）。4. 发现多个运行中的查询状态为 `active`，但执行时间已超过1分钟，远超其平时毫秒级的执行时间。

**考虑的假设**: A6-RC-03, A6-RC-02
**排除的假设**: A6-RC-03 (通过strace检查未发现进程卡在系统调用)

### 根因确认 [T+25m]

进一步分析锁等待链和线程池状态，定位阻塞源头。

**确认根因**: A6-RC-02
**证据**: 1. 执行 `gsql -d postgres -c \"SELECT blocked_locks.pid AS blocked_pid, blocked_activity.query AS blocked_query, blocking_locks.pid AS blocking_pid, blocking_activity.query AS blocking_query, blocking_activity.xact_start AS blocking_xact_start FROM pg_catalog.pg_locks blocked_locks JOIN pg_catalog.pg_stat_activity blocked_activity ON blocked_locks.pid = blocked_activity.pid JOIN pg_catalog.pg_locks blocking_locks ON blocking_locks.locktype = blocked_locks.locktype AND blocking_locks.DATABASE IS NOT DISTINCT FROM blocked_locks.DATABASE AND blocking_locks.relation IS NOT DISTINCT FROM blocked_locks.relation AND blocking_locks.page IS NOT DISTINCT FROM blocked_locks.page AND blocking_locks.tuple IS NOT DISTINCT FROM blocked_locks.tuple AND blocking_locks.virtualxid IS NOT DISTINCT FROM blocked_locks.virtualxid AND blocking_locks.transactionid IS NOT DISTINCT FROM blocked_locks.transactionid AND blocking_locks.classid IS NOT DISTINCT FROM blocked_locks.classid AND blocking_locks.objid IS NOT DISTINCT FROM blocked_locks.objid AND blocking_locks.objsubid IS NOT DISTINCT FROM blocked_locks.objsubid AND blocking_locks.pid != blocked_locks.pid JOIN pg_catalog.pg_stat_activity blocking_activity ON blocking_locks.pid = blocking_activity.pid WHERE NOT blocked_locks.granted;\"`，发现阻塞链的源头是几个 `state='idle in transaction'` 且 `xact_duration` 超过30分钟的事务。2. 检查线程池：`gsql -d postgres -c \"SELECT * FROM pg_stat_threadpool;\"`，显示 `waiting_threads` 数量持续高位，`immediate_work_threads` 接近配置上限，确认线程池队列积压。阻塞链和线程池状态共同指向长事务是根本原因。

### 修复措施

终止阻塞源头长事务，并优化应用事务管理。

**修复操作**:

- 与业务方确认后，使用 `SELECT pg_terminate_backend(<blocking_pid>);` 终止了几个源头长事务的数据库连接。
- 立即观察到线程池队列清空，被阻塞的查询迅速完成，应用响应时间恢复正常。
- 后续与开发团队沟通，排查应用代码中为何开启事务后未及时提交/回滚，并建议为事务操作增加超时控制。
