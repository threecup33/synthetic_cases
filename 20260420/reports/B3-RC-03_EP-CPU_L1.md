# 并发转账业务锁序不一致引发死锁，导致CPU使用率飙升

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `B3-RC-03_EP-CPU_L1` |
| 生成模式 | direct |
| 根因 | B3-RC-03 — 锁获取顺序不一致致死锁 |
| 表象入口 | OB-016 — CPU使用率持续超过90% |
| 入口组 | EP-CPU |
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
  - `max_connections` = `1000`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| B3-RC-03 | RC | 锁获取顺序不一致致死锁 | root_cause |
| OB-011 | OB | 死锁日志出现 | intermediate |
| OB-016 | OB | CPU使用率持续超过90% | surface |

### 因果边

- **B3-RC-03** → **OB-011**: 两个并发事务以相反的顺序请求对同一组行加排他锁（例如，事务A先锁行R1再锁行R2，事务B先锁行R2再锁行R1），形成循环等待，触发数据库死锁检测机制并记录死锁日志。
- **OB-011** → **OB-016**: 死锁发生后，数据库会强制中止其中一个事务以解除死锁。被中止的事务需要回滚，其持有的锁被释放，同时触发新的查询重试。大量事务因死锁回滚和重试，导致短时间内大量CPU资源被消耗在锁管理、事务回滚和查询重新执行上，使得CPU使用率持续超过90%。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发CPU使用率告警，显示数据库主节点CPU使用率持续超过95%，持续5分钟。通过gsql连接数据库，观察到大量活跃会话，系统响应缓慢。

**观察到的现象**: OB-016

### 排查过程 [T+5m]

首先怀疑是慢查询或资源争抢。使用gsql连接到主库，查询当前活跃会话和锁等待情况。

**观察到的现象**: OB-018

**执行的命令**:

```sql
gsql -d postgres -c "SELECT pid, query, state, wait_event_type, wait_event FROM dbe_perf.session WHERE state='active';"
```

```sql
gsql -d postgres -c "SELECT locktype, relation::regclass, mode, granted, pid FROM pg_locks WHERE mode LIKE '%ExclusiveLock%' OR mode = 'ShareLock' ORDER BY pid;"
```

```sql
gsql -d postgres -c "SELECT * FROM dbe_perf.wait_events WHERE wait_status='waiting';"
```

**关键发现**: 发现大量会话处于‘active’状态，但未观察到明显的行锁或对象锁长时间等待（wait_event_type 不为 Lock）。检查数据库日志（pg_log）。

**考虑的假设**: C1-RC-02, B3-RC-01
**排除的假设**: C1-RC-02 (高并发短查询CPU争抢)：虽然CPU高，但查询本身并不复杂，且历史同期并发量未变，暂不支持。, B3-RC-01 (长事务未及时提交持锁)：未发现持有锁且长时间不提交的事务（通过查询pg_stat_activity的xact_start时间）。

### 根因确认 [T+10m]

检查数据库日志发现关键线索。

**执行的命令**:

```sql
tail -100 /gaussdb/data/db1/pg_log/postgresql-*.log | grep -A 5 -B 5 'deadlock'
```

**确认根因**: B3-RC-03
**证据**: 在数据库日志中频繁发现死锁报告。日志片段显示：'deadlock detected'，并详细描述了两个事务互相等待对方持有的锁：事务 12345 在等待事务 67890 对表 `accounts` 中 `tid=1001` 的行锁，而事务 67890 同时在等待事务 12345 对 `tid=1002` 的行锁。结合业务代码审查，确认是并发执行的两个‘转账’存储过程，一个从账户A转到B，另一个从B转到A，在更新账户余额时，由于应用层未规定固定的锁获取顺序（例如始终按账户ID升序加锁），导致在高并发下以相反顺序请求行锁，从而触发死锁。

### 修复措施

修复应用层逻辑，强制规定锁获取顺序。

**修复操作**:

- 紧急与开发团队沟通，定位到引发死锁的‘转账’业务逻辑代码。
- 修改存储过程，在更新多个账户前，先按照账户ID进行排序，确保所有并发事务都以相同的顺序（例如升序）请求对账户行的排他锁。
- 重启应用服务，使修改生效。
- 观察监控，CPU使用率在几分钟内回落至正常水平（30%以下），死锁日志消失。
