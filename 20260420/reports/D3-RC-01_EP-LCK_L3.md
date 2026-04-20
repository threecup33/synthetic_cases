# 因UPDATE权限缺失引发的连锁锁等待与死锁

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `D3-RC-01_EP-LCK_L3` |
| 生成模式 | direct |
| 根因 | D3-RC-01 — 权限配置错误 |
| 表象入口 | OB-011 — 死锁日志出现 |
| 入口组 | EP-LCK |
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
  - `lock_timeout` = `120s`
  - `deadlock_timeout` = `1s`
  - `max_connections` = `500`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| D3-RC-01 | RC | 权限配置错误 | root_cause |
| OB-010 | OB | 锁等待出现 | intermediate |
| OB-012 | OB | 锁等待时间超过lock_timeout | intermediate |
| OB-005 | OB | 语句长时间running无进展 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | intermediate |
| OB-011 | OB | 死锁日志出现 | surface |

### 因果边

- **D3-RC-01** → **OB-010**: 由于用户权限配置错误，应用A的会话无法对表t1执行UPDATE操作，但可以执行SELECT。应用B的会话拥有UPDATE权限。当应用A尝试UPDATE时，会因权限不足而阻塞，等待获取表锁，而应用B的正常UPDATE操作会持有锁，从而形成锁等待。
- **OB-010** → **OB-012**: 应用A的UPDATE请求因权限不足被持续阻塞，无法获取锁。由于业务逻辑，应用A会重试该操作，导致多个会话在同一个对象上排队等待锁。这些等待时间累积，超过了数据库配置的lock_timeout（默认120s），触发超时错误并释放锁。
- **OB-012** → **OB-005**: 锁等待超时后，应用A的会话会回滚当前语句并重试。由于根本的权限问题未解决，重试的UPDATE操作再次进入锁等待队列，从外部看，该UPDATE语句长时间处于‘running’状态但没有任何进展，因为大部分时间在等待锁或等待超时。
- **OB-005** → **OB-004**: 大量涉及表t1的UPDATE请求长时间卡在锁等待和超时重试的循环中，无法完成。这导致依赖这些UPDATE结果的后端业务接口响应时间显著变慢，整体查询（事务）的响应时间异常升高。
- **OB-004** → **OB-011**: 业务系统为应对接口超时，并发触发了更多补偿性事务。这些新事务与原有被阻塞的事务在访问表t1和关联表t2时，因锁等待和超时回滚的时序交错，形成了循环等待资源（例如，T1锁住t1等待t2，T2锁住t2等待t1），最终被GaussDB死锁检测器捕获，在pg_log中生成死锁日志。

## 误导假设

### 假设 1: D3-RC-02 — 目标对象被删除（表/序列/函数）

- 支持该假设的 OB: OB-005, OB-004
- 排除证据: DBA使用gsql连接数据库，执行 `\d+ schema1.t1` 和 `\d+ schema1.t2` 命令，确认表t1和t2均存在且结构完整。进一步查询 `SELECT * FROM pg_catalog.pg_class WHERE relname IN ('t1', 't2');` 也显示表对象OID正常，排除了表被删除的可能性。应用日志中的错误信息是‘死锁’而非‘关系不存在’也佐证了这一点。

## 诊断过程

### 告警触发 [T+0m]

监控平台显示核心业务接口平均响应时间从50ms飙升至5秒以上（OB-004）。同时，应用日志中开始大量出现‘deadlock detected’错误告警（OB-011）。DBA登录数据库服务器，在 $GAUSSLOG/pg_log/postgresql-*.log 中也发现了对应的死锁详情记录。

**观察到的现象**: OB-004, OB-011

### 排查过程 [T+10m]

DBA首先检查当前活动会话和锁信息。通过gsql执行查询，分析死锁根源。

**观察到的现象**: OB-005, OB-010

**执行的命令**:

```sql
gsql -d postgres -c "SELECT pid, usename, application_name, state, query FROM dbe_perf.session_stat_activity WHERE query LIKE '%t1%' OR query LIKE '%t2%';"
```

```sql
gsql -d postgres -c "SELECT locktype, relation::regclass, mode, granted, pid, fastpath FROM pg_catalog.pg_locks WHERE relation IN (SELECT oid FROM pg_class WHERE relname IN ('t1', 't2')) ORDER BY pid;"
```

```sql
gsql -d postgres -c "SELECT * FROM dbe_perf.wait_events WHERE wait_event_type = 'Lock';"
```

```sql
tail -n 100 $GAUSSLOG/pg_log/postgresql-*.log | grep -A 20 -B 5 'deadlock detected'
```

**关键发现**: 发现多个会话（来自应用A）的查询状态为‘active’，但执行语句 `UPDATE schema1.t1 SET ...` 长时间未完成（OB-005）。pg_locks视图显示这些会话在等待`t1`表的RowExclusiveLock。同时，另一些会话（来自应用B）持有`t1`和`t2`表的锁。wait_events视图确认存在大量的锁等待（OB-010）。死锁日志分析表明，循环等待涉及`t1`和`t2`表。

**考虑的假设**: D3-RC-02, B3-RC-01
**排除的假设**: D3-RC-02：通过检查确认表t1和t2存在（证据见red_herrings）。, B3-RC-01（长事务持锁）：检查了持有锁的会话，其事务开始时间并不长，且业务逻辑表明它们应在毫秒级完成，排除了单纯的长事务问题。

### 根因确认 [T+25m]

DBA注意到所有被阻塞的UPDATE会话都来自同一个应用用户`app_user_a`。尝试在测试环境模拟该用户操作。同时，检查这些会话近期是否有报错。

**执行的命令**:

```sql
gsql -d postgres -U app_user_a -c "UPDATE schema1.t1 SET col1='test' WHERE id=1;"
```

```sql
gsql -d postgres -c "SELECT rolname, rolcreatetable, rolcreatedb, rolcanlogin FROM pg_catalog.pg_roles WHERE rolname='app_user_a';"
```

```sql
gsql -d postgres -c "\ddp"
```

```sql
gsql -d postgres -c "SELECT * FROM pg_catalog.pg_stat_statements WHERE queryid IN (SELECT queryid FROM pg_catalog.pg_stat_statements WHERE query LIKE 'UPDATE schema1.t1%') ORDER BY total_time DESC LIMIT 5;"
```

**确认根因**: D3-RC-01
**证据**: 1. 直接以`app_user_a`身份执行UPDATE失败，提示权限不足（ERROR: permission denied for table t1）。2. 查询权限分配（\ddp）发现，`app_user_a`对`schema1.t1`只有SELECT权限，没有UPDATE权限。而应用B的用户`app_user_b`拥有UPDATE权限。3. 结合之前观察到的锁等待和超时（OB-012，通过分析pg_stat_statements中该UPDATE语句的`blk_read_time`和`blk_write_time`异常高，且`calls`次数远超预期，推断出超时重试），确认根本原因是权限配置错误：应用A的用户缺少UPDATE权限，导致其UPDATE请求被阻塞，进而引发连锁超时和死锁。

### 修复措施

修正用户权限，并优化应用重试逻辑。

**修复操作**:

- 在业务低峰期，使用管理员账号执行：`GRANT UPDATE ON schema1.t1 TO app_user_a;`
- 与开发团队沟通，审查应用A的权限申请流程，确保上线前完成权限验证。
- 建议应用侧对因权限、锁超导致的失败重试增加指数退避和熔断机制，避免雪崩。
- 观察监控，确认死锁告警消失，接口响应时间恢复正常。
