# 因 statement_timeout 设置过短引发的连锁反应与假性死锁

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `D3-RC-05_EP-LCK_L2` |
| 生成模式 | direct |
| 根因 | D3-RC-05 — 资源限制触发（statement_timeout/memory limit） |
| 表象入口 | OB-011 — 死锁日志出现 |
| 入口组 | EP-LCK |
| 复杂度等级 | L2 (score=4) |
| 链路深度 | 3 |
| 涉及 OB 数 | 3 |
| 误导假设数 | 0 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 主备
- 节点数: 2
- 数据库版本: openGauss 5.0.0
- 关键配置:
  - `max_connections` = `500`
  - `shared_buffers` = `16GB`
  - `work_mem` = `64MB`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| D3-RC-05 | RC | 资源限制触发（statement_timeout/memory limit） | root_cause |
| OB-005 | OB | 语句长时间running无进展 | intermediate |
| OB-012 | OB | 锁等待时间超过lock_timeout | intermediate |
| OB-011 | OB | 死锁日志出现 | surface |

### 因果边

- **D3-RC-05** → **OB-005**: 数据库全局参数 `statement_timeout` 被设置为一个极短的值（如 1s）。当应用执行一个复杂查询或批量更新时，其执行时间很容易超过此阈值，导致该语句被强制中断。然而，在 GaussDB/openGauss 中，某些复杂事务在收到中断信号时，需要完成当前子操作（如释放已获取的行锁）才能退出，这会导致事务在 `pg_stat_activity` 中长时间显示为 `active` 但实际已停止执行。
- **OB-005** → **OB-012**: 被 `statement_timeout` 中断的事务（T1）若已持有某些行锁，其清理过程可能被阻塞或延迟。此时，另一个并发事务（T2）尝试更新被 T1 锁定的行，便会进入锁等待状态。由于 T1 处于清理停滞状态，锁无法及时释放，导致 T2 的等待时间超过了另一个数据库参数 `lock_timeout` 的设置，触发了锁等待超时错误。
- **OB-012** → **OB-011**: 当 T2 因 `lock_timeout` 而被强制回滚时，它会释放其可能已经持有的其他锁。如果此时存在第三个事务（T3），其锁获取顺序与 T1、T2 形成循环依赖（例如 T1锁A等B，T2锁B等C，T3锁C等A），T2 的回滚和释放锁的动作可能瞬间打破僵局，但也可能恰好暴露出这个循环依赖，使得数据库的死锁检测器（deadlock detector）能够识别并报告死锁，在日志中生成 `deadlock detected` 错误信息。

## 诊断过程

### 告警触发 [T+0m]

应用监控告警显示大量数据库操作失败，错误信息包含 `deadlock detected`。DBA 检查主库的 `pg_log` 目录，发现近期日志中频繁出现死锁报告。

**观察到的现象**: OB-011

### 排查过程 [T+10m]

DBA 首先连接数据库，检查当前活动会话和锁等待情况，试图定位死锁涉及的事务和对象。

**观察到的现象**: OB-005, OB-010

**执行的命令**:

```sql
gsql -d postgres -c "SELECT pid, usename, application_name, state, query, query_start FROM pg_stat_activity WHERE state != 'idle' ORDER BY query_start;"
```

```sql
gsql -d postgres -c "SELECT locktype, database, relation::regclass, pid, mode, granted, fastpath FROM pg_locks WHERE pid IN (SELECT pid FROM pg_stat_activity WHERE state != 'idle') ORDER BY pid;"
```

```sql
gsql -d postgres -c "SELECT w1.pid AS waiting_pid, w1.usename AS waiting_user, w1.query AS waiting_query, w2.pid AS blocking_pid, w2.usename AS blocking_user, w2.query AS blocking_query FROM pg_stat_activity w1 JOIN pg_locks l1 ON w1.pid = l1.pid AND NOT l1.granted JOIN pg_locks l2 ON l1.relation = l2.relation AND l1.locktype = l2.locktype AND l1.pid != l2.pid JOIN pg_stat_activity w2 ON l2.pid = w2.pid AND l2.granted WHERE w2.pid IN (SELECT pid FROM pg_stat_activity WHERE state != 'idle');"
```

**关键发现**: 发现多个会话状态为 `active`，但 `query_start` 时间很早，查询语句却是一些本应很快完成的简单UPDATE。同时，锁查询显示存在大量的行锁等待。阻塞链查询显示，一些被阻塞的会话正在等待由那些“长时间active”的会话持有的锁。

**考虑的假设**: B2-RC-01, B3-RC-01
**排除的假设**: B2-RC-01 (等待行锁被其他事务阻塞)：确实存在锁等待，但需要找到源头事务长时间持锁的原因。B3-RC-01 (长事务未及时提交持锁)：检查 `pg_stat_activity` 中疑似源头事务的 `xact_start`，发现其事务开始时间并不长，与‘长事务’特征不符。

### 根因确认 [T+25m]

DBA 深入分析那些“长时间active”的源头会话。通过检查其最近执行的语句和数据库参数，发现了关键配置。

**确认根因**: D3-RC-05
**证据**: 执行 `gsql -d postgres -c 'SHOW statement_timeout;'` 和 `gsql -d postgres -c 'SHOW lock_timeout;'`。发现 `statement_timeout` 被设置为 `1s`，`lock_timeout` 设置为 `5s`。结合应用日志，发现源头会话最初执行的是一个涉及多表关联和大量数据更新的批处理作业（预计耗时>30s）。该作业在启动约1秒后触发了 `statement_timeout` 并被取消。但在 `pg_stat_activity` 中，该会话状态仍为 `active`，且持有部分行锁未释放。这导致了后续会话的锁等待和超时，连锁反应最终触发了死锁检测。根本原因是 `statement_timeout` 设置过短，与业务SQL执行时间不匹配，导致事务异常终止后的清理过程引发了一系列副作用。

### 修复措施

调整超时参数，并优化应用SQL。

**修复操作**:

- 与业务侧评估后，使用 `gsql` 执行 `ALTER SYSTEM SET statement_timeout TO '300s';` 将语句超时调整为更合理的值。
- 在应用层面，对特定的批处理作业会话使用 `SET LOCAL statement_timeout = 0;` 在事务内禁用超时。
- 建议开发优化该批处理作业的SQL，考虑分批执行或增加索引以减少单次执行时间。
- 重启因锁等待和超时而僵住的应用程序会话。
