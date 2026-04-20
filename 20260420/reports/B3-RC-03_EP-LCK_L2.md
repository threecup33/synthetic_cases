# 并发转账业务因锁顺序不一致触发死锁导致应用报错

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `B3-RC-03_EP-LCK_L2` |
| 生成模式 | direct |
| 根因 | B3-RC-03 — 锁获取顺序不一致致死锁 |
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
  - `deadlock_timeout` = `1s`
  - `lock_timeout` = `0`
  - `max_connections` = `500`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| B3-RC-03 | RC | 锁获取顺序不一致致死锁 | root_cause |
| OB-010 | OB | 锁等待出现 | intermediate |
| OB-005 | OB | 语句长时间running无进展 | intermediate |
| OB-011 | OB | 死锁日志出现 | surface |

### 因果边

- **B3-RC-03** → **OB-010**: 两个并发事务以不同的顺序请求对同一组资源（例如，表A和表B）的行级锁。事务1先锁A后锁B，事务2先锁B后锁A，导致它们互相等待对方持有的锁，形成循环等待。
- **OB-010** → **OB-005**: 陷入循环等待的事务无法获取到所需的锁，其SQL语句执行被阻塞，在pg_stat_activity中状态保持为‘active’但长时间无进展，等待事件显示为‘lock’。
- **OB-005** → **OB-011**: GaussDB的死锁检测机制（deadlock_timeout）周期性启动，检测到上述循环等待的锁依赖关系后，主动终止其中一个事务（通常是后发起的事务），并在数据库日志（pg_log）中记录死锁详细信息，以解除死锁。

## 诊断过程

### 告警触发 [T+0m]

应用监控告警显示，多个转账业务请求失败，错误日志中包含数据库返回的‘deadlock detected’错误信息。DBA登录数据库主节点，在pg_log/目录下的最新日志文件中发现死锁记录。

**观察到的现象**: OB-011

### 排查过程 [T+5m]

DBA首先检查当前数据库的锁等待和活跃会话情况，以定位涉及死锁的具体事务和SQL。

**观察到的现象**: OB-010, OB-005

**执行的命令**:

```sql
gsql -d postgres -c "SELECT pid, usename, application_name, state, query, wait_event_type, wait_event FROM pg_stat_activity WHERE state = 'active' AND wait_event_type = 'Lock' ORDER BY query_start;"
```

```sql
gsql -d postgres -c "SELECT locktype, database, relation::regclass, pid, mode, granted, fastpath FROM pg_locks WHERE NOT granted ORDER BY pid;"
```

```sql
gsql -d postgres -c "SELECT * FROM dbe_perf.wait_events WHERE wait_event = 'lock';"
```

**关键发现**: 发现有两个会话（pid 1001, 1002）状态为‘active’，等待事件为‘lock’，且查询内容均为涉及账户表的UPDATE操作。pg_locks视图显示这两个会话互相等待对方持有的行级锁。

**考虑的假设**: B3-RC-01, B3-RC-02, B3-RC-03
**排除的假设**: B3-RC-01：检查pg_stat_activity，未发现运行时间极长的未提交事务（事务持续时间均小于1分钟）。, B3-RC-02：检查pg_locks中锁模式，未发现AccessExclusiveLock，且应用日志显示死锁期间无DDL操作。

### 根因确认 [T+15m]

结合数据库死锁日志和应用代码审查，确认根因。

**确认根因**: B3-RC-03
**证据**: 1. 分析数据库死锁日志（pg_log），日志明确显示死锁涉及两个事务：事务T1（pid 1001）持有表`accounts`中`acc_id=1`的行锁，等待`acc_id=2`的行锁；事务T2（pid 1002）持有`acc_id=2`的行锁，等待`acc_id=1`的行锁。
2. 审查应用层‘转账’业务逻辑代码，发现存在两个并发的转账请求：请求A（从账户1转至账户2）和请求B（从账户2转至账户1）。这两个请求在应用服务层被并行处理，调用了同一个存储过程。该存储过程内部对两个账户的更新顺序是固定的（先扣款账户，后入账账户）。但是，由于两个转账请求的‘源账户’和‘目标账户’正好相反，导致它们在数据库层面实际以相反的顺序请求行锁（T1: 1->2, T2: 2->1），形成了循环等待条件。

### 修复措施

修复应用层逻辑，统一锁获取顺序，消除死锁条件。

**修复操作**:

- 修改‘转账’业务对应的存储过程或应用层代码，强制规定对所有账户ID的更新操作必须按照固定的全局顺序（例如，始终按照账户ID升序）进行加锁。
- 在开发测试环境进行并发压力测试，验证修改后死锁不再发生。
- 考虑在业务层面引入队列或分布式锁，对涉及同一组账户的转账请求进行串行化处理，作为更深层次的保障。
