# 批量更新事务持锁阻塞查询，引发连锁I/O风暴

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `B2-RC-01_EP-DIO_L2` |
| 生成模式 | direct |
| 根因 | B2-RC-01 — 等待行锁被其他事务阻塞 |
| 表象入口 | OB-028 — 磁盘I/O等待率高（await持续高） |
| 入口组 | EP-DIO |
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
  - `statement_timeout` = `5min`
  - `max_connections` = `1000`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| B2-RC-01 | RC | 等待行锁被其他事务阻塞 | root_cause |
| OB-005 | OB | 语句长时间running无进展 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | intermediate |
| OB-028 | OB | 磁盘I/O等待率高（await持续高） | surface |

### 因果边

- **B2-RC-01** → **OB-005**: 一个批量更新事务（T1）持有大量行锁未提交，导致后续并发查询事务（T2, T3...）在访问相同数据行时，因等待行锁（RowExclusiveLock）而长时间处于‘running’状态，无法继续执行。
- **OB-005** → **OB-004**: 大量并发查询因等待行锁而长时间阻塞，无法返回结果，导致应用端感知到的查询平均响应时间（P99）从毫秒级飙升至数十秒甚至分钟级，出现异常升高。
- **OB-004** → **OB-028**: 应用端因查询超时或性能下降，触发了自动重试机制，导致同一查询被反复发起。这些新发起的查询在获取到锁之前，仍需执行全表扫描（Seq Scan）以定位目标行，产生了大量并发、重复的磁盘I/O请求，导致存储设备I/O队列饱和，await指标持续高位。

## 诊断过程

### 告警触发 [T+0m]

监控平台触发存储层告警，显示数据库主节点所在服务器的磁盘await指标持续超过100ms（正常<10ms），I/O使用率接近100%。数据库外部监控显示应用大量查询超时。

**观察到的现象**: OB-028

### 排查过程 [T+5m]

DBA首先怀疑是存储性能问题或数据库内部有大量后台I/O操作。登录主节点，检查当前活动会话和I/O相关统计。

**观察到的现象**: OB-005, OB-004

**执行的命令**:

```sql
gsql -d postgres -c "SELECT pid, query_start, state, query FROM dbe_perf.session_stat_activity WHERE state NOT LIKE 'idle' ORDER BY query_start DESC LIMIT 20;"
```

```sql
gsql -d postgres -c "SELECT * FROM dbe_perf.wait_events WHERE wait_event LIKE '%IO%' OR wait_event LIKE '%Lock%';"
```

```sql
iostat -x 1 5
```

**关键发现**: 1. `dbe_perf.session_stat_activity` 显示大量`SELECT`语句状态为‘active’，但已运行数分钟未结束，查询涉及同一张核心业务表。2. `dbe_perf.wait_events` 显示大量会话在等待‘RowExclusiveLock’。3. `iostat` 确认`await`指标极高，且读请求队列深度很大。

**考虑的假设**: C4-RC-01, C4-RC-02, B2-RC-02
**排除的假设**: C4-RC-01 (随机读负载突增)：检查`pg_stat_statements`，发现阻塞的查询本身执行计划稳定，并非新发起的复杂查询。, C4-RC-02 (checkpoint致I/O突发)：检查`pg_stat_bgwriter`，checkpoint发生频率和缓冲区清理数正常，且时间点与告警开始时间不吻合。, B2-RC-02 (存储子系统被并发任务挤占)：虽然I/O饱和，但根源是大量重复的全表扫描查询，这些查询是因被阻塞而发起的，并非独立的I/O密集型任务。

### 根因确认 [T+15m]

聚焦于锁等待问题。进一步查询锁等待链，定位阻塞源。

**执行的命令**:

```sql
gsql -d postgres -c "SELECT w.locktype, w.relation::regclass, w.mode, w.pid as waiting_pid, w.granted, b.pid as blocking_pid, b.query as blocking_query FROM dbe_perf.locks w JOIN dbe_perf.locks b ON w.relation = b.relation AND w.page = b.page AND w.tuple = b.tuple AND w.virtualxid = b.virtualxid AND w.transactionid = b.transactionid AND w.classid = b.classid AND w.objid = b.objid AND w.objsubid = b.objsubid WHERE NOT w.granted AND b.granted;"
```

```sql
gsql -d postgres -c "SELECT pid, xact_start, query_start, state_change, state, query FROM dbe_perf.session_stat_activity WHERE pid = <blocking_pid>;"
```

**确认根因**: B2-RC-01
**证据**: 锁查询清晰地显示一个PID为`<blocking_pid>`的会话持有了目标表上大量的`RowExclusiveLock`。该会话对应的查询是一个运行了超过30分钟仍未提交的`UPDATE large_table SET status = 'processed' WHERE ...`批量更新事务。正是这个长事务持锁，阻塞了所有试图读取或更新相同行的并发查询，引发了后续的查询堆积和I/O风暴。

### 修复措施

与开发团队确认后，该批量更新为离线任务，允许中断。DBA终止阻塞源事务，系统恢复。

**修复操作**:

- 使用 `SELECT pg_terminate_backend(<blocking_pid>);` 终止持锁的长事务。
- 监控显示，锁等待链消失，被阻塞的查询迅速完成，磁盘I/O队列深度和await指标在1分钟内恢复正常。
- 与业务方复盘，建议将大批量更新拆分为小批次提交，并避免在业务高峰时段执行。
