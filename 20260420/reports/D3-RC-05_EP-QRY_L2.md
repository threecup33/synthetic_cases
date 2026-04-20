# 因 statement_timeout 中断事务持锁未释，引发连锁锁等待超时致查询响应飙升

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `D3-RC-05_EP-QRY_L2` |
| 生成模式 | direct |
| 根因 | D3-RC-05 — 资源限制触发（statement_timeout/memory limit） |
| 表象入口 | OB-004 — 查询响应时间异常升高 |
| 入口组 | EP-QRY |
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
  - `statement_timeout` = `30s`
  - `lock_timeout` = `1min`
  - `max_connections` = `500`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| D3-RC-05 | RC | 资源限制触发（statement_timeout/memory limit） | root_cause |
| OB-005 | OB | 语句长时间running无进展 | intermediate |
| OB-012 | OB | 锁等待时间超过lock_timeout | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | surface |

### 因果边

- **D3-RC-05** → **OB-005**: 一个长事务因执行复杂查询而长时间运行，触发了其自身的 statement_timeout 限制，导致事务被强制中断。然而，在 GaussDB 中，如果事务在持有锁（如 AccessExclusiveLock）时被 statement_timeout 中断，该锁可能不会立即释放，事务会进入一个清理状态，但其持有的锁仍会阻塞其他会话。
- **OB-005** → **OB-012**: 由于被 statement_timeout 中断的事务持有的锁未及时释放，后续尝试访问相同对象的查询会话会进入锁等待状态。这些会话的等待时间会持续累积，最终超过数据库配置的 lock_timeout 参数值。
- **OB-012** → **OB-004**: 大量查询会话因等待锁超时（lock_timeout）而被强制取消，从应用视角看，这些查询要么失败，要么在重试机制下表现为响应时间极长（从发起请求到最终失败或成功的时间远超正常值），导致整体查询响应时间异常升高。

## 诊断过程

### 告警触发 [T+0m]

应用监控告警显示，核心交易系统的数据库查询平均响应时间从平时的50ms飙升至超过5秒，大量用户操作超时。通过 gsql 连接到数据库，执行简单查询也感觉卡顿。

**观察到的现象**: OB-004

### 排查过程 [T+5m]

首先检查数据库活动会话和锁等待情况。

**观察到的现象**: OB-005, OB-012

**执行的命令**:

```sql
gsql -d postgres -c "SELECT pid, usename, application_name, state, query, now() - xact_start AS xact_duration FROM pg_stat_activity WHERE state NOT LIKE 'idle%' ORDER BY xact_duration DESC LIMIT 10;"
```

```sql
gsql -d postgres -c "SELECT w.pid AS waiting_pid, w.query AS waiting_query, l.pid AS blocking_pid, l.query AS blocking_query, l.mode AS lock_mode, l.granted, now() - w.query_start AS wait_duration FROM dbe_perf.waiting_locks w JOIN dbe_perf.locks l ON w.lockid = l.lockid AND w.pid != l.pid WHERE NOT l.granted;"
```

```sql
gsql -d postgres -c "SELECT * FROM pg_catalog.pg_locks WHERE NOT granted;"
```

**关键发现**: 发现大量会话（waiting_pid）在等待 AccessExclusiveLock，被同一个阻塞会话（blocking_pid，例如 pid=7890）持有。阻塞会话的状态为 'active'，但其查询字段显示为 '<command string not enabled>' 或为空，且事务持续时间（xact_duration）已超过30分钟。等待会话的等待时间（wait_duration）已接近或超过1分钟。

**考虑的假设**: B2-RC-01, B3-RC-01
**排除的假设**: B2-RC-01（等待行锁被其他事务阻塞）: 检查锁类型为 AccessExclusiveLock，是对象级锁，而非行锁。, B3-RC-01（长事务未及时提交持锁）: 阻塞会话事务持续时间长，但查询内容为空，不像是业务主动发起的未提交长事务。

### 根因确认 [T+20m]

深入分析阻塞会话的历史和数据库日志。

**确认根因**: D3-RC-05
**证据**: 1. 查询阻塞会话（pid=7890）更详细的历史信息：`gsql -d postgres -c "SELECT * FROM dbe_perf.session_history WHERE thread_id = 7890 ORDER BY start_time DESC LIMIT 5;"` 发现该会话约在35分钟前执行过一个复杂的多表关联分析查询。
2. 检查数据库日志（$GAUSSLOG/pg_log/dn_*/postgresql-*.log），发现关键条目：`[2024-11-27 10:05:22.789 CST][7890][][gsql]LOG: canceling statement due to statement timeout`，时间点与阻塞开始时间吻合。
3. 结合日志和会话状态，根因是：pid=7890的会话执行复杂查询，在30秒时触发了`statement_timeout`被取消。但该查询在执行过程中为修改表结构（如添加列默认值）获取了AccessExclusiveLock。查询被取消后，事务进入中断清理流程，但持有的AccessExclusiveLock未能立即释放，导致后续所有需要访问该表的会话（即使是读操作）全部被阻塞。这些被阻塞的会话在等待1分钟（`lock_timeout`）后超时失败，应用重试或报错，宏观上表现为查询响应时间异常升高。

### 修复措施

终止持锁的残留会话，并评估参数配置。

**修复操作**:

- 使用超级用户连接，强制终止阻塞进程：`gsql -d postgres -c "SELECT pg_terminate_backend(7890);"`。执行后观察，锁等待链解除，应用响应时间迅速恢复正常。
- 评估业务查询模式，将涉及DDL或长时间持有排他锁的操作与高频查询业务在时间上隔离。
- 审慎评估`statement_timeout`和`lock_timeout`的配置值，对于可能持有排他锁的操作，考虑在会话级别设置更长的超时或单独处理，避免因超时中断导致锁残留。同时，考虑启用`lockwait_timeout`或类似机制来更精细地控制锁等待行为。
