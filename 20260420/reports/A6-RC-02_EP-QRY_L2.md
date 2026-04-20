# 未提交长事务阻塞并发查询导致应用响应超时

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `A6-RC-02_EP-QRY_L2` |
| 生成模式 | direct |
| 根因 | A6-RC-02 — 长事务未提交持续占用资源 |
| 表象入口 | OB-004 — 查询响应时间异常升高 |
| 入口组 | EP-QRY |
| 复杂度等级 | L2 (score=4) |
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
  - `statement_timeout` = `5min`
  - `max_connections` = `1000`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| A6-RC-02 | RC | 长事务未提交持续占用资源 | root_cause |
| OB-010 | OB | 锁等待出现 | intermediate |
| OB-005 | OB | 语句长时间running无进展 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | surface |

### 因果边

- **A6-RC-02** → **OB-010**: 一个长事务（例如未提交的批量更新）持有了某些表的行锁或表锁，后续需要访问相同数据行的查询或更新操作，在尝试获取锁时被阻塞，进入等待状态。
- **OB-010** → **OB-005**: 由于锁等待，被阻塞的查询语句在pg_stat_activity视图中状态保持为‘active’，但执行时间（query_start）远早于当前时间，且等待事件（wait_event）显示为‘Lock’，表明语句因等待锁资源而无法继续执行。
- **OB-005** → **OB-004**: 大量并发查询因等待同一个长事务持有的锁而长时间处于‘running’状态，无法返回结果，导致应用端感知到的平均查询响应时间（P99/P95）显著升高，并触发应用超时告警。

## 诊断过程

### 告警触发 [T+0m]

DBA收到应用监控告警，显示核心交易接口的数据库查询平均响应时间从正常的50ms飙升至超过5秒，大量请求超时失败。用户投诉系统卡顿。

**观察到的现象**: OB-004

### 排查过程 [T+5m]

DBA首先连接到主库，检查当前活动会话和系统负载。

**观察到的现象**: OB-005, OB-010

**执行的命令**:

```sql
gsql -d postgres -c "SELECT pid, usename, application_name, state, query_start, now()-query_start as duration, wait_event, query FROM dbe_perf.session_statistics WHERE state='active' ORDER BY duration DESC LIMIT 20;"
```

```sql
gsql -d postgres -c "SELECT locktype, relation::regclass, mode, granted, pid, fastpath FROM pg_locks WHERE NOT granted ORDER BY pid;"
```

```sql
gsql -d postgres -c "SELECT pg_blocking_pids(pid) as blocking_pids, pid, state, query FROM dbe_perf.session_statistics WHERE state='active' AND wait_event_type='Lock';"
```

**关键发现**: 发现大量活跃查询（状态为‘active’）的执行时间（duration）已超过数分钟，等待事件（wait_event）为‘transactionid’或‘relation’。pg_locks视图显示大量未授予（granted=false）的锁。进一步查询发现，这些被阻塞的会话都在等待同一个进程ID（例如pid=7890）持有的锁。

**考虑的假设**: B1-RC-01, C1-RC-01, B2-RC-01
**排除的假设**: B1-RC-01（缺少索引）：检查了相关表的索引，存在且正常。被阻塞的查询本身执行计划正常，问题在于等待。, C1-RC-01（CPU使用率高）：通过top命令查看数据库节点CPU使用率在60%左右，未达到瓶颈。, B2-RC-01（等待行锁被阻塞）：此假设与现象部分吻合，但需要找到阻塞源。

### 根因确认 [T+15m]

定位到阻塞源进程（pid=7890），并分析其活动。

**确认根因**: A6-RC-02
**证据**: 执行命令 `gsql -d postgres -c "SELECT pid, usename, application_name, xact_start, now()-xact_start as tx_duration, state, query FROM dbe_perf.session_statistics WHERE pid=7890;"`。结果显示，该进程状态为‘idle in transaction’，事务开始时间（xact_start）为2小时前，事务持续时间（tx_duration）已超过2小时。其最后执行的查询是一个涉及数百万行数据更新的UPDATE语句，但事务一直未提交（COMMIT）或回滚（ROLLBACK）。这个长事务持有了大量行锁，导致所有后续尝试更新或锁定这些行的操作被阻塞，进而引发连锁反应。

### 修复措施

与业务方确认后，终止该长事务以释放锁资源。

**修复操作**:

- 首先尝试联系该会话的应用所有者，请求其提交或回滚事务，但未得到及时响应。
- 为避免业务长时间中断，在评估风险后，使用超级用户权限执行命令：`SELECT pg_terminate_backend(7890);` 终止该阻塞进程。
- 进程终止后，立即观察到被阻塞的查询陆续开始执行并完成，系统监控显示查询响应时间迅速恢复正常。
- 后续与开发团队沟通，加强应用代码中对事务边界的控制，避免开启长时间不提交的事务，并考虑设置`idle_in_transaction_session_timeout`参数。
