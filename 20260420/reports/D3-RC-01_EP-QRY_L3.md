# 业务账号权限缺失引发连锁锁等待导致查询性能雪崩

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `D3-RC-01_EP-QRY_L3` |
| 生成模式 | direct |
| 根因 | D3-RC-01 — 权限配置错误 |
| 表象入口 | OB-004 — 查询响应时间异常升高 |
| 入口组 | EP-QRY |
| 复杂度等级 | L2 (score=7) |
| 链路深度 | 4 |
| 涉及 OB 数 | 5 |
| 误导假设数 | 1 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 主备
- 节点数: 3
- 数据库版本: openGauss 5.0.0
- 关键配置:
  - `lock_timeout` = `0`
  - `max_connections` = `1000`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| D3-RC-01 | RC | 权限配置错误 | root_cause |
| OB-005 | OB | 语句长时间running无进展 | intermediate |
| OB-012 | OB | 锁等待时间超过lock_timeout | intermediate |
| OB-010 | OB | 锁等待出现 | intermediate |
| OB-018 | OB | pg_stat_activity显示大量active查询 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | surface |

### 因果边

- **D3-RC-01** → **OB-005**: 应用使用的业务账号缺少对某关键表的查询权限，导致其发起的查询在获取表级锁时被一个持有该表AccessExclusiveLock的DDL操作（如ALTER TABLE）阻塞，查询语句卡在等待锁阶段，长时间处于running状态无进展。
- **OB-005** → **OB-012**: 由于锁等待持续存在，且超过了数据库会话级别的lock_timeout参数设置（例如默认的0，即无限等待），触发了锁等待超时现象。
- **OB-012** → **OB-010**: 锁等待超时事件本身是锁等待的一种具体表现，它加剧了系统对锁等待状态的监控告警。
- **OB-010** → **OB-018**: 大量被阻塞的查询会话持续占用数据库连接，在pg_stat_activity系统视图中显示为大量状态为'active'但等待事件为'lock'的会话，导致活跃会话数异常堆积。
- **OB-018** → **OB-004**: 大量活跃会话因锁等待而无法完成，不仅自身响应时间极长，还占用了数据库连接池资源，导致后续新的、与锁无关的查询也因无法获取连接或系统资源紧张而响应时间普遍升高，从用户和应用视角看就是查询响应时间异常升高。

## 误导假设

### 假设 1: D3-RC-02 — 目标对象被删除（表/序列/函数）

- 支持该假设的 OB: OB-005
- 排除证据: DBA使用gsql连接数据库，以具有足够权限的账号执行 `\d+ schema_name.table_name` 和 `SELECT * FROM pg_catalog.pg_class WHERE relname = 'table_name';` 命令，确认被查询的表物理存在且状态正常。同时检查应用日志，未发现‘relation does not exist’或‘object not found’类错误，排除了表被删除的可能性。

## 诊断过程

### 告警触发 [T+0m]

监控平台触发告警，显示核心业务数据库的P99查询响应时间从平时的50ms飙升至5秒以上。同时收到多个业务应用超时告警和用户投诉。

**观察到的现象**: OB-004

### 排查过程 [T+5m]

DBA首先登录主库，使用gsql检查当前活动会话和资源使用情况。发现大量会话状态异常。初步怀疑是锁或对象问题。

**观察到的现象**: OB-018, OB-010, OB-005

**执行的命令**:

```sql
gsql -d postgres -p 5432 -c "SELECT pid, usename, application_name, state, wait_event_type, wait_event, query FROM dbe_perf.session_stat_activity WHERE state != 'idle' ORDER BY state_change DESC LIMIT 20;"
```

```sql
gsql -d postgres -p 5432 -c "SELECT locktype, relation::regclass, mode, granted, pid, waitstart FROM pg_catalog.pg_locks WHERE NOT granted ORDER BY waitstart;"
```

```sql
gsql -d postgres -p 5432 -c "SELECT * FROM pg_catalog.pg_class WHERE relname = 'core_transaction_log';"
```

```sql
gsql -d postgres -p 5432 -c "\d+ finance.core_transaction_log"
```

**关键发现**: 1. pg_stat_activity中有超过80个会话状态为'active'，等待事件均为'relation lock'，且查询语句都是针对`finance.core_transaction_log`表的SELECT。2. pg_locks显示这些会话都在等待`core_transaction_log`表的AccessShareLock。3. 有一个单独的会话（来自运维平台）持有着该表的AccessExclusiveLock，其查询为`ALTER TABLE finance.core_transaction_log ADD COLUMN audit_flag BOOLEAN DEFAULT FALSE;`。4. 确认`core_transaction_log`表存在且结构完整。

**考虑的假设**: D3-RC-02, B3-RC-02
**排除的假设**: D3-RC-02 (通过检查表存在性排除), B3-RC-02 (DDL与DML锁冲突是现象，不是根本原因，需要解释为何大量查询被同一个DDL阻塞)

### 根因确认 [T+25m]

深入分析为何业务查询会被一个DDL阻塞。检查业务账号的权限和DDL执行上下文。

**确认根因**: D3-RC-01
**证据**: 执行命令 `gsql -d postgres -p 5432 -c "\dp finance.core_transaction_log"` 查看表权限。发现业务账号`app_user`对该表仅有`INSERT`和`UPDATE`权限，**缺少`SELECT`权限**。然而，应用代码中确实包含对该表的SELECT查询。进一步调查发现，该SELECT操作是通过一个存储过程执行的，而`app_user`对该存储过程有`EXECUTE`权限。在GaussDB/openGauss中，存储过程执行时，默认使用调用者的权限（`SECURITY INVOKER`）来检查其中SQL语句的对象权限。由于`app_user`没有`core_transaction_log`表的`SELECT`权限，当它执行存储过程遇到SELECT该表的语句时，会尝试获取表的AccessShareLock，但此时该锁被正在进行的ALTER TABLE操作持有的AccessExclusiveLock阻塞。这才是导致大规模锁等待的根源。权限缺失使得查询在锁队列中排队，而DDL操作只是触发了这个排队过程。

### 修复措施

立即终止长时间运行的DDL操作以解除锁阻塞，然后修正权限配置。

**修复操作**:

- 1. 使用 `SELECT pg_catalog.pg_terminate_backend(pid);` 终止持有AccessExclusiveLock的DDL会话（在评估该DDL非紧急后）。
- 2. 锁释放后，被阻塞的业务查询迅速完成，系统活跃会话数恢复正常。
- 3. 使用高权限账号执行 `GRANT SELECT ON finance.core_transaction_log TO app_user;` 为业务账号补上SELECT权限。
- 4. 审查数据库权限管理体系，制定规范避免类似权限缺失问题。
