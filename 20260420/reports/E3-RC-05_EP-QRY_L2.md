# 权限不足的DDL操作引发全表锁等待导致业务查询超时

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `E3-RC-05_EP-QRY_L2` |
| 生成模式 | direct |
| 根因 | E3-RC-05 — 运维账号权限不足 |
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
  - `lock_timeout` = `0`
  - `statement_timeout` = `0`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| E3-RC-05 | RC | 运维账号权限不足 | root_cause |
| OB-005 | OB | 语句长时间running无进展 | intermediate |
| OB-012 | OB | 锁等待时间超过lock_timeout | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | surface |

### 因果边

- **E3-RC-05** → **OB-005**: 运维人员使用权限不足的账号执行在线表结构变更（ALTER TABLE ADD COLUMN），该DDL操作需要获取AccessExclusiveLock。由于权限不足，锁请求被排队等待，但无法成功获取，导致该DDL语句长时间处于‘running’状态，阻塞后续所有对该表的DML操作。
- **OB-005** → **OB-012**: 由于权限不足的DDL语句（OB-005）长时间持有锁请求并阻塞，导致后续所有需要访问该表的业务查询（SELECT/UPDATE/INSERT）在尝试获取AccessShareLock或RowExclusiveLock时，均被该挂起的DDL操作阻塞，形成锁等待队列。当锁等待时间超过数据库配置的lock_timeout（默认0，即无限等待）后，触发锁等待超时现象。
- **OB-012** → **OB-004**: 大量业务查询因锁等待超时（OB-012）而无法正常执行，在应用层面表现为查询响应时间急剧升高，部分查询最终因应用端超时设置而失败，引发用户投诉。

## 诊断过程

### 告警触发 [T+0m]

DBA收到应用团队告警，核心业务数据库的多个关键查询响应时间从毫秒级骤升至数十秒，部分前端请求超时失败。通过监控系统查看数据库整体负载，发现活跃会话数（active sessions）和锁等待数量（lock waits）同步激增。

**观察到的现象**: OB-004

### 排查过程 [T+5m]

DBA立即通过gsql连接到主库，使用系统视图排查当前活动会话和锁争用情况。

**观察到的现象**: OB-005, OB-012

**执行的命令**:

```sql
gsql -d postgres -p 26000 -c "SELECT pid, usename, application_name, state, query, query_start FROM pg_stat_activity WHERE state != 'idle' ORDER BY query_start;"
```

```sql
gsql -d postgres -p 26000 -c "SELECT locktype, relation::regclass, mode, granted, pid, query FROM pg_locks l JOIN pg_stat_activity a ON l.pid = a.pid WHERE NOT granted OR mode LIKE '%Exclusive%' ORDER BY query_start;"
```

```sql
gsql -d postgres -p 26000 -c "SELECT relation::regclass, locktype, mode, count(*) FROM pg_locks WHERE NOT granted GROUP BY 1,2,3 ORDER BY 4 DESC LIMIT 5;"
```

**关键发现**: 发现一个来自运维管理平台的会话（pid 12345）正在执行 `ALTER TABLE core_orders ADD COLUMN test_col INT;`，状态为 `active`，但已持续运行超过10分钟。该会话的锁信息显示其正在等待 `AccessExclusiveLock` 且 `granted` 为 `f`（未授予）。同时，有超过200个业务会话在等待 `AccessShareLock` 或 `RowExclusiveLock` 锁，且 `granted` 也为 `f`，阻塞的源头均指向pid 12345。

**考虑的假设**: B3-RC-02, B2-RC-01
**排除的假设**: B3-RC-02 (DDL操作与DML争AccessExclusiveLock)：虽然现象符合，但通常DDL获取锁是瞬时的，不会长时间处于‘未授予’状态。B2-RC-01 (等待行锁被其他事务阻塞)：行锁通常不会阻塞整个表的DDL锁。初步判断是pid 12345自身无法完成锁获取。

### 根因确认 [T+15m]

DBA进一步检查执行DDL的运维账号权限以及该表上是否有其他特殊锁或依赖。

**确认根因**: E3-RC-05
**证据**: 执行命令 `gsql -d postgres -p 26000 -c "\du"` 查看角色，发现执行DDL的运维账号 `ops_user` 仅具有该表的 `SELECT, INSERT, UPDATE, DELETE` 权限，缺少 `ALTER` 权限。同时，检查该表是否存在依赖于它的对象（如视图），使用 `gsql -d postgres -p 26000 -c "SELECT pg_describe_object(classid, objid, objsubid) AS dependent_object FROM pg_shdepend WHERE refobjid = 'core_orders'::regclass::oid;"` 发现无依赖。根本原因是 `ops_user` 账号权限不足，其发起的 `ALTER TABLE` 语句在内部需要获取 `AccessExclusiveLock`，但由于权限检查失败，该锁请求被置于等待队列且永远无法被满足，导致语句挂起（OB-005），进而阻塞所有后续请求（OB-012，OB-004）。

### 修复措施

终止阻塞的DDL会话，为运维账号补充必要权限，并优化运维流程。

**修复操作**:

- 使用超级用户执行 `SELECT pg_terminate_backend(12345);` 终止挂起的DDL会话，立即解除锁阻塞。
- 业务查询响应时间在数秒内恢复正常。
- 使用超级用户执行 `GRANT ALTER ON TABLE core_orders TO ops_user;` 为运维账号补充ALTER权限。
- 修订运维规范，要求所有在线DDL操作前，必须由超级用户账号执行，或在执行前明确验证当前账号具备完整对象权限。
