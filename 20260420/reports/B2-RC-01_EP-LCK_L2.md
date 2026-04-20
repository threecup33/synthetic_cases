# 批量订单更新引发行锁竞争与死锁日志告警

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `B2-RC-01_EP-LCK_L2` |
| 生成模式 | direct |
| 根因 | B2-RC-01 — 等待行锁被其他事务阻塞 |
| 表象入口 | OB-011 — 死锁日志出现 |
| 入口组 | EP-LCK |
| 复杂度等级 | L1 (score=4) |
| 链路深度 | 3 |
| 涉及 OB 数 | 3 |
| 误导假设数 | 0 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 主备
- 节点数: 2
- 数据库版本: openGauss 5.0.0
- 关键配置:
  - `lock_timeout` = `0`
  - `deadlock_timeout` = `1s`
  - `max_connections` = `500`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| B2-RC-01 | RC | 等待行锁被其他事务阻塞 | root_cause |
| OB-010 | OB | 锁等待出现 | intermediate |
| OB-012 | OB | 锁等待时间超过lock_timeout | intermediate |
| OB-011 | OB | 死锁日志出现 | surface |

### 因果边

- **B2-RC-01** → **OB-010**: 一个事务（T1）更新了某行数据并持有行锁（RowExclusiveLock），另一个事务（T2）尝试更新同一行数据，由于锁冲突，T2进入等待状态，在pg_stat_activity中显示为waiting=true，并在pg_locks中显示granted=false。
- **OB-010** → **OB-012**: 持有锁的事务（T1）由于业务逻辑复杂或外部依赖，长时间未提交或回滚，导致等待锁的事务（T2）的等待时间持续累积。当等待时间超过数据库参数lock_timeout（例如默认的0，即无限等待）或应用层设置的超时时间时，便触发了超时现象。
- **OB-012** → **OB-011**: 当锁等待超时后，数据库会主动中断等待事务（T2）以解除僵局。在GaussDB/openGauss中，这种因锁超时而被强制中断的行为，会在数据库日志（pg_log）中记录一条类似于“deadlock detected”或“canceling statement due to lock timeout”的ERROR级别日志，标识为一次死锁或锁超时事件。

## 诊断过程

### 告警触发 [T+0m]

监控系统告警，显示数据库主节点日志中出现大量“ERROR: deadlock detected”错误。应用侧反馈部分订单更新接口响应超时或报错。

**观察到的现象**: OB-011

### 排查过程 [T+5m]

DBA登录主库，首先检查当前活动会话和锁信息。

**观察到的现象**: OB-010, OB-011

**执行的命令**:

```sql
gsql -d postgres -c "SELECT pid, usename, application_name, state, query, wait_event_type, wait_event FROM pg_stat_activity WHERE state = 'active' AND wait_event_type IS NOT NULL;"
```

```sql
gsql -d postgres -c "SELECT locktype, database, relation::regclass, pid, mode, granted FROM pg_locks WHERE mode LIKE '%Exclusive%' OR mode = 'ShareRowExclusiveLock' AND granted = false;"
```

```sql
gsql -d postgres -c "SELECT pg_current_xlog_location();"
```

```sql
tail -100 /gaussdb/data/pg_log/postgresql-$(date +%Y-%m-%d)_*.log | grep -A5 -B5 "deadlock detected"
```

**关键发现**: 1. 发现多个会话状态为‘active’且wait_event_type为‘Lock’。2. 在pg_locks中发现多个会话在等待‘RowExclusiveLock’锁，且锁定的关系是同一张订单表（orders）。3. 日志中死锁信息显示，冲突涉及对orders表同一行（例如order_id=1001）的更新操作。多个事务互相等待对方持有的锁，最终因deadlock_timeout触发而记录死锁日志并回滚其中一个事务。

**考虑的假设**: B2-RC-02, B2-RC-01
**排除的假设**: B2-RC-02：存储子系统被并发任务挤占致I/O排队。排除证据：通过`iostat -x 1`观察磁盘I/O等待时间（await）和利用率（%util）均在正常范围内，且pg_stat_activity中会话的wait_event_type是‘Lock’而非‘IO’或‘DataFileRead’。

### 根因确认 [T+15m]

进一步分析应用逻辑和SQL模式，定位锁竞争源头。

**确认根因**: B2-RC-01
**证据**: 1. 分析应用代码发现，一个后台批量处理作业（Job-A）正在顺序遍历并更新orders表中状态为‘pending’的订单。2. 同时，一个用户请求（Request-B）尝试修改其某个特定订单（例如order_id=1001）的收货地址。3. 当Job-A的事务先更新到order_id=1001并持有该行锁后，Request-B的事务尝试更新同一行，被阻塞（OB-010）。4. 由于Job-A是一个长事务（需要更新数千行），Request-B的等待时间超过了应用连接池配置的事务超时时间（30秒），应用端发起取消。5. 在数据库层面，这个取消请求试图中断Request-B的等待，但在复杂场景下可能与其他正在形成的锁依赖环相互作用，被数据库死锁检测机制判定为死锁风险，从而记录死锁日志（OB-011）。根本原因是两个业务逻辑对同一行数据的更新操作产生了行锁竞争，且其中一个事务持有锁时间过长。

### 修复措施

修复措施

**修复操作**:

- 1. 优化后台Job-A的逻辑：将大批量更新拆分为多个小批次事务，每处理100条记录后立即提交，缩短单事务持锁时间。
- 2. 在应用层对“更新特定订单”这类操作，在事务开始时使用`SELECT ... FOR UPDATE NOWAIT`或`SELECT ... FOR UPDATE SKIP LOCKED`进行尝试，避免长时间等待，并返回友好的用户提示。
- 3. 评估并合理设置数据库的`lock_timeout`参数（例如改为5s），避免无限等待消耗资源。
- 4. 建议开发在类似批量作业与在线高并发更新存在冲突可能的场景下，使用错峰执行策略。
