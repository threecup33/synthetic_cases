# 权限不足的DDL操作引发集群级锁等待导致业务查询超时

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `E3-RC-05_EP-QRY_L3` |
| 生成模式 | direct |
| 根因 | E3-RC-05 — 运维账号权限不足 |
| 表象入口 | OB-004 — 查询响应时间异常升高 |
| 入口组 | EP-QRY |
| 复杂度等级 | L2 (score=7) |
| 链路深度 | 4 |
| 涉及 OB 数 | 5 |
| 误导假设数 | 1 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 分布式
- 节点数: 6
- 数据库版本: GaussDB 6.0
- 关键配置:
  - `lock_timeout` = `2min`
  - `max_connections` = `5000`
  - `enable_thread_pool` = `on`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| E3-RC-05 | RC | 运维账号权限不足 | root_cause |
| OB-005 | OB | 语句长时间running无进展 | intermediate |
| OB-012 | OB | 锁等待时间超过lock_timeout | intermediate |
| OB-010 | OB | 锁等待出现 | intermediate |
| OB-018 | OB | pg_stat_activity显示大量active查询 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | surface |

### 因果边

- **E3-RC-05** → **OB-005**: 运维人员使用权限不足的账号执行`ALTER TABLE ... ADD COLUMN`，该DDL需要AccessExclusiveLock。由于权限不足，无法立即获取锁，语句进入等待状态，在pg_stat_activity中显示为长时间running。
- **OB-005** → **OB-012**: 该DDL语句长时间等待AccessExclusiveLock，超过了数据库会话级别的`lock_timeout`（默认2分钟）设置，触发了锁等待超时错误，但会话并未终止，仍在持续等待。
- **OB-012** → **OB-010**: 该DDL语句持有的锁请求阻塞了后续所有试图访问该表的DML操作（如SELECT, UPDATE, INSERT），导致大量业务查询进入锁等待队列。
- **OB-010** → **OB-018**: 大量被阻塞的业务查询会话在`pg_stat_activity`视图中持续显示为`active`状态，因为它们在等待锁释放，无法完成执行。
- **OB-018** → **OB-004**: 前端应用发起的业务查询因等待锁而无法返回结果，导致应用端感知的查询响应时间（RT）异常升高，最终触发应用超时告警和用户投诉。

## 误导假设

### 假设 1: E3-RC-01 — 前置环境条件检查未通过

- 支持该假设的 OB: OB-005, OB-010
- 排除证据: DBA检查了运维操作环境：使用`gsql -d postgres -p 5432 -U omm`可以正常连接集群；使用`cm_ctl query -Cvid`确认集群状态为Normal，所有DN节点在线；检查目标表空间使用率正常。这些表明前置环境（网络、集群状态、资源）均正常，排除了E3-RC-01。问题的特殊性在于特定账号对特定对象的操作权限。

## 诊断过程

### 告警触发 [T+0m]

DBA收到监控告警，显示核心业务应用的数据库查询平均响应时间（P99）从正常的50ms飙升至5秒以上，同时应用日志中出现大量数据库操作超时错误。用户开始投诉页面加载缓慢。

**观察到的现象**: OB-004

### 排查过程 [T+5m]

DBA首先登录数据库，检查当前活动会话和集群状态，试图定位慢查询源头。

**观察到的现象**: OB-005, OB-010, OB-018

**执行的命令**:

```sql
gsql -d mydb -p 5432 -c "SELECT datname, usename, state, query, query_start, now()-query_start as duration FROM pg_stat_activity WHERE state='active' AND query NOT LIKE '%pg_stat_activity%' ORDER BY duration DESC LIMIT 10;"
```

```sql
cm_ctl query -Cvid
```

```sql
gsql -d mydb -p 5432 -c "SELECT locktype, relation::regclass, mode, granted, pid, query FROM pg_locks l JOIN pg_stat_activity a ON l.pid = a.pid WHERE relation = 'core_transaction'::regclass::oid;"
```

**关键发现**: 1. `pg_stat_activity`显示一个来自运维账号`dev_ops`的`ALTER TABLE core_transaction ADD COLUMN new_flag int;`语句已运行超过15分钟（OB-005）。2. 集群状态正常，所有DN在线。3. `pg_locks`视图显示该ALTER语句正在等待`AccessExclusiveLock`，且已阻塞了数十个对`core_transaction`表的SELECT和UPDATE查询（OB-010）。这些被阻塞的查询在`pg_stat_activity`中显示为大量active会话（OB-018）。

**考虑的假设**: E3-RC-01, B3-RC-02
**排除的假设**: E3-RC-01：通过检查集群状态、网络连通性和磁盘空间，确认前置环境无异常。

### 根因确认 [T+25m]

DBA深入分析为何该DDL语句会长时间等待锁。通常AccessExclusiveLock等待可能是由于有长事务或未结束的查询持有该表的锁。但检查未发现。转而检查该运维会话的详细状态和权限。

**确认根因**: E3-RC-05
**证据**: DBA连接到数据库，执行以下命令：`gsql -d mydb -p 5432 -c "SELECT has_table_privilege('dev_ops', 'core_transaction', 'INSERT, UPDATE, DELETE, TRUNCATE, REFERENCES, TRIGGER');"` 发现返回结果为`f`（false）。进一步检查`dev_ops`用户的权限：`\du dev_ops`，发现该用户仅有对`core_transaction`表的`SELECT`权限，没有`ALTER`权限。当`dev_ops`用户执行`ALTER TABLE`时，由于权限不足，该命令不会立即报错，而是会尝试获取所需的`AccessExclusiveLock`。在GaussDB中，权限检查发生在锁获取之后或同时，因此该会话进入等待锁的状态，但由于最终权限校验不通过，它永远无法成功获取锁，也因未超时退出而持续阻塞其他会话。这就是根本原因。

### 修复措施

立即终止阻塞源头会话，为运维账号补授权，并优化运维流程。

**修复操作**:

- 使用高权限账号（如omm）执行：`SELECT pg_terminate_backend(pid);` 终止`dev_ops`执行ALTER TABLE的会话PID。
- 锁被释放后，被阻塞的大量业务查询立即恢复执行，应用响应时间恢复正常。
- 为`dev_ops`账号授予对`core_transaction`表的必要权限：`GRANT ALTER ON core_transaction TO dev_ops;`
- 建立规范：所有线上DDL操作需使用具备足够权限的专用运维账号执行，并在操作前通过脚本预检查权限。
