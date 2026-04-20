# 长事务持锁阻塞批量更新导致查询队列积压与响应时间飙升

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `B2-RC-01_EP-QRY_L3` |
| 生成模式 | direct |
| 根因 | B2-RC-01 — 等待行锁被其他事务阻塞 |
| 表象入口 | OB-004 — 查询响应时间异常升高 |
| 入口组 | EP-QRY |
| 复杂度等级 | L3 (score=7) |
| 链路深度 | 4 |
| 涉及 OB 数 | 5 |
| 误导假设数 | 1 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 主备
- 节点数: 2
- 数据库版本: openGauss 5.0.0
- 关键配置:
  - `lock_timeout` = `1min`
  - `thread_pool_workers` = `64`
  - `max_connections` = `1000`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| B2-RC-01 | RC | 等待行锁被其他事务阻塞 | root_cause |
| OB-010 | OB | 锁等待出现 | intermediate |
| OB-012 | OB | 锁等待时间超过lock_timeout | intermediate |
| OB-005 | OB | 语句长时间running无进展 | intermediate |
| OB-014 | OB | 线程池队列积压 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | surface |

### 因果边

- **B2-RC-01** → **OB-010**: 一个长事务持有了目标表的行锁（FOR UPDATE），后续更新同一行的DML事务需要等待该行锁释放，从而进入锁等待状态。
- **OB-010** → **OB-012**: 持有锁的长事务因业务逻辑或程序问题长时间未提交，导致等待锁的事务等待时间不断累积，最终超过了数据库配置的 lock_timeout 参数值。
- **OB-012** → **OB-005**: 等待锁的事务因超时未被强制终止（lock_timeout 默认不终止事务），或超时后应用未处理而重试，导致在 pg_stat_activity 视图中该语句状态持续为 'active'，但实际执行无进展。
- **OB-005** → **OB-014**: 大量被阻塞的会话长时间占用数据库连接和线程池中的工作线程，导致新的查询请求无法立即获取到工作线程进行处理，在线程池管理器中形成队列积压。
- **OB-014** → **OB-004**: 新到达的查询请求需要在队列中等待可用的工作线程，即使其本身不涉及锁竞争，其响应时间也会因为排队等待而显著升高，导致应用端感知到整体查询性能下降和超时。

## 误导假设

### 假设 1: B2-RC-02 — 存储子系统被并发任务挤占致I/O排队

- 支持该假设的 OB: OB-028, OB-031
- 排除证据: 通过操作系统 iostat 命令和数据库 dbe_perf.session_iostat 视图观察，在查询响应时间升高期间，数据库所在磁盘的 await 和 %util 指标均处于正常低位（<10ms，<30%），且未观测到 checkpoint 或大量临时文件写入等并发I/O密集型活动。排除了存储I/O瓶颈导致查询Hang的可能性。

## 诊断过程

### 告警触发 [T+0m]

DBA收到监控告警和应用团队投诉，核心交易系统的多个查询接口响应时间（P99）从平时的50ms内飙升至5秒以上，大量请求超时失败。

**观察到的现象**: OB-004

### 排查过程 [T+5m]

DBA首先登录主库，检查当前活动会话和系统负载。发现活跃会话数并未达到上限，但大量会话状态为‘active’且持续时间很长。同时，线程池监控显示工作线程全忙且有队列积压。初步怀疑是慢查询或资源竞争。

**观察到的现象**: OB-005, OB-014, OB-015

**执行的命令**:

```sql
gsql -d postgres -c "SELECT count(*), state FROM dbe_perf.session_stat_activity WHERE application_name NOT LIKE '%gaussdb%' GROUP BY state;"
```

```sql
gsql -d postgres -c "SELECT * FROM dbe_perf.thread_wait_status WHERE thread_name LIKE '%worker%';"
```

```sql
gsql -d postgres -c "SELECT datname, usename, pid, query_start, state, query FROM dbe_perf.session_stat_activity WHERE state = 'active' AND now() - query_start > interval '30 seconds' ORDER BY query_start;"
```

**关键发现**: 发现超过20个会话执行时间超过1分钟，均在执行对同一张用户账户表（`user_account`）的更新操作，状态为‘active’。线程池64个工作线程全部分配，且有约50个请求在队列中等待。

**考虑的假设**: B2-RC-02, B2-RC-01
**排除的假设**: B2-RC-02：通过 iostat -x 1 和 gsql -c \"SELECT * FROM dbe_perf.session_iostat;\" 检查，磁盘I/O指标正常，无高await或高util。

### 根因确认 [T+15m]

DBA聚焦于长时间‘active’的会话，检查其等待事件和锁信息。发现这些更新会话都在等待同一个行锁。进一步追查，定位到一个更早开始、尚未提交的财务对账事务，该事务以 FOR UPDATE 方式锁定了大量用户账户行。

**确认根因**: B2-RC-01
**证据**: 1. 执行 `gsql -c \"SELECT relation::regclass, locktype, mode, granted, pid, fastpath FROM pg_locks WHERE relation = 'user_account'::regclass AND mode LIKE '%RowExclusiveLock%';\"` 发现大量会话等待行锁。2. 执行 `gsql -c \"SELECT pg_blocking_pids(pid), pid, query FROM dbe_perf.session_stat_activity WHERE pid IN (SELECT pid FROM pg_locks WHERE relation = 'user_account'::regclass AND mode = 'RowExclusiveLock' AND granted);\"` 定位到阻塞源PID为 4888。3. 查询PID 4888的会话信息，发现其执行了一个 `BEGIN; SELECT * FROM user_account WHERE region='North' FOR UPDATE;` 的事务，已开始45分钟未提交。该事务持有了大量行锁，阻塞了后续所有的相关更新。

### 修复措施

与业务方确认后，该长事务为测试遗留，可以终止。DBA终止了阻塞事务，并建议业务方优化批量处理逻辑，避免长时间持有锁，同时考虑使用 `SELECT ... FOR UPDATE NOWAIT` 或设置合理的 `lock_timeout`。

**修复操作**:

- 使用 `SELECT pg_terminate_backend(4888);` 终止阻塞源会话。
- 监控显示，锁等待立即消失，被阻塞的更新操作迅速完成，线程池队列清空，查询响应时间恢复正常。
- 与开发团队复盘，建议在代码中设置事务超时和对账逻辑的超时控制。
