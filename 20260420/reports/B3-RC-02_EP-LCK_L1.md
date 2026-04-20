# 业务高峰期在线DDL与DML并发导致死锁

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `B3-RC-02_EP-LCK_L1` |
| 生成模式 | direct |
| 根因 | B3-RC-02 — DDL操作与DML争AccessExclusiveLock |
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
  - `lock_timeout` = `1min`
  - `deadlock_timeout` = `1s`
  - `max_connections` = `1000`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| B3-RC-02 | RC | DDL操作与DML争AccessExclusiveLock | root_cause |
| OB-010 | OB | 锁等待出现 | intermediate |
| OB-011 | OB | 死锁日志出现 | surface |

### 因果边

- **B3-RC-02** → **OB-010**: 业务高峰期，一个长时间运行的DML事务（如大表UPDATE）持有了目标表的RowExclusiveLock。此时，一个在线DDL操作（如ALTER TABLE ADD COLUMN）尝试获取同一表的AccessExclusiveLock，该锁与RowExclusiveLock冲突，导致DDL操作被阻塞，形成锁等待。
- **OB-010** → **OB-011**: 在DDL操作等待AccessExclusiveLock期间，另一个并发的DML事务（如DELETE）也尝试获取同一表的RowExclusiveLock。由于GaussDB的锁队列机制，该DELETE事务排在DDL事务之后等待。此时，第一个DML事务（UPDATE）尝试去更新被DELETE事务锁定的另一行数据，形成循环等待，触发死锁检测并记录死锁日志。

## 诊断过程

### 告警触发 [T+0m]

监控系统告警显示应用日志中出现大量数据库死锁错误，应用侧报错信息包含 'deadlock detected'。同时，业务反馈部分订单更新操作失败。

**观察到的现象**: OB-011

### 排查过程 [T+5m]

DBA登录主库，首先检查当前锁等待和活跃事务情况。

**观察到的现象**: OB-010, OB-011

**执行的命令**:

```sql
gsql -d postgres -c "SELECT pid, locktype, relation::regclass, mode, granted, fastpath FROM pg_locks WHERE NOT granted;"
```

```sql
gsql -d postgres -c "SELECT pid, state, query, xact_start, query_start FROM pg_stat_activity WHERE state NOT LIKE 'idle' ORDER BY xact_start;"
```

```sql
gsql -d postgres -c "SELECT pg_read_file(pg_current_logfile()) WHERE pg_read_file(pg_current_logfile()) LIKE '%deadlock%' LIMIT 5;"
```

**关键发现**: 1. 发现一个ALTER TABLE orders ADD COLUMN coupon_amount decimal(10,2) DEFAULT 0; 语句处于'active'状态，但已运行超过2分钟，远超平时DDL执行时间。
2. 锁查询显示该ALTER语句正在等待`orders`表上的`AccessExclusiveLock`。
3. 同时发现多个UPDATE和DELETE语句也在等待`orders`表上的`RowExclusiveLock`。
4. 查看数据库日志（$GAUSSLOG/pg_log/），确认近期有死锁记录，涉及进程为上述ALTER、UPDATE和DELETE语句。

**考虑的假设**: B3-RC-03, B3-RC-01
**排除的假设**: B, 3, -, R, C, -, 0, 3,  , (, 锁, 获, 取, 顺, 序, 不, 一, 致, 致, 死, 锁, ), ：, 死, 锁, 日, 志, 分, 析, 显, 示, ，, 死, 锁, 环, 涉, 及, 三, 个, 事, 务, ，, 但, 根, 本, 诱, 因, 是, 其, 中, 一, 个, 事, 务, （, A, L, T, E, R,  , D, D, L, ）, 在, 申, 请, 高, 阶, 锁, 时, 被, 长, 时, 间, 阻, 塞, ，, 而, 非, 典, 型, 的, 应, 用, 事, 务, 间, 无, 序, 加, 锁, 。, 
, B, 3, -, R, C, -, 0, 1,  , (, 长, 事, 务, 未, 及, 时, 提, 交, 持, 锁, ), ：, 虽, 然, 存, 在, 长, 事, 务, （, U, P, D, A, T, E, ）, ，, 但, 检, 查, 其, `, x, a, c, t, _, s, t, a, r, t, `, 时, 间, ，, 是, 在, D, D, L, 操, 作, 开, 始, 之, 后, ，, 因, 此, 长, 事, 务, 是, 结, 果, 而, 非, 死, 锁, 的, 初, 始, 原, 因, 。

### 根因确认 [T+15m]

结合锁等待链和死锁日志的时间线进行根因分析。

**确认根因**: B3-RC-02
**证据**: 1. 时间线重建：首先，一个业务UPDATE事务(T1)开始并持有`orders`表的`RowExclusiveLock`。
2. 随后，运维在业务高峰时段执行了在线DDL (T_ALTER)，该操作需要获取同一表的`AccessExclusiveLock`，与T1的锁冲突，因此T_ALTER被阻塞，形成`OB-010`。
3. 接着，另一个业务DELETE事务(T2)开始，也需要`RowExclusiveLock`，它排在T_ALTER后面等待（因为T_ALTER先申请了更强的锁）。
4. 最后，T1尝试去更新T2正在处理的行，形成T1->T2->T_ALTER->T1的循环等待，触发死锁检测(`OB-011`)。核心原因是DDL操作在业务高峰期与活跃DML竞争最高级别的表锁。

### 修复措施

终止死锁环中的事务，并制定DDL操作规范。

**修复操作**:

- 使用 `SELECT pg_terminate_backend(pid);` 终止了死锁环中一个业务事务（T2），系统自动解除了死锁状态。
- 与运维团队沟通，立即停止在业务高峰期的在线DDL操作。
- 制定变更流程：所有表结构变更需在业务低峰期（如凌晨）进行，并提前使用 `SELECT count(*) FROM pg_stat_activity WHERE query LIKE '%orders%';` 等命令确认目标表无活跃长事务。
- 评估并使用`ALTER TABLE ... ADD COLUMN ... NOT NULL DEFAULT ...`的快速加列特性（如果版本支持），以减少锁持有时间。
