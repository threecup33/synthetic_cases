# 业务高峰DDL加列引发锁竞争，导致线程池队列积压

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `B3-RC-02_EP-THR_L2` |
| 生成模式 | direct |
| 根因 | B3-RC-02 — DDL操作与DML争AccessExclusiveLock |
| 表象入口 | OB-014 — 线程池队列积压 |
| 入口组 | EP-THR |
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
  - `thread_pool_attr` = `16, 1000`
  - `lock_timeout` = `1min`
  - `max_connections` = `1000`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| B3-RC-02 | RC | DDL操作与DML争AccessExclusiveLock | root_cause |
| OB-010 | OB | 锁等待出现 | intermediate |
| OB-005 | OB | 语句长时间running无进展 | intermediate |
| OB-014 | OB | 线程池队列积压 | surface |

### 因果边

- **B3-RC-02** → **OB-010**: 在业务高峰时段，运维人员执行了 `ALTER TABLE t_order ADD COLUMN new_column INT DEFAULT 0` 操作。该DDL需要获取目标表的 AccessExclusiveLock。与此同时，大量并发的DML（如 `SELECT * FROM t_order WHERE user_id = ?` 和 `UPDATE t_order SET status = ? WHERE id = ?`）正在执行，这些DML需要获取 AccessShareLock 或 RowExclusiveLock。由于 AccessExclusiveLock 与这些锁互斥，导致所有后续的DML操作被阻塞，在 `pg_stat_activity` 中观察到大量 `waiting` 状态。
- **OB-010** → **OB-005**: 被阻塞的DML会话在等待锁释放期间，其状态在 `pg_stat_activity` 中持续显示为 `active` 且 `wait_event_type` 为 `Lock`。由于 DDL 操作涉及对大表添加默认值列（需要重写表），执行时间较长（预计数分钟），导致这些被阻塞的DML语句长时间处于 `running` 状态但无任何进展，查询响应时间（`duration`）持续累加。
- **OB-005** → **OB-014**: 大量活跃会话因锁等待而被长时间占用，无法释放其占用的线程池工作线程。新的客户端连接请求到达时，由于所有工作线程均被这些‘假活跃’的会话占用，无法分配新的线程来处理请求。新请求被迫进入线程池队列等待，导致队列长度（`dbe_perf.thread_wait_status` 中的 `respool_waiting_count`）持续增长，最终触发连接排队告警。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发告警，显示数据库连接池队列积压，大量应用连接请求超时或被拒绝。通过 `gsql` 连接数据库响应缓慢。

**观察到的现象**: OB-014

### 排查过程 [T+5m]

登录数据库主节点，首先检查当前活跃会话和线程池状态。

**观察到的现象**: OB-010, OB-005, OB-014

**执行的命令**:

```sql
gsql -d postgres -c "SELECT count(*) FROM dbe_perf.thread_wait_status WHERE respool_waiting='t';"
```

```sql
gsql -d postgres -c "SELECT pid, application_name, state, wait_event_type, wait_event, query, duration FROM dbe_perf.session_stat WHERE state='active' ORDER BY duration DESC LIMIT 20;"
```

```sql
gsql -d postgres -c "SELECT locktype, relation::regclass, mode, granted, pid, fastpath FROM pg_locks WHERE NOT granted ORDER BY pid;"
```

```sql
gsql -d postgres -c "SELECT relation::regclass, mode, count(*) FROM pg_locks WHERE granted GROUP BY relation, mode ORDER BY count DESC;"
```

**关键发现**: 1. 线程池等待队列中有超过800个请求。2. `pg_stat_activity` 显示大量会话状态为 `active`，`wait_event_type` 为 `Lock`，且 `query` 字段多为对 `t_order` 表的SELECT/UPDATE操作，持续时间已超过2分钟。3. `pg_locks` 显示大量会话在等待 `t_order` 表上的 `AccessShareLock` 或 `RowExclusiveLock`。4. 发现一个会话持有 `t_order` 表上的 `AccessExclusiveLock`，其执行的SQL为 `ALTER TABLE t_order ADD COLUMN new_column INT DEFAULT 0;`。

**考虑的假设**: B3-RC-01, B4-RC-02
**排除的假设**: B3-RC-01 (长事务未及时提交持锁): 检查了所有长事务(`SELECT * FROM pg_stat_activity WHERE state='idle in transaction'`)，未发现持有锁的长时间空闲事务。, B4-RC-02 (大量慢查询长期占用线程): 虽然观察到大量长时间运行的查询，但其 `wait_event_type` 均为 `Lock`，表明根本原因是等待资源而非查询本身执行慢。且慢查询日志未在此时段内集中暴增。

### 根因确认 [T+15m]

结合锁信息和会话查询，确认根因为DDL操作与高峰期的DML产生了锁竞争。

**确认根因**: B3-RC-02
**证据**: 1. 持有 `AccessExclusiveLock` 的会话（pid: 25489）正在执行 `ALTER TABLE` 命令。2. 数十个被阻塞的会话（pid: 25490, 25491...）均在等待 `t_order` 表上的 `AccessShareLock` 或 `RowExclusiveLock`，其查询均为对该表的DML。3. 锁模式矩阵表明 `AccessExclusiveLock` 与 `AccessShareLock` 和 `RowExclusiveLock` 均冲突。4. `t_order` 表数据量巨大（约10亿行），`ADD COLUMN ... DEFAULT` 操作需要重写表，预计耗时较长，从而延长了锁持有时间。

### 修复措施

评估DDL操作的紧急性和影响后，采取干预措施。

**修复操作**:

- 1. 通过 `gsql` 连接到数据库，使用 `SELECT pg_cancel_backend(25489);` 尝试取消DDL操作。由于操作已进入重写表阶段，取消失败。
- 2. 评估后决定使用 `SELECT pg_terminate_backend(25489);` 终止DDL会话。该操作会回滚DDL。
- 3. DDL会话终止后，观察 `pg_stat_activity`，被阻塞的DML会话的 `wait_event_type` 迅速变为空，并开始继续执行。
- 4. 线程池队列长度在1分钟内快速下降，连接恢复。
- 5. 与开发团队沟通，将DDL操作调整到业务低峰期执行，并考虑使用 `ALTER TABLE ... ADD COLUMN ... DEFAULT NULL`（不加默认值，可瞬间完成）或使用在线DDL工具（如果支持）来避免长时间持锁。
