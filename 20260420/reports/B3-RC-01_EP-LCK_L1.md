# 长事务持锁引发并发死锁

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `B3-RC-01_EP-LCK_L1` |
| 生成模式 | direct |
| 根因 | B3-RC-01 — 长事务未及时提交持锁 |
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
  - `deadlock_timeout` = `1s`
  - `lock_timeout` = `0`
  - `max_connections` = `500`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| B3-RC-01 | RC | 长事务未及时提交持锁 | root_cause |
| OB-010 | OB | 锁等待出现 | intermediate |
| OB-011 | OB | 死锁日志出现 | surface |

### 因果边

- **B3-RC-01** → **OB-010**: 一个长事务（Txn-A）持有对表`orders`的`ShareLock`锁（例如，执行了`SELECT FOR UPDATE`）但长时间未提交。后续并发的事务（Txn-B, Txn-C）尝试更新`orders`表中的相同行，需要获取`ExclusiveLock`，因此被Txn-A持有的锁阻塞，形成锁等待链。
- **OB-010** → **OB-011**: 在Txn-A持有锁期间，Txn-B和Txn-C不仅等待Txn-A释放锁，它们自身也可能持有其他表的锁。当Txn-B和Txn-C以不同的顺序尝试获取对方已持有的锁时（例如，Txn-B持有`inventory`锁并等待`orders`锁，而Txn-C持有`orders`锁并等待`inventory`锁），数据库的死锁检测器（deadlock_timeout后）会检测到循环等待，强制中止其中一个事务并记录死锁日志。

## 诊断过程

### 告警触发 [T+0m]

应用日志频繁报出数据库死锁错误（ERROR: deadlock detected），导致部分订单处理失败。

**观察到的现象**: OB-011

### 排查过程 [T+5m]

DBA登录主库，首先检查当前的锁等待情况和活动事务。

**观察到的现象**: OB-010, OB-011, OB-013

**执行的命令**:

```sql
gsql -d postgres -c "SELECT pid, locktype, relation::regclass, mode, granted, fastpath FROM pg_locks WHERE NOT granted;"
```

```sql
gsql -d postgres -c "SELECT pid, state, query, xact_start, now()-xact_start AS duration FROM pg_stat_activity WHERE state <> 'idle' ORDER BY xact_start;"
```

```sql
gsql -d postgres -c "SELECT pg_read_file(pg_current_logfile()) WHERE pg_read_file(pg_current_logfile()) LIKE '%deadlock%' LIMIT 5;"
```

**关键发现**: 1. 发现多个会话在等待`orders`表上的`ExclusiveLock`。2. 发现一个会话（pid=7890）的事务已持续运行超过30分钟（`xact_start`很早），其查询是一个复杂的报表查询，包含`SELECT ... FOR UPDATE`子句。3. 死锁日志显示，死锁涉及`orders`和`inventory`两个表，等待链中包含pid=7890。

**考虑的假设**: B3-RC-03, B3-RC-01
**排除的假设**: B3-RC-03：锁获取顺序不一致致死锁。虽然死锁日志显示循环等待，但进一步分析发现，循环中的关键阻塞源是pid=7890这个长事务。如果该事务及时提交，后续的锁等待链就不会形成，也就不会出现后续事务间的循环等待。因此，根本诱因是长事务持锁。

### 根因确认 [T+15m]

确认长事务是死锁问题的根源。

**确认根因**: B3-RC-01
**证据**: 1. 通过`pg_stat_activity`确认pid=7890事务持续时间异常长（>30分钟）。2. 通过`pg_locks`确认该事务持有`orders`表上大量的`ShareLock`（`FOR UPDATE`导致）。3. 死锁日志中的等待图显示，其他事务（如pid=8012, pid=8015）都在等待pid=7890持有的锁。4. 与应用团队确认，该长事务是一个后台报表任务，未设置合理的执行超时和提交时机。

### 修复措施

终止阻塞源长事务，并优化应用逻辑。

**修复操作**:

- 使用`SELECT pg_terminate_backend(7890);`终止长时间持有锁的会话。
- 立即恢复被阻塞的业务操作。
- 与开发团队协作，为后台报表任务增加`statement_timeout`和`idle_in_transaction_session_timeout`参数设置，避免长事务。
- 审查业务逻辑，确保`SELECT FOR UPDATE`在事务中尽快完成并提交。
