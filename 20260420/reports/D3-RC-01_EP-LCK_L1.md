# 权限缺失引发UPDATE死锁

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `D3-RC-01_EP-LCK_L1` |
| 生成模式 | direct |
| 根因 | D3-RC-01 — 权限配置错误 |
| 表象入口 | OB-011 — 死锁日志出现 |
| 入口组 | EP-LCK |
| 复杂度等级 | L2 (score=3) |
| 链路深度 | 2 |
| 涉及 OB 数 | 2 |
| 误导假设数 | 0 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 主备
- 节点数: 2
- 数据库版本: openGauss 5.0.0
- 关键配置:
  - `lock_timeout` = `1min`
  - `deadlock_timeout` = `1s`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| D3-RC-01 | RC | 权限配置错误 | root_cause |
| OB-010 | OB | 锁等待出现 | intermediate |
| OB-011 | OB | 死锁日志出现 | surface |

### 因果边

- **D3-RC-01** → **OB-010**: 应用账号缺少对目标表的 UPDATE 权限，导致应用发起的 UPDATE 语句在获取行锁（ROW EXCLUSIVE LOCK）后，因权限不足而无法执行，事务保持打开状态并持有锁，阻塞了其他需要相同行锁的事务。
- **OB-010** → **OB-011**: 事务A因权限错误卡住并持有行锁，事务B等待该行锁。应用重试机制在超时后，会以新会话（事务A1）再次发起相同UPDATE，新会话同样因权限不足卡住并尝试获取相同的行锁，与事务B形成循环等待，最终触发数据库死锁检测并记录死锁日志。

## 诊断过程

### 告警触发 [T+0m]

应用日志频繁报出数据库死锁错误（deadlock detected），错误信息指向对业务核心表 `t_order` 的 UPDATE 操作。同时，监控显示相关业务接口响应时间飙升。

**观察到的现象**: OB-011, OB-004

### 排查过程 [T+5m]

登录主库，首先检查当前锁等待和死锁历史。使用 gsql 连接数据库，查询锁等待和近期死锁记录。

**观察到的现象**: OB-010, OB-005, OB-011

**执行的命令**:

```sql
gsql -d postgres -p 5432 -c "SELECT pid, locktype, relation::regclass, mode, granted, fastpath FROM pg_locks WHERE NOT granted;"
```

```sql
gsql -d postgres -p 5432 -c "SELECT * FROM dbe_perf.wait_events WHERE wait_status = 'waiting';"
```

```sql
gsql -d postgres -p 5432 -c "SELECT * FROM pg_stat_activity WHERE state = 'active' AND query LIKE '%UPDATE t_order%';"
```

```sql
gsql -d postgres -p 5432 -c "SELECT * FROM pg_catalog.pg_stat_file('pg_log/postgresql-*.log') WHERE filename ~ '.*deadlock.*' ORDER BY modification DESC LIMIT 1;"
```

```sql
tail -n 50 /gaussdb/data/db1/pg_log/postgresql-2024-*.log | grep -A 20 -B 5 'deadlock detected'
```

**关键发现**: 1. 发现多个会话在等待 `t_order` 表上的 `RowExclusiveLock`。2. 活跃会话中有多个 `UPDATE t_order SET status=? WHERE order_id=?` 语句处于 `idle in transaction` 状态，已持续数分钟。3. 死锁日志显示，死锁涉及两个以上会话，都在等待 `t_order` 表上 `order_id` 为特定值的行锁，形成循环。其中一个会话的等待事件是 `Lock`。初步怀疑是热点行更新或应用逻辑问题导致锁竞争。

**考虑的假设**: B2-RC-01, B3-RC-01
**排除的假设**: B2-RC-01: 检查被阻塞会话的 `pg_locks` 和 `wait_events`，锁等待对象明确，并非因存储I/O排队或客户端未读取结果导致。, B3-RC-01: 检查 `pg_stat_activity` 中长事务的 `xact_start`，发现这些卡住的UPDATE事务开始时间很近，并非传统的长事务持锁。

### 根因确认 [T+15m]

深入分析卡在 `idle in transaction` 状态的会话。尝试在另一个会话中模拟执行相同的UPDATE语句，并检查其执行后的状态。

**确认根因**: D3-RC-01
**证据**: 在数据库服务器上，以应用使用的业务账号 `app_user` 通过 gsql 手动执行一个卡住的UPDATE语句：`UPDATE t_order SET status='processed' WHERE order_id=10086;`。语句执行后立刻返回错误：`ERROR: permission denied for relation t_order`。但查询 `pg_stat_activity`，发现该会话状态变为 `idle in transaction`，并且通过 `SELECT * FROM pg_locks WHERE pid = <当前pid>;` 确认该会话仍然持有 `t_order` 表上 `order_id=10086` 对应的行锁。根本原因是：`app_user` 账号被误收回了对 `t_order` 表的 UPDATE 权限，导致UPDATE语句在获取行锁后，进行实际数据修改时因权限不足而失败，但事务并未回滚（应用可能未正确处理异常或设置了异常捕获），会话保持空闲事务状态并持续持有锁，进而引发后续会话的锁等待和死锁。

### 修复措施

修复权限配置，并清理异常会话。

**修复操作**:

- 1. 使用管理员账号为 `app_user` 重新授予 UPDATE 权限：`gsql -d postgres -c "GRANT UPDATE ON t_order TO app_user;"`。
- 2. 通知应用团队检查并修复代码中的事务与异常处理逻辑，确保权限错误等异常能及时回滚事务。
- 3. 终止所有因权限问题卡住的空闲事务：`SELECT pg_terminate_backend(pid) FROM pg_stat_activity WHERE state = 'idle in transaction' AND query LIKE '%UPDATE t_order%';`。
- 4. 验证业务接口恢复，死锁告警消失。
