# 业务高峰时段ALTER TABLE DDL与并发DML争锁引发死锁

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `B3-RC-02_EP-LCK_L2` |
| 生成模式 | direct |
| 根因 | B3-RC-02 — DDL操作与DML争AccessExclusiveLock |
| 表象入口 | OB-011 — 死锁日志出现 |
| 入口组 | EP-LCK |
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
  - `deadlock_timeout` = `1s`
  - `max_connections` = `1000`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| B3-RC-02 | RC | DDL操作与DML争AccessExclusiveLock | root_cause |
| OB-010 | OB | 锁等待出现 | intermediate |
| OB-005 | OB | 语句长时间running无进展 | intermediate |
| OB-011 | OB | 死锁日志出现 | surface |

### 因果边

- **B3-RC-02** → **OB-010**: 业务应用在事务中执行UPDATE操作，对目标行获取了RowExclusiveLock。同时，运维脚本在另一个会话中执行ALTER TABLE ADD COLUMN DDL，该操作需要获取目标表的AccessExclusiveLock。由于UPDATE持有的RowExclusiveLock与DDL需要的AccessExclusiveLock冲突，DDL操作进入等待队列，形成锁等待。
- **OB-010** → **OB-005**: DDL操作因等待AccessExclusiveLock而阻塞，在pg_stat_activity中显示为‘active’但长时间无进展。同时，后续新的业务DML（如SELECT）尝试访问同一张表，由于DDL请求的AccessExclusiveLock会阻塞后续所有其他锁的获取，这些新的DML查询也进入等待状态，表现为语句长时间running。
- **OB-005** → **OB-011**: 在DDL等待锁期间，最初持有RowExclusiveLock的UPDATE事务，由于其业务逻辑复杂，又尝试去访问另一张正在被第三个会话中的事务以ShareLock锁定的表。而第三个会话的事务，又因业务需要尝试去获取被DDL阻塞的那张表的锁。三个会话（UPDATE事务、DDL会话、第三个事务）形成了循环等待资源（锁）的依赖关系，触发了数据库的死锁检测机制，在日志中生成死锁报告。

## 诊断过程

### 告警触发 [T+0m]

监控平台收到应用侧大量‘Deadlock detected’错误日志告警，同时业务反馈部分订单查询和更新操作超时。登录数据库主节点，在$GAUSSLOG/pg_log/目录下的最新日志文件中确认存在死锁记录。

**观察到的现象**: OB-011

### 排查过程 [T+5m]

首先查询当前活动会话和锁等待情况，以定位死锁涉及的对象和会话。

**观察到的现象**: OB-010, OB-005

**执行的命令**:

```sql
gsql -d postgres -c "SELECT pid, state, query, xact_start, query_start FROM pg_stat_activity WHERE state = 'active' AND pid <> pg_backend_pid() ORDER BY xact_start;"
```

```sql
gsql -d postgres -c "SELECT w.locktype, w.relation::regclass, w.pid AS waiting_pid, w.mode AS wait_mode, w.granted, l.pid AS holding_pid, l.mode AS hold_mode FROM pg_locks w JOIN pg_locks l ON w.database = l.database AND w.relation = l.relation AND w.page = l.page AND w.tuple = l.tuple AND w.virtualxid = l.virtualxid AND w.transactionid = l.transactionid AND w.classid = l.classid AND w.objid = l.objid AND w.objsubid = l.objsubid WHERE NOT w.granted AND l.granted;"
```

```sql
gsql -d postgres -c "SELECT relname, n_dead_tup, last_autovacuum FROM pg_stat_user_tables WHERE relname = 'orders';"
```

**关键发现**: 1. 发现一个pid为5001的会话，其query字段显示为‘ALTER TABLE orders ADD COLUMN new_flag int DEFAULT 0;’，状态为‘active’，但已持续数分钟。2. 锁查询显示，pid 5001正在等待‘orders’表上的AccessExclusiveLock。同时，pid 4001持有‘orders’表上某些行的RowExclusiveLock，并正在等待另一张‘customer’表上的锁。pid 3001则持有‘customer’表上的锁，并试图获取‘orders’表上的锁。3. ‘orders’表的死元组比例正常，近期有过autovacuum。

**考虑的假设**: B3-RC-01, B3-RC-03, B3-RC-02
**排除的假设**: B, 3, -, R, C, -, 0, 1, （, 长, 事, 务, 未, 及, 时, 提, 交, 持, 锁, ）, ：, 检, 查, 发, 现, 持, 有, R, o, w, E, x, c, l, u, s, i, v, e, L, o, c, k, 的, 会, 话, （, p, i, d,  , 4, 0, 0, 1, ）, 事, 务, 开, 始, 时, 间, 并, 不, 长, （, 约, 3, 0, 秒, ）, ，, 非, 典, 型, 长, 事, 务, 。, B, 3, -, R, C, -, 0, 3, （, 锁, 获, 取, 顺, 序, 不, 一, 致, 致, 死, 锁, ）, ：, 此, 假, 设, 部, 分, 成, 立, ，, 是, 死, 锁, 形, 成, 的, 直, 接, 机, 制, 。, 但, 需, 要, 探, 究, 为, 何, 会, 出, 现, 这, 种, 锁, 序, ，, 核, 心, 诱, 因, 是, D, D, L, 操, 作, 引, 入, 了, 高, 等, 级, 的, A, c, c, e, s, s, E, x, c, l, u, s, i, v, e, L, o, c, k, 请, 求, ，, 打, 破, 了, 正, 常, 的, D, M, L, 锁, 竞, 争, 模, 式, 。

### 根因确认 [T+15m]

结合日志和现场查询，还原死锁发生序列。联系运维团队确认，在业务高峰时段（T-5m）执行了在线表结构变更脚本。

**确认根因**: B3-RC-02
**证据**: 1. 死锁日志详细显示了三个会话的等待关系，明确指出pid 5001（ALTER TABLE DDL）在等待AccessExclusiveLock。2. 现场查询pg_stat_activity和pg_locks，直接观测到DDL会话因等待AccessExclusiveLock而阻塞（OB-010），并导致相关DML语句hung（OB-005）。3. 与运维团队核对，确认在业务高峰（高并发DML时段）执行了ALTER TABLE ADD COLUMN操作，这是触发整个锁竞争链条的起点。根因为DDL操作与业务高峰期的并发DML竞争表级AccessExclusiveLock，进而引发复杂的锁等待循环，最终被死锁检测器捕获。

### 修复措施

立即终止引发死锁链的DDL操作会话，恢复业务。制定DDL操作规范。

**修复操作**:

- 使用gsql执行‘SELECT pg_terminate_backend(5001);’终止正在执行ALTER TABLE的会话，解除AccessExclusiveLock等待。
- 业务立即恢复。通知运维团队，严格禁止在业务高峰时段执行需要AccessExclusiveLock的DDL操作（如ALTER TABLE、CREATE INDEX CONCURRENTLY除外、DROP TABLE等）。
- 建立数据库变更窗口制度，此类DDL需在业务低峰期执行，并提前评估锁等待风险。
