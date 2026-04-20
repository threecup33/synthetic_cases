# 批量导入触发唯一键冲突导致锁等待连锁反应，引发查询响应时间飙升

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `D3-RC-04_EP-QRY_L3` |
| 生成模式 | direct |
| 根因 | D3-RC-04 — 约束冲突（唯一键/外键） |
| 表象入口 | OB-004 — 查询响应时间异常升高 |
| 入口组 | EP-QRY |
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
  - `lock_timeout` = `0`
  - `max_connections` = `1000`
  - `shared_buffers` = `16GB`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| D3-RC-04 | RC | 约束冲突（唯一键/外键） | root_cause |
| OB-010 | OB | 锁等待出现 | intermediate |
| OB-012 | OB | 锁等待时间超过lock_timeout | intermediate |
| OB-005 | OB | 语句长时间running无进展 | intermediate |
| OB-018 | OB | pg_stat_activity显示大量active查询 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | surface |

### 因果边

- **D3-RC-04** → **OB-010**: 应用批量导入数据时，因唯一键冲突导致事务回滚。回滚过程需要清理已插入的部分数据，该清理操作会持有行级排他锁（RowExclusiveLock），阻塞其他并发事务对相同数据行的读写操作。
- **OB-010** → **OB-012**: 被阻塞的事务持续等待锁释放，等待时间超过了数据库参数 lock_timeout（默认值为0，即无限等待）或应用连接池配置的等待超时时间，导致锁等待超时现象被记录。
- **OB-012** → **OB-005**: 由于锁等待超时，相关事务的SQL语句无法继续执行，在数据库会话中长时间处于‘active’但无实际进展的状态，表现为语句hang住。
- **OB-005** → **OB-018**: 大量因锁等待而hang住的会话堆积在数据库连接中，使得 pg_stat_activity 系统视图中长时间处于‘active’状态的会话数量显著增加。
- **OB-018** → **OB-004**: 大量活跃会话因锁等待而阻塞，无法完成业务处理，导致应用端感知的整体查询响应时间（TP99/平均响应时间）异常升高，并触发应用超时告警。

## 误导假设

### 假设 1: D3-RC-01 — 权限配置错误

- 支持该假设的 OB: OB-004, OB-005
- 排除证据: DBA使用 gsql 以运维账号连接数据库，直接执行被应用阻塞的相同INSERT语句，能够成功执行并返回预期的约束冲突错误（如 `ERROR: duplicate key value violates unique constraint "uk_order_id"`），并未出现权限不足（如 `ERROR: permission denied for table orders`）的错误。同时检查 `pg_catalog.pg_roles` 和 `pg_catalog.pg_class` 确认应用账号对目标表拥有INSERT权限。

## 诊断过程

### 告警触发 [T+0m]

监控平台触发告警，显示核心交易应用的数据库查询平均响应时间（TP99）从正常的50ms飙升至5秒以上，大量应用请求超时。用户投诉下单和查询功能缓慢。

**观察到的现象**: OB-004

### 排查过程 [T+5m]

DBA登录主库，使用 gsql 连接数据库，首先检查当前活动会话状态。发现大量会话状态为‘active’，但执行时间远超正常范围。初步怀疑是资源竞争或慢查询导致。

**观察到的现象**: OB-005, OB-018

**执行的命令**:

```sql
gsql -d postgres -c "SELECT pid, usename, application_name, state, query_start, now()-query_start as duration, query FROM dbe_perf.session_statistics WHERE state='active' ORDER BY duration DESC LIMIT 20;"
```

**关键发现**: 发现超过30个会话执行同一条INSERT INTO orders (...) VALUES (...)语句，持续时间超过3分钟，状态为‘active’。同时观察到这些会话的`wait_event`字段显示为`Lock`。

**考虑的假设**: D3-RC-01, B2-RC-01
**排除的假设**: D3-RC-01 (证据见red_herrings部分)

### 根因确认 [T+15m]

进一步分析锁等待链。通过查询锁视图，定位到阻塞源头是一个长时间运行的事务（后来确认为数据导入任务），该事务正在回滚。检查该事务最近执行的SQL和错误日志，最终确认根因。

**执行的命令**:

```sql
gsql -d postgres -c "SELECT locktype, database, relation, pid, mode, granted, fastpath FROM dbe_perf.locks WHERE pid IN (SELECT pid FROM dbe_perf.session_statistics WHERE query LIKE '%INSERT INTO orders%' AND state='active') ORDER BY pid;"
```

**确认根因**: D3-RC-04
**证据**: 1. 在数据库服务器日志（`/var/log/gaussdb/pg_log/postgresql-*.log`）中，发现约在告警开始时间点，有一个批量导入进程报错：`ERROR: duplicate key value violates unique constraint "uk_order_id"`。2. 使用 `SELECT pg_terminate_backend(pid)` 终止那个处于`idle in transaction (aborted)`状态的导入进程后，锁链立即解除，所有被阻塞的INSERT语句迅速失败（返回同样的唯一键冲突错误）或成功（冲突行已被回滚清理）。3. 与应用团队确认，当晚确实有一个从旧系统迁移订单历史的批量作业，因源数据存在重复订单号，触发了唯一键约束。

### 修复措施

解除当前阻塞并制定预防措施。

**修复操作**:

- 1. 紧急终止导致阻塞的源头数据库会话（批量导入进程）。
- 2. 通知应用团队停止有问题的数据导入作业，并清理已导入的冲突数据。
- 3. 建议应用团队在批量导入前，在业务层或使用`ON CONFLICT DO NOTHING/UPDATE`子句处理潜在的唯一键冲突，避免长事务回滚。
- 4. 评估并合理设置非零的`lock_timeout`参数，避免单个事务长时间锁等待拖垮整个系统。
