# 并发INSERT ON DUPLICATE KEY UPDATE触发唯一键约束冲突导致死锁

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `D3-RC-04_EP-LCK_L2` |
| 生成模式 | direct |
| 根因 | D3-RC-04 — 约束冲突（唯一键/外键） |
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

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| D3-RC-04 | RC | 约束冲突（唯一键/外键） | root_cause |
| OB-010 | OB | 锁等待出现 | intermediate |
| OB-005 | OB | 语句长时间running无进展 | intermediate |
| OB-011 | OB | 死锁日志出现 | surface |

### 因果边

- **D3-RC-04** → **OB-010**: 应用并发执行多个INSERT ... ON DUPLICATE KEY UPDATE语句，试图插入违反唯一键约束的相同记录。每个事务在插入阶段会获取目标行的意向排他锁（IX锁），在检测到唯一键冲突后，需要将插入操作回滚并转为更新操作，此过程涉及锁的转换和等待，导致事务间相互等待对方持有的行锁。
- **OB-010** → **OB-005**: 由于锁等待，多个并发事务中的INSERT语句被阻塞，无法继续执行。在pg_stat_activity视图中，这些会话的状态显示为‘active’，但查询执行时间（query_start）远早于当前时间，且等待事件类型（wait_event_type）为‘Lock’，表明它们正在等待锁资源，导致语句长时间处于running状态但无实际进展。
- **OB-005** → **OB-011**: 当两个或多个被阻塞的事务，其持有的锁和等待的锁形成循环依赖时，GaussDB的死锁检测器（deadlock_timeout后触发）会检测到这一情况。检测器会选择一个事务作为牺牲品（victim），强制其回滚以打破死锁循环，并在数据库日志（pg_log）中记录详细的死锁信息，包括参与事务的PID、等待的锁类型和对象ID。

## 诊断过程

### 告警触发 [T+0m]

监控系统告警显示数据库主节点日志中出现死锁记录。应用侧反馈部分订单处理请求超时失败，报错信息包含‘deadlock detected’。

**观察到的现象**: OB-011

### 排查过程 [T+5m]

登录主库，首先检查当前活动会话和锁等待情况。

**观察到的现象**: OB-005, OB-010

**执行的命令**:

```sql
gsql -d postgres -c "SELECT pid, state, query_start, now()-query_start AS duration, wait_event_type, wait_event, query FROM dbe_perf.session_stat_activity WHERE state='active' AND pid <> pg_backend_pid() ORDER BY duration DESC;"
```

```sql
gsql -d postgres -c "SELECT locktype, database, relation, page, tuple, virtualxid, transactionid, classid, objid, objsubid, mode, granted, pid, waitstart FROM pg_locks WHERE NOT granted ORDER BY waitstart;"
```

```sql
gsql -d postgres -c "\! tail -n 50 /gaussdb/data/db1/pg_log/postgresql-$(date +%Y-%m-%d)_*.log | grep -A 20 -B 5 'deadlock detected'"
```

**关键发现**: 发现多个会话（pid: 1001, 1002, 1003）执行时间超过30秒，状态为active，等待事件为tuple锁。锁视图显示这些会话在等待同一个表（relation: 16384）上特定元组（tuple）的ExclusiveLock。日志中最新死锁报告显示，事务1001和1002在等待对方持有的元组锁，涉及的SQL均为对表‘t_order’的INSERT ... ON DUPLICATE KEY UPDATE操作。

**考虑的假设**: B3-RC-01, B2-RC-01
**排除的假设**: B3-RC-01: 长事务持锁。检查了相关事务的xact_start时间，发现它们都是在最近几秒内开始的，并非长事务。, B2-RC-01: 行锁等待。现象符合，但需要进一步确定行锁冲突的具体原因。

### 根因确认 [T+15m]

分析死锁日志中的SQL语句和表结构，并与应用开发人员确认业务逻辑。

**确认根因**: D3-RC-04
**证据**: 1. 表‘t_order’在字段（order_id, region）上定义了唯一复合索引。2. 死锁日志中事务1001和1002的SQL语句完全一致，尝试插入的（order_id, region）值也相同。3. INSERT ... ON DUPLICATE KEY UPDATE在遇到唯一键冲突时，会先尝试插入（获取行锁），冲突后回滚插入部分再转为更新（需要获取或转换同一行的锁）。当两个事务并发执行此操作，针对同一行数据，可能形成事务A持有该行的插入意向锁等待事务B的锁，同时事务B持有锁等待事务A的锁，从而形成死锁。这正是约束冲突引发的典型并发锁问题。

### 修复措施

修复措施

**修复操作**:

- 短期：通知应用方暂时降低该批次任务的并发度。使用gsql杀死一个死锁牺牲品会话以解除阻塞：`SELECT pg_terminate_backend(1001);`
- 长期：1. 建议应用修改逻辑，在业务层对（order_id, region）进行哈希分片或使用分布式锁，确保同一键值的请求串行执行。2. 如果业务允许，可考虑使用`INSERT ... ON CONFLICT DO UPDATE`（GaussDB语法）并调整冲突处理逻辑，但需评估其锁行为。3. 在代码审查中加入对高并发下唯一键冲突处理的检查。
