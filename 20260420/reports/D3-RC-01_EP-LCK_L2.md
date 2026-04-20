# 因应用账号UPDATE权限缺失引发的级联锁等待与死锁

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `D3-RC-01_EP-LCK_L2` |
| 生成模式 | direct |
| 根因 | D3-RC-01 — 权限配置错误 |
| 表象入口 | OB-011 — 死锁日志出现 |
| 入口组 | EP-LCK |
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
  - `lock_timeout` = `0`
  - `deadlock_timeout` = `1s`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| D3-RC-01 | RC | 权限配置错误 | root_cause |
| OB-010 | OB | 锁等待出现 | intermediate |
| OB-012 | OB | 锁等待时间超过lock_timeout | intermediate |
| OB-011 | OB | 死锁日志出现 | surface |

### 因果边

- **D3-RC-01** → **OB-010**: 应用账号`app_user`缺少对关键业务表`orders`的`UPDATE`权限。当应用尝试执行`UPDATE orders SET status='processed' WHERE ...`时，由于权限不足，语句无法获取目标元组的行锁，转而尝试获取该表的`AccessShareLock`以等待权限检查通过，这阻塞了其他并发事务对同一表的正常DML操作，导致锁等待。
- **OB-010** → **OB-012**: 由于权限检查失败导致的锁等待没有超时机制（不同于行锁等待），等待会话会一直持有`AccessShareLock`并阻塞后续DML。被阻塞的DML事务因`lock_timeout`（默认0，即无限等待）设置，其锁等待时间持续累积，最终超过应用或数据库层面感知的合理阈值，表现为语句卡住。
- **OB-012** → **OB-011**: 场景中存在事务T1（无权限UPDATE，持有表级`AccessShareLock`等待）、T2（正常SELECT，持有`AccessShareLock`）、T3（正常UPDATE，需要`RowExclusiveLock`）。T3等待T1释放`AccessShareLock`，T1等待权限（隐式），T2完成后，若T1因超时或应用重试被取消，其锁释放顺序可能与T3的锁获取产生循环依赖，在特定并发时序下，GaussDB的死锁检测器会发现此循环并报告死锁，杀死其中一个事务。

## 诊断过程

### 告警触发 [T+0m]

应用监控告警显示，多个订单处理事务失败，错误日志中包含`deadlock detected`。DBA登录数据库，在`pg_log`目录下的日志文件中确认存在死锁报告。

**观察到的现象**: OB-011

### 排查过程 [T+5m]

DBA首先分析死锁日志，发现涉及事务在等待`AccessShareLock`和`RowExclusiveLock`。随后检查当前锁状态和慢查询。

**观察到的现象**: OB-010, OB-012, OB-005

**执行的命令**:

```sql
gsql -d postgres -c "SELECT pid, locktype, relation::regclass, mode, granted, fastpath FROM pg_locks WHERE relation = 'orders'::regclass;"
```

```sql
gsql -d postgres -c "SELECT pid, query, state, wait_event_type, wait_event FROM dbe_perf.session_stat WHERE query LIKE '%orders%';"
```

```sql
gsql -d postgres -c "SELECT * FROM pg_stat_activity WHERE state = 'active' AND now() - state_change > interval '10 seconds';"
```

**关键发现**: 1. 发现多个会话在`orders`表上持有或等待`AccessShareLock`。2. `pg_stat_activity`显示有UPDATE语句状态为`active`但长时间无进展，等待事件类型为`Lock`。3. 其中一个会话的查询是`UPDATE orders SET status='processed' WHERE order_id=...`，但其用户上下文显示为`app_user`。

**考虑的假设**: B3-RC-01, B3-RC-04, D3-RC-01
**排除的假设**: B3-RC-01 (长事务未提交持锁)：检查`pg_stat_activity`和`pg_locks`，未发现持有锁的长时间空闲事务。, B3-RC-04 (大批量更新未分批执行)：死锁日志和当前活动查询显示的是基于主键的单行更新，并非大批量操作。

### 根因确认 [T+15m]

怀疑权限问题。直接测试应用账号对目标表的权限，并追溯权限变更历史。

**确认根因**: D3-RC-01
**证据**: 执行命令 `gsql -d postgres -U app_user -c "UPDATE orders SET status='test' WHERE order_id=-1;"` 直接返回错误 `ERROR: permission denied for table orders`。进一步检查权限：`gsql -d postgres -c "\dp orders"` 发现`app_user`只有`SELECT, INSERT`权限，缺少`UPDATE`权限。与运维记录核对，前一天有权限清理操作误移除了`app_user`对`orders`表的`UPDATE`权限。

### 修复措施

修复权限配置，并观察系统恢复情况。

**修复操作**:

- 使用高权限账号执行：`gsql -d postgres -c "GRANT UPDATE ON orders TO app_user;"`
- 通知应用团队重启或重连应用连接池，使新权限生效。
- 监控锁等待和死锁日志，确认告警消除，业务恢复正常。
