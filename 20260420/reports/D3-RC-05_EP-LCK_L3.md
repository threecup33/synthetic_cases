# 因 statement_timeout 过短引发连锁反应，最终导致死锁日志频报

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `D3-RC-05_EP-LCK_L3` |
| 生成模式 | direct |
| 根因 | D3-RC-05 — 资源限制触发（statement_timeout/memory limit） |
| 表象入口 | OB-011 — 死锁日志出现 |
| 入口组 | EP-LCK |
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
  - `lock_timeout` = `30s`
  - `statement_timeout` = `0 (数据库默认未设置)`
  - `deadlock_timeout` = `1s`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| D3-RC-05 | RC | 资源限制触发（statement_timeout/memory limit） | root_cause |
| OB-005 | OB | 语句长时间running无进展 | intermediate |
| OB-010 | OB | 锁等待出现 | intermediate |
| OB-012 | OB | 锁等待时间超过lock_timeout | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | intermediate |
| OB-011 | OB | 死锁日志出现 | surface |

### 因果边

- **D3-RC-05** → **OB-005**: 应用端设置了过低的 statement_timeout（如 5s），而一个复杂的报表查询（涉及多张大表关联和聚合）在业务高峰期的执行时间超过了此限制，导致查询在未完成时被强制中断。
- **OB-005** → **OB-010**: 被 statement_timeout 中断的查询，其事务可能未完全回滚，仍持有部分行锁或表锁。后续对该表进行更新的并发事务（如订单状态更新）尝试获取冲突锁，被阻塞，形成锁等待。
- **OB-010** → **OB-012**: 锁等待的事务由于等待时间过长，超过了数据库层面配置的 lock_timeout（如 30s），导致这些等待事务被数据库主动取消，并释放其已持有的锁。
- **OB-012** → **OB-004**: 大量事务因 lock_timeout 被取消，应用端收到报错后快速重试。重试的事务与新的并发事务交织，导致对相同数据块的访问模式变得混乱且低效，整体查询响应时间被拉高。
- **OB-004** → **OB-011**: 在高并发和混乱的锁请求顺序下，两个或多个事务形成了循环等待资源（如多行数据）的局面。由于每个事务都在等待对方释放锁，且锁等待已被超时机制部分清理，但在新的重试周期中形成了标准的死锁条件，被数据库死锁检测器发现并记录日志。

## 误导假设

### 假设 1: D3-RC-01 — 

- 支持该假设的 OB: OB-011
- 排除证据: DBA 检查了 pg_hba.conf 和应用连接串，确认连接权限正确。进一步查询 pg_stat_activity，发现死锁涉及的所有会话均使用同一个具有完整 DML 权限的数据库角色连接，且死锁日志中未包含任何权限错误（如 'permission denied'）。同时，在测试环境使用相同权限的账号可以成功执行死锁语句中的 SQL，排除了权限问题。

## 诊断过程

### 告警触发 [T+0m]

监控平台告警显示数据库主节点 pg_log 中频繁出现 'deadlock detected' 错误日志。应用日志也反馈部分订单更新操作间歇性失败，报错信息包含 'deadlock'。

**观察到的现象**: OB-011

### 排查过程 [T+10m]

DBA 登录主库，首先检查当前锁和等待情况。

**观察到的现象**: OB-010, OB-005

**执行的命令**:

```sql
gsql -d postgres -c "SELECT pid, locktype, relation::regclass, mode, granted, fastpath FROM pg_locks WHERE NOT granted;"
```

```sql
gsql -d postgres -c "SELECT pid, query, state, wait_event_type, wait_event FROM dbe_perf.session_stat_activity WHERE state='active';"
```

```sql
gsql -d postgres -c "SELECT pg_read_file(pg_current_logfile()) WHERE pg_read_file(pg_current_logfile()) LIKE '%deadlock%' LIMIT 5;"
```

**关键发现**: 发现多个会话在等待行锁。pg_stat_activity 显示有长时间运行的复杂查询。死锁日志分析表明，死锁涉及一个 SELECT ... FOR UPDATE 查询和多个 UPDATE 语句，争抢 `orders` 和 `order_items` 表的相同行。

**考虑的假设**: D3-RC-01, B2-RC-01, D3-RC-05
**排除的假设**: D3-RC-01 (权限配置错误) - 证据见 red_herrings。B2-RC-01 (等待行锁) - 是现象，但不是根本原因，需要探究为何会形成如此多且持久的行锁等待。

### 根因确认 [T+40m]

深入分析长时间运行查询和锁超时日志。

**确认根因**: D3-RC-05
**证据**: 1. 与应用团队确认，其 JDBC 连接池配置了 `statement_timeout=5s`。2. 在 pg_log 中，死锁发生前频繁出现 `'canceling statement due to statement timeout'` 的日志，且 PID 与后续死锁日志中涉及的复杂查询会话 PID 一致。3. 查询 `dbe_perf.statement` 视图，确认该复杂查询在业务高峰时段的平均执行时间超过 10s，远高于应用设置的 5s 超时。4. 结合锁超时日志(`lock timeout`)，还原出事件链：复杂查询超时中断 -> 持有锁未及时释放 -> 引发其他事务锁等待 -> 锁等待超时 -> 事务回滚重试 -> 并发时序混乱 -> 死锁。

### 修复措施

调整应用端 statement_timeout 参数，并优化问题查询。

**修复操作**:

- 协调应用团队，将报表类复杂查询的 JDBC 连接池 `statement_timeout` 从 5s 调整为 60s，或为这类查询使用独立的、超时更长的连接池。
- 在数据库层面，对引发问题的复杂报表 SQL 进行优化，例如增加缺失索引、将部分实时计算改为预聚合。
- 短期缓解：在业务低峰期，手动终止持有锁的残留会话：`SELECT pg_terminate_backend(pid) FROM pg_locks WHERE NOT granted AND pid IN (SELECT pid FROM dbe_perf.session_stat_activity WHERE state='idle in transaction');`
