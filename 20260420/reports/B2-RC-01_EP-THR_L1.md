# 热点行锁阻塞导致线程池队列积压

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `B2-RC-01_EP-THR_L1` |
| 生成模式 | direct |
| 根因 | B2-RC-01 — 等待行锁被其他事务阻塞 |
| 表象入口 | OB-014 — 线程池队列积压 |
| 入口组 | EP-THR |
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
  - `thread_pool_attr` = `8, 64`
  - `lock_timeout` = `1min`
  - `max_connections` = `1000`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| B2-RC-01 | RC | 等待行锁被其他事务阻塞 | root_cause |
| OB-005 | OB | 语句长时间running无进展 | intermediate |
| OB-014 | OB | 线程池队列积压 | surface |

### 因果边

- **B2-RC-01** → **OB-005**: 一个未提交的长事务持有了某热点数据行的行锁（FOR UPDATE），导致后续并发更新同一行的会话全部被阻塞，在 `pg_stat_activity` 中显示为 `waiting` 状态且 `state` 为 `active`，查询长时间无进展。
- **OB-005** → **OB-014**: 大量被阻塞的会话持续占用线程池中的工作线程，导致新到达的客户端连接请求无法分配到可用线程，在 `dbe_perf.thread_wait_status` 中观察到 `thread_pooler` 的 `pending` 队列长度持续增长，形成积压。

## 诊断过程

### 告警触发 [T+0m]

监控系统告警，显示数据库连接池队列积压，大量应用连接请求超时或被拒绝。通过 `gsql` 连接数据库，执行 `\l+` 等简单命令也出现明显延迟。

**观察到的现象**: OB-014

### 排查过程 [T+5m]

首先检查数据库整体负载和会话状态。

**观察到的现象**: OB-005, OB-014

**执行的命令**:

```sql
gsql -d postgres -c "SELECT count(*), state FROM dbe_perf.session_stat GROUP BY state;"
```

```sql
gsql -d postgres -c "SELECT pending_count, total_count FROM dbe_perf.thread_wait_status WHERE node_name = 'thread_pooler';"
```

```sql
gsql -d postgres -c "SELECT pid, query_start, state, wait_event_type, wait_event, query FROM dbe_perf.session_stat WHERE state = 'active' ORDER BY query_start LIMIT 20;"
```

**关键发现**: 1. 大量会话状态为 `active`。2. 线程池 `pending_count` 高达50+。3. `session_stat` 视图中发现多个会话的 `wait_event_type` 为 `Lock`，`wait_event` 为 `transactionid` 或 `tuple`，且执行的SQL都是对同一张业务表 `t_order` 的更新操作。

**考虑的假设**: B2-RC-02, B2-RC-01
**排除的假设**: B2-RC-02 (存储子系统被并发任务挤占致I/O排队)：通过 `iostat -x 1` 检查磁盘I/O，发现 `await` 和 `%util` 均处于正常水平，排除存储I/O瓶颈。

### 根因确认 [T+15m]

深入分析锁等待链，定位阻塞源头。

**确认根因**: B2-RC-01
**证据**: 执行锁等待查询：`gsql -d postgres -c "SELECT w.pid AS waiting_pid, w.query AS waiting_query, b.pid AS blocking_pid, b.query AS blocking_query, b.xact_start AS blocking_start FROM dbe_perf.waiting_locks wl JOIN dbe_perf.locks bl ON wl.lockid = bl.lockid AND wl.pid != bl.pid JOIN dbe_perf.session_stat w ON wl.pid = w.pid JOIN dbe_perf.session_stat b ON bl.pid = b.pid WHERE w.wait_event_type = 'Lock';"`。结果显示一个最早的会话（pid: 10086）正在执行一个复杂的 `SELECT ... FOR UPDATE` 查询，且已运行超过30分钟未提交。该会话持有了 `t_order` 表中特定订单ID的行锁，阻塞了后续所有试图更新该行的会话。

### 修复措施

终止阻塞源头事务，并优化应用逻辑。

**修复操作**:

- 使用 `SELECT pg_terminate_backend(10086);` 终止阻塞源头会话。
- 观察线程池 `pending_count` 迅速下降，被阻塞的更新语句陆续完成。
- 建议应用侧：1. 避免在事务中长时间持有行锁，优化业务逻辑，尽快提交。2. 对 `SELECT ... FOR UPDATE` 操作增加 `NOWAIT` 或 `SKIP LOCKED` 选项，或设置合理的 `lock_timeout`。3. 审查并优化长事务。
