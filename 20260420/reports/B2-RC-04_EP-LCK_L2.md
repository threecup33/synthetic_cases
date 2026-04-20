# 存储过程死循环引发锁等待超时及死锁日志告警

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `B2-RC-04_EP-LCK_L2` |
| 生成模式 | direct |
| 根因 | B2-RC-04 — 函数/存储过程内部死循环 |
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
  - `lock_timeout` = `2s`
  - `deadlock_timeout` = `1s`
  - `max_connections` = `500`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| B2-RC-04 | RC | 函数/存储过程内部死循环 | root_cause |
| OB-005 | OB | 语句长时间running无进展 | intermediate |
| OB-012 | OB | 锁等待时间超过lock_timeout | intermediate |
| OB-011 | OB | 死锁日志出现 | surface |

### 因果边

- **B2-RC-04** → **OB-005**: 应用调用了一个包含死循环逻辑的存储过程。该存储过程在循环中不断执行UPDATE操作，由于循环条件永远为真，导致该会话的SQL语句持续运行，无法完成。
- **OB-005** → **OB-012**: 该死循环存储过程持有了某些数据行的行锁（例如，在循环中更新了特定行）。其他并发事务尝试更新或删除这些被锁定的行时，会进入等待状态。由于持有锁的事务（死循环）永不提交，等待时间最终超过了数据库配置的lock_timeout参数，触发了锁等待超时。
- **OB-012** → **OB-011**: 当多个并发事务因等待死循环持有的锁而超时（lock_timeout）后，数据库的死锁检测机制（deadlock_timeout）会被触发。在检测过程中，数据库发现这些等待超时的事务之间可能存在循环等待资源（尽管根本原因是同一个死循环会话），从而在日志中记录死锁检测信息，尽管根本原因是一个会话持锁不释放。

## 诊断过程

### 告警触发 [T+0m]

监控系统告警显示数据库主节点pg_log目录下出现死锁日志条目。应用日志也反馈部分交易出现‘deadlock detected’错误，导致业务操作失败。

**观察到的现象**: OB-011

### 排查过程 [T+5m]

DBA登录主库，首先检查当前的锁等待情况和活跃会话。

**观察到的现象**: OB-005, OB-012

**执行的命令**:

```sql
gsql -d postgres -c "SELECT pid, usename, application_name, state, query, query_start, now()-query_start as duration FROM pg_stat_activity WHERE state='active' ORDER BY duration DESC LIMIT 10;"
```

```sql
gsql -d postgres -c "SELECT w.pid as waiting_pid, w.query as waiting_query, b.pid as blocking_pid, b.query as blocking_query, b.query_start as blocking_start, now()-b.query_start as blocking_duration FROM dbe_perf.waiting w JOIN dbe_perf.threads b ON w.pid != b.pid AND w.node_name = b.node_name AND w.sessionid = b.sessionid WHERE w.wait_status='acquire lock' AND b.wait_status='acquire lock' AND w.locktag = b.locktag AND w.granted='f' AND b.granted='t';"
```

**关键发现**: 发现一个会话（pid=7890）的查询状态为‘active’，持续时间已超过30分钟，其执行的SQL是一个存储过程调用 `CALL proc_batch_adjust()；`。同时，有多个其他会话在等待与pid=7890相关的锁，且等待时间已超过2秒。

**考虑的假设**: B2-RC-01, B3-RC-01
**排除的假设**: B2-RC-01：虽然存在锁等待，但阻塞源（pid=7890）并非普通的行锁竞争，而是一个长时间运行的存储过程，不符合典型的短事务持锁场景。, B3-RC-01：长事务持锁是现象，但需要解释为何这个‘事务’如此之长且不结束。

### 根因确认 [T+25m]

为了探究pid=7890长时间运行的原因，DBA检查了该存储过程的定义，并尝试分析其执行逻辑。

**确认根因**: B2-RC-04
**证据**: 使用gsql查看存储过程定义：`\sf proc_batch_adjust`。发现过程中存在一个基于游标的循环更新逻辑，但循环退出条件 `EXIT WHEN v_cursor%NOTFOUND;` 被错误地放置在了循环内数据操作之后，且循环内没有修改游标提取条件。结合应用日志发现，本次调用传入的参数导致游标结果集为空，但循环条件 `v_cursor%FOUND` 在第一次提取后仍为NULL（未定义），在某些逻辑判断下可能被误认为TRUE，导致进入无限循环，不断执行循环体内的UPDATE语句。通过 `SELECT pg_terminate_backend(7890);` 终止该会话后，所有锁等待立即消失，系统恢复正常，验证了该会话是唯一阻塞源。

### 修复措施

修复存储过程的逻辑错误，并处理异常会话。

**修复操作**:

- 1. 在业务低峰期，使用 `SELECT pg_terminate_backend(7890);` 强制终止陷入死循环的数据库会话，立即解除阻塞。
- 2. 联系开发人员，修复 `proc_batch_adjust` 存储过程的逻辑：确保循环退出条件判断正确，并在游标打开后立即进行 `%FOUND` 或 `%NOTFOUND` 的判断，避免空游标导致的逻辑歧义。增加异常处理模块。
- 3. 将修复后的存储过程在测试环境充分验证后，于变更窗口重新部署至生产库。
- 4. 建议应用侧对调用此类批处理存储过程的操作增加执行超时控制。
