# 业务高峰DDL加列操作引发大规模锁等待致查询超时

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `B3-RC-02_EP-QRY_L1` |
| 生成模式 | direct |
| 根因 | B3-RC-02 — DDL操作与DML争AccessExclusiveLock |
| 表象入口 | OB-004 — 查询响应时间异常升高 |
| 入口组 | EP-QRY |
| 复杂度等级 | L2 (score=3) |
| 链路深度 | 2 |
| 涉及 OB 数 | 2 |
| 误导假设数 | 0 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 主备
- 节点数: 3
- 数据库版本: openGauss 5.0.0
- 关键配置:
  - `lock_timeout` = `1min`
  - `max_connections` = `1000`
  - `shared_buffers` = `32GB`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| B3-RC-02 | RC | DDL操作与DML争AccessExclusiveLock | root_cause |
| OB-010 | OB | 锁等待出现 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | surface |

### 因果边

- **B3-RC-02** → **OB-010**: 运维人员在业务高峰时段对核心业务表执行了ALTER TABLE ADD COLUMN操作，该DDL需要获取AccessExclusiveLock。此时，大量并发的DML（如SELECT, UPDATE）正在该表上运行，它们持有或正在等待AccessShareLock或RowExclusiveLock。AccessExclusiveLock与这些锁互斥，导致DDL操作阻塞，并反过来阻塞后续所有试图获取该表任何锁的DML操作，形成锁等待队列。
- **OB-010** → **OB-004**: 大量DML查询（特别是UPDATE和SELECT）因等待DDL持有的AccessExclusiveLock而进入等待状态。这些查询的等待时间被计入其执行时间，导致其响应时间从正常的毫秒级飙升至数秒甚至数十秒，触发应用超时告警。

## 诊断过程

### 告警触发 [T+0m]

DBA收到应用监控告警，显示核心交易系统的多个查询接口响应时间（P99）从平均50ms突增至超过5秒，大量请求超时，用户投诉无法完成交易。数据库监控显示整体QPS下降，但活跃连接数居高不下。

**观察到的现象**: OB-004

### 排查过程 [T+5m]

DBA立即通过gsql连接到主库，检查当前活动会话和锁等待情况。

**观察到的现象**: OB-010

**执行的命令**:

```sql
gsql -d postgres -p 5432 -c "SELECT pid, usename, application_name, state, query, wait_event_type, wait_event FROM pg_stat_activity WHERE state != 'idle' AND datname = 'trade_db' ORDER BY query_start;"
```

```sql
gsql -d postgres -p 5432 -c "SELECT w1.pid AS waiting_pid, w1.usename AS waiting_user, w1.query AS waiting_query, w2.pid AS blocking_pid, w2.usename AS blocking_user, w2.query AS blocking_query, w2.state AS blocking_state FROM pg_stat_activity w1 JOIN pg_locks l1 ON w1.pid = l1.pid AND NOT l1.granted JOIN pg_locks l2 ON l1.relation = l2.relation AND l2.granted JOIN pg_stat_activity w2 ON l2.pid = w2.pid WHERE w1.wait_event_type = 'Lock';"
```

```sql
gsql -d postgres -p 5432 -c "SELECT relation::regclass, locktype, mode, granted, pid, pg_blocking_pids(pid) FROM pg_locks WHERE relation = 'public.order_main'::regclass;"
```

**关键发现**: 发现大量会话（pid）的wait_event_type为'Lock'，状态为'active'。锁等待查询显示，超过200个会话在等待同一个pid（例如pid 7890）。进一步查询发现，pid 7890正在执行一条`ALTER TABLE order_main ADD COLUMN new_remark text;`的DDL语句，且该会话持有对`order_main`表的`AccessExclusiveLock`。而所有被阻塞的会话都在尝试获取该表的`AccessShareLock`或`RowExclusiveLock`。

**考虑的假设**: B1-RC-10, B3-RC-01
**排除的假设**: B1-RC-10 (连接数过高致资源争抢): 检查max_connections配置和当前连接数，发现连接数虽高但未达到上限，且CPU、内存使用率正常，排除单纯资源耗尽。, B3-RC-01 (长事务未及时提交持锁): 检查所有长事务，未发现长时间持有锁的UPDATE或DELETE事务。阻塞源是一个明确的DDL操作。

### 根因确认 [T+15m]

确认根因为不当时间执行的DDL操作与业务DML产生锁冲突。

**确认根因**: B3-RC-02
**证据**: 1. 阻塞链顶端会话（pid 7890）的查询为`ALTER TABLE order_main ADD COLUMN ...`，这是一个需要`AccessExclusiveLock`的DDL。2. 被阻塞的会话查询均为对`order_main`表的SELECT或UPDATE操作，需要`AccessShareLock`或`RowExclusiveLock`。3. 根据GaussDB/openGauss锁兼容性矩阵，`AccessExclusiveLock`与`AccessShareLock`和`RowExclusiveLock`均不兼容。4. 该DDL在上午10点（业务高峰）执行，与大量并发DML冲突，是导致大规模锁等待和查询响应时间飙升的直接原因。

### 修复措施

与业务方和运维发起者沟通后，采取紧急措施并制定规范。

**修复操作**:

- 紧急联系DDL执行者，在评估业务影响后，协商后决定终止（`SELECT pg_terminate_backend(7890);`）该DDL会话。DDL终止后，锁被释放，等待队列中的DML查询立即恢复执行。
- 监控显示查询响应时间在1分钟内恢复正常。
- 制定并宣导数据库变更规范：所有DDL操作必须在审批后，于预设的低峰期（如凌晨）变更窗口执行。
- 建议在后续执行类似DDL前，先使用`LOCK TABLE order_main IN SHARE UPDATE EXCLUSIVE MODE;`（与DML兼容性更高的锁）进行预检查或采用在线DDL工具（如pt-online-schema-change的逻辑，但需评估GaussDB兼容性）。
