# 长事务阻塞线程池导致新连接排队告警

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `B4-RC-03_EP-THR_L1` |
| 生成模式 | direct |
| 根因 | B4-RC-03 — 长事务持有线程不释放 |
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
  - `thread_pool_attr` = `16, 256`
  - `max_connections` = `5000`
  - `statement_timeout` = `0`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| B4-RC-03 | RC | 长事务持有线程不释放 | root_cause |
| OB-015 | OB | 活跃线程数达到配置上限 | intermediate |
| OB-014 | OB | 线程池队列积压 | surface |

### 因果边

- **B4-RC-03** → **OB-015**: 应用层存在未提交的长事务（例如，持有游标未关闭、应用逻辑错误导致事务未提交/回滚），这些事务对应的数据库会话持续占用线程池中的工作线程。由于线程池配置了最大线程数，当此类长事务数量累积到接近或等于配置上限时，活跃线程数便达到上限。
- **OB-015** → **OB-014**: 当所有工作线程均被长事务占用后，新的客户端连接请求无法立即分配到工作线程进行处理。这些新请求会被放入线程池的等待队列中，导致队列长度持续增长，形成线程池队列积压现象。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发告警，显示数据库主节点连接池队列积压，大量应用连接请求超时或被拒绝。通过gsql连接数据库，执行简单查询也出现明显延迟。

**观察到的现象**: OB-014

### 排查过程 [T+5m]

首先检查数据库整体状态和线程池使用情况。

**观察到的现象**: OB-015

**执行的命令**:

```sql
gsql -d postgres -c "SELECT * FROM dbe_perf.global_threadpool_status;"
```

```sql
gsql -d postgres -c "SELECT count(*), state FROM pg_stat_activity WHERE pid <> pg_backend_pid() GROUP BY state;"
```

```sql
gsql -d postgres -c "SELECT datname, usename, application_name, client_addr, state, backend_start, xact_start, query_start, query FROM pg_stat_activity WHERE state = 'active' ORDER BY xact_start ASC LIMIT 10;"
```

**关键发现**: 1. `global_threadpool_status` 显示 `pooler` 类型的 `waiting_queue_length` 值高达 180，而 `max_active_threads` 为 16，`current_active_threads` 也为 16。这表明所有工作线程已满，新请求在排队。
2. `pg_stat_activity` 显示有大量 `active` 状态的会话，且其中多个会话的 `xact_start` 时间远早于当前时间（例如，2小时前），但 `query` 字段显示为 `idle in transaction` 或简单的 `SELECT 1` 保持连接语句。

**考虑的假设**: B4-RC-01, B4-RC-02, B4-RC-03
**排除的假设**: B4-RC-01 (线程池大小配置不足): 线程池配置为16个活跃线程，结合历史监控，在业务高峰时通常够用，此次问题出现时业务量并未显著超过历史峰值。, B4-RC-02 (大量慢查询长期占用线程): 检查 `dbe_perf.statement` 视图，未发现同一时段有大量执行时间很长的复杂查询。占用线程的会话多数执行的是简单语句或处于空闲事务状态。

### 根因确认 [T+20m]

深入分析长时间活跃的会话，确认其根本性质。

**确认根因**: B4-RC-03
**证据**: 通过与应用团队沟通并分析相关会话的 `application_name` 和 `client_addr`，定位到来自特定批处理应用的多个连接。这些连接在凌晨启动事务执行数据操作后，由于应用逻辑缺陷（未正确处理异常和事务边界），未能正常提交或回滚事务，导致事务一直处于打开状态 (`idle in transaction`)。这些会话持续占用着线程池的工作线程。由于 `statement_timeout` 设置为0，数据库未强制终止这些空闲事务。随着此类异常连接累积到16个，恰好占满所有工作线程，导致线程池被完全占用。

### 修复措施

采取紧急措施释放被占用的线程，并推动应用修复。

**修复操作**:

- 1. 紧急操作：使用 `SELECT pg_terminate_backend(pid)` 终止已确认的、由问题批处理应用发起的、处于长空闲事务状态的会话。操作后，监控显示 `current_active_threads` 下降，`waiting_queue_length` 迅速减少。
- 2. 配置优化：临时设置 `idle_in_transaction_session_timeout = '10min'`，防止未来再次出现事务空闲过久占用资源的情况。
- 3. 应用修复：推动应用团队修复批处理程序的异常处理逻辑，确保在任何情况下事务都能被正确提交或回滚，并在任务完成后主动关闭数据库连接。
- 4. 监控增强：将 `pg_stat_activity` 中 `state='idle in transaction'` 且持续时间超过5分钟的会话数量纳入监控告警。
