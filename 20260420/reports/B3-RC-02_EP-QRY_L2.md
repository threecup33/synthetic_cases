# 业务高峰期执行DDL导致关键业务查询大面积超时

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `B3-RC-02_EP-QRY_L2` |
| 生成模式 | direct |
| 根因 | B3-RC-02 — DDL操作与DML争AccessExclusiveLock |
| 表象入口 | OB-004 — 查询响应时间异常升高 |
| 入口组 | EP-QRY |
| 复杂度等级 | L2 (score=4) |
| 链路深度 | 3 |
| 涉及 OB 数 | 3 |
| 误导假设数 | 0 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 主备
- 节点数: 2
- 数据库版本: openGauss 5.0.0
- 关键配置:
  - `lock_timeout` = `1min`
  - `statement_timeout` = `0`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| B3-RC-02 | RC | DDL操作与DML争AccessExclusiveLock | root_cause |
| OB-010 | OB | 锁等待出现 | intermediate |
| OB-005 | OB | 语句长时间running无进展 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | surface |

### 因果边

- **B3-RC-02** → **OB-010**: 业务高峰期，运维人员在主库执行了`ALTER TABLE orders ADD COLUMN new_flag INT DEFAULT 0;`。该DDL操作需要获取目标表的AccessExclusiveLock，这是最高级别的锁，会阻塞所有其他锁请求。与此同时，大量并发的DML（如INSERT、UPDATE、SELECT）正在访问同一张表，这些操作需要获取AccessShareLock或RowExclusiveLock，因此被DDL操作阻塞，形成锁等待队列。
- **OB-010** → **OB-005**: 由于DDL操作执行时间较长（表较大，需要重写表文件），导致后续所有需要访问该表的DML操作长时间处于等待锁的状态。在`pg_stat_activity`视图中，这些会话的`wait_event_type`为`Lock`，`state`为`active`，但执行时间（`query_start`）远早于当前时间，表现为语句长时间运行但无实际进展。
- **OB-005** → **OB-004**: 大量关键业务查询（如订单查询、库存更新）因等待锁而停滞，无法返回结果。应用端设置的查询超时时间（如30秒）被触发，用户端感知为页面加载缓慢或操作超时，整体查询响应时间（P99）从正常的毫秒级飙升至数十秒，引发用户投诉和应用告警。

## 诊断过程

### 告警触发 [T+0m]

监控系统显示核心业务数据库的P99查询响应时间从约50ms突增至超过30秒，触发告警。同时，应用日志中出现大量数据库操作超时错误，用户反馈订单页面无法加载。

**观察到的现象**: OB-004

### 排查过程 [T+5m]

DBA通过gsql连接到主库，首先检查当前活动会话和资源使用情况。

**观察到的现象**: OB-010, OB-005

**执行的命令**:

```sql
gsql -d postgres -p 5432 -c "SELECT pid, usename, application_name, state, wait_event_type, wait_event, query_start, query FROM pg_stat_activity WHERE state != 'idle' ORDER BY query_start;"
```

```sql
gsql -d postgres -p 5432 -c "SELECT * FROM dbe_perf.wait_events WHERE wait_event = 'relation extension' OR wait_event LIKE '%lock%';"
```

```sql
gsql -d postgres -p 5432 -c "SELECT locktype, relation::regclass, mode, granted, pid, fastpath FROM pg_locks WHERE relation = 'orders'::regclass::oid;"
```

**关键发现**: 1. `pg_stat_activity`显示有数十个会话的`state`为`active`，`wait_event_type`为`Lock`，`wait_event`为`relation`，且`query_start`时间已过去数分钟。这些会话的查询均为对`orders`表的SELECT或UPDATE操作。2. 其中一个会话（pid=7890）正在执行`ALTER TABLE orders ADD COLUMN ...`。3. `pg_locks`视图确认，pid=7890的会话持有对`orders`表的`AccessExclusiveLock`，而其他会话正在等待`AccessShareLock`或`RowExclusiveLock`。

**考虑的假设**: B1-RC-01, C1-RC-01, B3-RC-02
**排除的假设**: B1-RC-01 (缺少必要索引)：检查慢查询语句的执行计划，确认相关查询已使用索引，排除全表扫描导致性能下降。, C1-RC-01 (大量并发全表扫描)：系统整体CPU使用率仅为60%，未达到瓶颈，且等待事件明确为锁，而非CPU争抢。

### 根因确认 [T+15m]

结合锁等待信息和活动会话查询，确认根因为DDL操作与业务DML的锁冲突。

**确认根因**: B3-RC-02
**证据**: 1. 锁视图（`pg_locks`）清晰显示一个会话（DDL）持有`AccessExclusiveLock`，而大量业务会话在等待较低级别的锁。2. 活动会话视图（`pg_stat_activity`）显示所有被阻塞的会话都在访问同一张表`orders`，且等待时间与DDL开始时间吻合。3. 与运维团队确认，在告警发生前约5分钟，确实在业务库执行了给`orders`表加字段的变更。

### 修复措施

1. 立即评估DDL操作的进度和剩余时间。由于表较大，预计还需10分钟完成。2. 与业务方沟通后，决定中断DDL操作以快速恢复业务。使用`SELECT pg_cancel_backend(7890);`取消DDL会话。3. 锁释放后，被阻塞的业务查询立即开始执行并陆续完成，监控指标恢复正常。4. 制定运维规范：禁止在业务高峰期对核心大表执行DDL；必须使用`lock_timeout`参数（如`SET lock_timeout = '5s';`）执行DDL，避免长时间阻塞；此类变更应在维护窗口进行，或使用在线DDL工具（如pt-online-schema-change的逻辑，但需评估GaussDB/openGauss兼容性）。

**修复操作**:

- 使用pg_cancel_backend中断DDL会话
- 恢复业务后，在低峰期重新执行DDL并设置lock_timeout
- 修订运维变更流程，增加锁影响评估和窗口限制
