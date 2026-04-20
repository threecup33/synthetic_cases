# 长事务持锁导致业务查询大面积超时

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `B3-RC-01_EP-QRY_L2` |
| 生成模式 | direct |
| 根因 | B3-RC-01 — 长事务未及时提交持锁 |
| 表象入口 | OB-004 — 查询响应时间异常升高 |
| 入口组 | EP-QRY |
| 复杂度等级 | L1 (score=4) |
| 链路深度 | 3 |
| 涉及 OB 数 | 3 |
| 误导假设数 | 0 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 主备
- 节点数: 3
- 数据库版本: openGauss 5.0.0
- 关键配置:
  - `lock_timeout` = `1min`
  - `max_connections` = `1000`
  - `shared_buffers` = `8GB`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| B3-RC-01 | RC | 长事务未及时提交持锁 | root_cause |
| OB-010 | OB | 锁等待出现 | intermediate |
| OB-005 | OB | 语句长时间running无进展 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | surface |

### 因果边

- **B3-RC-01** → **OB-010**: 一个长时间运行且未提交的事务持有了表上的AccessExclusiveLock，阻塞了后续所有需要获取该表共享锁（如AccessShareLock）的查询，导致锁等待队列形成。
- **OB-010** → **OB-005**: 被阻塞的查询会话在pg_stat_activity中状态显示为‘active’，但实际在等待锁资源，因此长时间处于‘running’状态却没有任何执行进展。
- **OB-005** → **OB-004**: 大量查询因等待锁而长时间挂起，无法返回结果，从应用端感知到的就是查询响应时间（RT）异常升高，最终触发应用超时或用户投诉。

## 诊断过程

### 告警触发 [T+0m]

业务监控系统告警，多个核心应用的数据库查询响应时间（P99）从平时的毫秒级飙升至分钟级，大量请求超时，用户投诉无法正常使用系统。

**观察到的现象**: OB-004

### 排查过程 [T+5m]

DBA登录主库，首先检查数据库整体负载和活动会话。

**观察到的现象**: OB-005, OB-010

**执行的命令**:

```sql
gsql -d postgres -c "SELECT pid, usename, application_name, state, query, query_start, now()-query_start as duration FROM pg_stat_activity WHERE state != 'idle' ORDER BY duration DESC LIMIT 20;"
```

```sql
gsql -d postgres -c "SELECT * FROM dbe_perf.wait_events WHERE wait_event = 'lock' ORDER BY wait_count DESC LIMIT 10;"
```

**关键发现**: 发现大量会话状态为‘active’，但执行时间（duration）已超过数分钟，查询语句均为对某几张核心业务表的SELECT操作。wait_events视图显示‘relation’类型的锁等待事件计数激增。

**考虑的假设**: B1-RC-01, B1-RC-02, B3-RC-01
**排除的假设**: B1-RC-01 (缺少必要索引)：检查相关表的索引情况，发现索引均存在且状态正常。, B1-RC-02 (统计信息滞后)：手动执行ANALYZE后，问题依旧，排除此原因。

### 根因确认 [T+15m]

进一步排查锁等待的源头。

**执行的命令**:

```sql
gsql -d postgres -c "SELECT pg_blocking_pids(pid) as blocking_pids, pid as blocked_pid, usename, query FROM pg_stat_activity WHERE state = 'active' AND wait_event_type = 'Lock';"
```

```sql
gsql -d postgres -c "SELECT locktype, relation::regclass, mode, granted, pid, query FROM pg_locks l JOIN pg_stat_activity a ON l.pid = a.pid WHERE relation = 'core_order'::regclass AND mode = 'AccessExclusiveLock';"
```

```sql
gsql -d postgres -c "SELECT xact_start, query_start, state_change, state, query FROM pg_stat_activity WHERE pid = <blocking_pid>;"
```

**确认根因**: B3-RC-01
**证据**: 锁分析显示，所有被阻塞的会话都在等待核心表‘core_order’上的AccessShareLock。进一步查询发现，一个PID为‘12345’的会话持有了该表的AccessExclusiveLock，且其事务开始时间（xact_start）在2小时前，查询是一个未提交的批量数据维护操作（如UPDATE ... WHERE ...）。该长事务是锁争用的根源。

### 修复措施

与业务方确认后，终止该长事务以立即恢复业务，并制定规范防止问题复发。

**修复操作**:

- 使用命令 `SELECT pg_terminate_backend(12345);` 终止阻塞源头会话。
- 观察锁等待链解除，业务查询响应时间迅速恢复正常。
- 与开发团队沟通，规范大数据量运维操作必须分批执行、及时提交，并考虑在业务低峰期执行。
- 评估并设置合适的 `idle_in_transaction_session_timeout` 参数，自动终止空闲过长的会话。
