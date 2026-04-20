# 批量导入长事务阻塞核心交易更新导致查询大面积超时

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `B2-RC-01_EP-QRY_L2` |
| 生成模式 | direct |
| 根因 | B2-RC-01 — 等待行锁被其他事务阻塞 |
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
  - `lock_timeout` = `1min`
  - `max_connections` = `1000`
  - `shared_buffers` = `32GB`
  - `work_mem` = `64MB`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| B2-RC-01 | RC | 等待行锁被其他事务阻塞 | root_cause |
| OB-010 | OB | 锁等待出现 | intermediate |
| OB-005 | OB | 语句长时间running无进展 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | surface |

### 因果边

- **B2-RC-01** → **OB-010**: 一个长时间未提交的事务持有了目标表的行级排他锁（RowExclusiveLock），后续对该行进行更新或删除的DML语句需要获取相同的锁，因此进入等待队列。
- **OB-010** → **OB-005**: 由于锁等待未被解决，持有锁的事务未结束，导致等待锁的查询语句状态持续为‘active’或‘idle in transaction’，在pg_stat_activity中表现为长时间running且无任何进度（如CPU消耗、blocks read等指标不增长）。
- **OB-005** → **OB-004**: 大量关键业务查询因等待锁而长时间阻塞，无法返回结果，导致应用端感知到的整体查询响应时间（P99/P999）显著升高，最终触发应用超时告警或用户投诉。

## 诊断过程

### 告警触发 [T+0m]

DBA收到监控告警，核心交易系统的多个应用实例报告数据库查询响应时间P99从平时的50ms飙升至超过30秒，大量交易请求超时失败。通过gsql连接到数据库，执行简单查询也感觉卡顿。

**观察到的现象**: OB-004

### 排查过程 [T+5m]

首先检查数据库整体负载和活动会话。使用gsql连接主库，查询dbe_perf.session_stat_activity视图，发现大量会话状态为‘active’，但查询时间（query_start）已过去数十秒，且这些会话的wait_event_type字段显示为‘Lock’。

**观察到的现象**: OB-005, OB-010

**执行的命令**:

```sql
gsql -d postgres -p 5432 -c "SELECT datname, usename, application_name, state, query_start, now()-query_start as duration, wait_event_type, wait_event, query FROM dbe_perf.session_stat_activity WHERE state != 'idle' ORDER BY duration DESC LIMIT 20;"
```

**关键发现**: 发现超过50个会话的duration超过30秒，wait_event_type均为‘Lock’，wait_event多为‘transactionid’或‘tuple’。这些被阻塞的查询都涉及对同一张核心交易表‘t_order’的UPDATE操作。

**考虑的假设**: C4-RC-01, B4-RC-02
**排除的假设**: C4-RC-01: 磁盘I/O时延高。通过操作系统iostat命令检查，发现数据库所在磁盘的await指标正常（<10ms），且被阻塞的查询并未显示高I/O等待。排除存储性能问题。, B4-RC-02: 大量慢查询长期占用线程。检查发现线程池未满，且被阻塞的查询本身执行计划高效（通过explain分析），问题在于它们无法开始执行，而非执行慢。排除慢查询耗尽资源。

### 根因确认 [T+15m]

锁等待的源头通常是一个持有锁未释放的事务。进一步查询锁等待链，定位阻塞者。

**确认根因**: B2-RC-01
**证据**: 执行查询锁等待关系的SQL，定位到阻塞源头是一个来自数据导入服务的会话，其正在执行一个未提交的大批量INSERT事务（插入历史数据到t_order表），该事务已运行超过10分钟。该会话持有了t_order表上的RowExclusiveLock。由于GaussDB/openGauss的MVCC机制，后续对同一批数据行的UPDATE操作需要等待该事务结束（提交或回滚）以确定行版本可见性，从而被阻塞。使用命令 `SELECT pg_blocking_pids(pid) FROM dbe_perf.session_stat_activity WHERE wait_event_type = 'Lock';` 确认了阻塞链的源头PID。

### 修复措施

与业务方确认该批量导入任务可中断后，强制终止阻塞源头事务，释放锁。并建议业务方优化批量操作，将其拆分为小批次并及时提交，或安排在业务低峰期执行。

**修复操作**:

- 使用gsql执行 `SELECT pg_terminate_backend(<blocking_pid>);` 终止源头导入会话。
- 观察被阻塞的UPDATE会话迅速恢复执行，应用响应时间指标恢复正常。
- 与开发团队制定规范：长时批量操作必须设置合理的分批提交策略，并避免在交易高峰时段执行。
