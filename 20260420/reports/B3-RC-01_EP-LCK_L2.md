# 长事务持锁引发连锁反应：锁超时与死锁日志频发

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `B3-RC-01_EP-LCK_L2` |
| 生成模式 | direct |
| 根因 | B3-RC-01 — 长事务未及时提交持锁 |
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
  - `lock_timeout` = `1min`
  - `deadlock_timeout` = `1s`
  - `max_connections` = `500`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| B3-RC-01 | RC | 长事务未及时提交持锁 | root_cause |
| OB-010 | OB | 锁等待出现 | intermediate |
| OB-012 | OB | 锁等待时间超过lock_timeout | intermediate |
| OB-011 | OB | 死锁日志出现 | surface |

### 因果边

- **B3-RC-01** → **OB-010**: 一个长事务（例如，应用BUG导致的事务未提交）长时间持有对关键业务表的行级锁（如FOR UPDATE）。后续并发的事务尝试更新或删除同一行数据时，必须等待该锁被释放，从而产生锁等待。
- **OB-010** → **OB-012**: 由于长事务持续不提交，锁等待时间不断累积。当等待时间超过数据库配置的 lock_timeout（例如默认的1分钟）时，等待的事务会被强制取消，并抛出超时错误。这导致应用端感知到查询失败或响应时间异常。
- **OB-012** → **OB-011**: 应用在收到锁超时错误后，通常会重试事务。在重试过程中，多个事务可能以不同的顺序尝试获取同一批资源的锁。当它们互相等待对方持有的锁，且锁等待超时机制未能及时中断所有循环时，数据库的死锁检测器（deadlock_timeout后触发）会发现循环依赖并主动中断其中一个事务，在pg_log中生成死锁日志。

## 诊断过程

### 告警触发 [T+0m]

DBA收到应用告警，多个业务接口出现‘Lock wait timeout’错误。同时，检查数据库主节点pg_log目录，发现近期频繁出现‘deadlock detected’日志。

**观察到的现象**: OB-011

### 排查过程 [T+5m]

首先连接到数据库，检查当前的锁等待情况和活动事务。

**观察到的现象**: OB-010, OB-012

**执行的命令**:

```sql
gsql -d postgres -p 5432 -c "SELECT pid, state, query_start, xact_start, query FROM dbe_perf.session_stat WHERE state = 'active' ORDER BY xact_start ASC LIMIT 10;"
```

```sql
gsql -d postgres -p 5432 -c "SELECT locktype, relation::regclass, pid, mode, granted, fastpath FROM pg_locks WHERE NOT granted ORDER BY pid;"
```

```sql
gsql -d postgres -p 5432 -c "SELECT w.query as waiting_query, w.pid as w_pid, w.xact_start as w_xact_start, l.query as locking_query, l.pid as l_pid, l.xact_start as l_xact_start FROM dbe_perf.session_stat w JOIN pg_locks lw ON w.pid = lw.pid AND NOT lw.granted JOIN pg_locks ll ON lw.relation = ll.relation AND lw.locktype = ll.locktype AND ll.granted JOIN dbe_perf.session_stat l ON ll.pid = l.pid WHERE w.pid <> l.pid;"
```

**关键发现**: 发现一个PID为 10086 的会话，其事务开始时间（xact_start）远早于其他会话（已持续超过2小时），状态为‘idle in transaction’。该会话持有对表‘orders’中特定行的‘RowExclusiveLock’。大量其他会话（PID 20001, 20002等）正在等待获取同一行的锁，状态为‘active’，且等待时间已接近 lock_timeout。

**考虑的假设**: B3-RC-03, B3-RC-01
**排除的假设**: B3-RC-03：锁获取顺序不一致致死锁。虽然最终出现了死锁日志，但初步调查显示，所有当前阻塞链的源头都是同一个长事务（PID 10086），并非典型的多个事务交叉持锁形成的环路，因此先排查长事务。

### 根因确认 [T+20m]

进一步定位长事务的来源和内容。

**确认根因**: B3-RC-01
**证据**: 1. 查询长事务的最后执行语句：`SELECT query FROM dbe_perf.session_stat WHERE pid = 10086;`，显示为 `UPDATE orders SET status = 'PROCESSING' WHERE order_id = 12345;`。
2. 与应用团队确认，该订单处理模块存在BUG：在调用数据库执行此UPDATE后，应用逻辑复杂，在某些异常分支下未执行COMMIT或ROLLBACK，导致事务在数据库端一直处于打开状态，持有着行锁。
3. 该订单是热点订单，后续所有针对此订单的状态更新操作（由其他并发请求触发）都被该长事务阻塞，引发连锁锁等待和超时。超时后应用重试，在重试的竞争过程中，偶尔形成了不同会话间的锁循环等待，进而触发死锁检测并记录日志。

### 修复措施

紧急终止长事务，并推动应用修复。

**修复操作**:

- 在确认该长事务可以终止后，执行命令：`SELECT pg_terminate_backend(10086);`。
- 命令执行后，立即观察到所有等待PID 10086锁的会话状态变为‘idle’，并很快结束，系统锁等待消失。
- 将问题根因（应用事务未及时提交）及PID、SQL语句信息反馈给应用开发团队，推动修复相关代码逻辑，确保事务边界正确。
- 建议业务方对类似热点数据操作增加事务超时控制或使用更细粒度的锁策略。
