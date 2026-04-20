# 并发插入违反唯一键约束导致死锁与性能劣化

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `D3-RC-04_EP-LCK_L3` |
| 生成模式 | direct |
| 根因 | D3-RC-04 — 约束冲突（唯一键/外键） |
| 表象入口 | OB-011 — 死锁日志出现 |
| 入口组 | EP-LCK |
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
  - `lock_timeout` = `1min`
  - `deadlock_timeout` = `1s`
  - `max_connections` = `1000`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| D3-RC-04 | RC | 约束冲突（唯一键/外键） | root_cause |
| OB-010 | OB | 锁等待出现 | intermediate |
| OB-005 | OB | 语句长时间running无进展 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | intermediate |
| OB-012 | OB | 锁等待时间超过lock_timeout | intermediate |
| OB-011 | OB | 死锁日志出现 | surface |

### 因果边

- **D3-RC-04** → **OB-010**: 并发事务尝试插入违反唯一键约束的数据，其中一个事务成功插入并持有行锁，其他事务因等待该行锁而被阻塞，形成锁等待。
- **OB-010** → **OB-005**: 被阻塞的事务（等待锁）在 pg_stat_activity 中显示为 'active' 状态，但长时间无进展，因为它们在等待前一个事务释放锁或回滚。
- **OB-005** → **OB-004**: 大量事务因锁等待而长时间运行，导致应用端感知的查询响应时间（P99）显著升高，业务接口超时告警。
- **OB-004** → **OB-012**: 锁等待时间持续累积，最终超过了数据库会话或事务级别的 lock_timeout 参数设置（例如默认的 1 分钟），触发了超时机制。
- **OB-012** → **OB-011**: 当事务A因 lock_timeout 超时而准备回滚释放锁时，事务B恰好获得了该锁并开始执行，而事务A在回滚过程中又尝试获取事务B持有的另一个锁（例如，由于外键约束检查或更新其他相关行），形成了循环等待，数据库检测到后记录死锁日志并回滚其中一个事务。

## 误导假设

### 假设 1: D3-RC-01 — 权限配置错误

- 支持该假设的 OB: OB-011
- 排除证据: DBA 检查了 pg_hba.conf 和数据库角色权限（使用 gsql 执行 `\du` 和 `\dp <table_name>`），确认应用连接用户对目标表拥有 INSERT 权限。同时，死锁日志中的 SQL 语句与权限错误无关，且死锁涉及的事务均已成功建立连接并开始执行，排除了连接或对象级权限问题。

## 诊断过程

### 告警触发 [T+0m]

监控系统显示业务接口 P99 响应时间从 50ms 飙升至 5s，触发告警。同时，应用日志中出现大量 'deadlock detected' 错误，应用无法完成订单创建流程。

**观察到的现象**: OB-004, OB-011

### 排查过程 [T+5m]

DBA 登录主库，首先检查当前活动会话和锁等待情况。

**观察到的现象**: OB-005, OB-010, OB-011

**执行的命令**:

```sql
gsql -d postgres -c "SELECT pid, state, query, wait_event_type, wait_event FROM pg_stat_activity WHERE state = 'active' AND backend_type = 'client backend' ORDER BY query_start;"
```

```sql
gsql -d postgres -c "SELECT locktype, database, relation::regclass, pid, mode, granted FROM pg_locks WHERE pid IN (SELECT pid FROM pg_stat_activity WHERE state = 'active') ORDER BY granted, pid;"
```

```sql
gsql -d postgres -c "SELECT pg_current_xlog_location();"
```

```sql
tail -n 50 /var/log/gaussdb/pg_log/postgresql-*.log | grep -A 5 -B 5 'deadlock'
```

**关键发现**: 1. pg_stat_activity 显示大量 INSERT 语句处于 'active' 状态，wait_event_type 为 'Lock'。2. pg_locks 显示多个会话在等待同一个 relation 上的 RowExclusiveLock。3. 数据库日志中确认存在死锁记录，涉及对表 `orders` 的 INSERT 操作。

**考虑的假设**: D3-RC-01, B3-RC-01, D3-RC-04
**排除的假设**: D3-RC-01：通过检查用户权限和连接配置排除。B3-RC-01：虽然存在长事务持锁现象，但死锁日志显示冲突核心是同一行数据，指向唯一性约束冲突，而非单纯的长事务。

### 根因确认 [T+20m]

深入分析死锁日志和业务逻辑，定位到根本原因是应用层未正确处理业务唯一键，导致高并发下重复数据插入尝试。

**确认根因**: D3-RC-04
**证据**: 1. 分析死锁日志中两个事务的等待图：事务T1插入 (order_id=1001, user_id=200)，事务T2也尝试插入 (order_id=1001, user_id=200)。表 `orders` 在 `(order_id, user_id)` 上有唯一索引。T1先成功插入持有锁，T2等待。2. 当T2等待超时（lock_timeout）准备回滚时，触发了业务代码的重试机制，重试时又发起了新的插入（可能还伴随其他相关表的更新），与T1形成了循环等待。3. 查询 `pg_stat_user_tables` 确认 `orders` 表近期有大量插入。4. 与应用开发确认，在流量高峰时，由于前端防重提交逻辑有漏洞，导致同一订单请求被并发发送多次。

### 修复措施

修复应用层逻辑，并在数据库层进行临时规避与优化。

**修复操作**:

- 紧急措施：指导应用在业务层增加分布式锁或令牌机制，确保同一订单请求在短时间内只能被处理一次。
- 数据库调整：临时增大 `deadlock_timeout` 以减少死锁检测开销（但非根本解决）。建议应用使用 `INSERT ... ON CONFLICT DO NOTHING/UPDATE` 语法（GaussDB/openGauss 支持），或先使用 SELECT FOR UPDATE 在应用层序列化冲突操作。
- 长期优化：审查并加固所有具有唯一约束的表在高并发场景下的写入逻辑，考虑使用序列化隔离级别或乐观锁机制。
