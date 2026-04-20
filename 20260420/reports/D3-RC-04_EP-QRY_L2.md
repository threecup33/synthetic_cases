# 批量导入违反唯一键引发连锁锁等待导致查询响应飙升

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `D3-RC-04_EP-QRY_L2` |
| 生成模式 | direct |
| 根因 | D3-RC-04 — 约束冲突（唯一键/外键） |
| 表象入口 | OB-004 — 查询响应时间异常升高 |
| 入口组 | EP-QRY |
| 复杂度等级 | L2 (score=5) |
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
  - `statement_timeout` = `0`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| D3-RC-04 | RC | 约束冲突（唯一键/外键） | root_cause |
| OB-010 | OB | 锁等待出现 | intermediate |
| OB-005 | OB | 语句长时间running无进展 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | surface |

### 因果边

- **D3-RC-04** → **OB-010**: 一个批量INSERT语句因违反唯一键约束而失败回滚，但其在回滚前已获取了目标表的行级锁。后续尝试对相同数据行进行INSERT或UPDATE的事务，因等待前一个事务持有的锁而被阻塞，形成锁等待。
- **OB-010** → **OB-005**: 被阻塞的事务在等待锁释放期间，在pg_stat_activity中状态保持为‘active’，但执行时间（query_start）持续增长，查询本身无实际进展，表现为长时间running。
- **OB-005** → **OB-004**: 大量并发事务因锁等待而长时间处于running状态，无法完成。应用端感知到的查询（事务）完成时间显著变长，整体响应时间（TP99）异常升高，最终触发应用超时告警。

## 诊断过程

### 告警触发 [T+0m]

监控系统显示应用TP99响应时间从平均50ms飙升至超过5秒，大量查询超时。应用日志报错‘Query timeout’。DBA收到告警。

**观察到的现象**: OB-004

### 排查过程 [T+5m]

DBA登录主库，首先检查当前活动会话，发现大量会话状态为‘active’，但执行时间远超正常范围。

**观察到的现象**: OB-005, OB-010

**执行的命令**:

```sql
gsql -d postgres -c "SELECT pid, query_start, state, query, wait_event_type, wait_event FROM pg_stat_activity WHERE state = 'active' AND backend_type = 'client backend' ORDER BY query_start;"
```

```sql
gsql -d postgres -c "SELECT locktype, relation::regclass, mode, granted, pid, pg_blocking_pids(pid) AS blocked_by FROM pg_locks WHERE NOT granted OR pid IN (SELECT unnest(pg_blocking_pids(pid)) FROM pg_locks WHERE NOT granted);"
```

**关键发现**: 1. 发现超过20个会话执行时间超过30秒，都在执行对表‘user_orders’的INSERT操作。2. 锁查询显示这些会话都在等待‘tuple’锁（行锁），且被同一个PID（假设为12345）的会话阻塞。会话12345的状态也是‘active’，执行一个复杂的多表JOIN查询，与‘user_orders’表无关。

**考虑的假设**: B2-RC-01, B3-RC-01
**排除的假设**: B2-RC-01 (等待行锁被其他事务阻塞) 和 B3-RC-01 (长事务未及时提交持锁) 看似合理，但阻塞源会话12345的查询并未对‘user_orders’表进行DML操作，理论上不应持有该表的行锁，锁来源存疑。

### 根因确认 [T+20m]

深入分析阻塞源会话12345的历史。检查其最近执行过的语句，并查看数据库日志（pg_log）中是否有相关错误。

**执行的命令**:

```sql
gsql -d postgres -c "SELECT usename, application_name, backend_start, xact_start FROM pg_stat_activity WHERE pid = 12345;"
```

```sql
grep "12345" /var/log/gaussdb/pg_log/postgresql-*.log | tail -20
```

```sql
gsql -d postgres -c "SELECT query, query_start FROM dbe_perf.statement_history WHERE pid = 12345 ORDER BY query_start DESC LIMIT 10;"
```

**确认根因**: D3-RC-04
**证据**: 1. 在statement_history中，发现会话12345在锁等待开始前约35秒，执行过一条‘INSERT INTO user_orders SELECT ... FROM source_table’的批量导入语句。2. 在数据库错误日志中，紧接着该语句的时间点，找到记录：‘ERROR: duplicate key value violates unique constraint "user_orders_pkey"’。3. 这表明会话12345的批量INSERT因违反主键唯一约束而失败。但在GaussDB/openGauss中，即使语句失败回滚，在回滚完成前，该语句已获取的锁（包括行锁）可能仍会短暂持有，直到回滚过程结束。如果回滚涉及大量数据或系统负载高，回滚可能较慢，导致锁持有时间延长，从而阻塞其他会话。

### 修复措施

定位到根本原因后，采取紧急措施恢复业务，并制定长期预防方案。

**修复操作**:

- 1. 紧急处理：使用‘SELECT pg_terminate_backend(12345);’终止阻塞源会话，强制释放其持有的锁。观察显示，被阻塞的INSERT会话迅速完成，系统响应时间恢复正常。
- 2. 原因修复：通知应用开发团队，审查并修复批量导入脚本的逻辑，确保导入数据在应用层或通过‘ON CONFLICT’子句处理好唯一键冲突问题。
- 3. 监控加固：在数据库中针对‘user_orders’表配置更详细的锁超时（lock_timeout）设置，并优化批量作业的执行窗口，避免在业务高峰运行。
