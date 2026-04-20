# 长事务持锁导致线程池队列积压

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `B3-RC-01_EP-THR_L2` |
| 生成模式 | direct |
| 根因 | B3-RC-01 — 长事务未及时提交持锁 |
| 表象入口 | OB-014 — 线程池队列积压 |
| 入口组 | EP-THR |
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
  - `thread_pool_attr` = `16,2`
  - `max_connections` = `1000`
  - `lock_timeout` = `1min`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| B3-RC-01 | RC | 长事务未及时提交持锁 | root_cause |
| OB-010 | OB | 锁等待出现 | intermediate |
| OB-005 | OB | 语句长时间running无进展 | intermediate |
| OB-014 | OB | 线程池队列积压 | surface |

### 因果边

- **B3-RC-01** → **OB-010**: 一个长时间运行且未提交的事务持有了关键业务表上的行级锁（如 FOR UPDATE）。后续并发的事务尝试更新或删除同一行数据时，必须等待该锁被释放，从而在数据库内部形成锁等待队列。
- **OB-010** → **OB-005**: 由于锁等待，大量并发业务查询（DML语句）被阻塞在等待锁资源的状态。在 pg_stat_activity 视图中，这些会话的 wait_event_type 显示为 'Lock'，state 为 'active'，但查询执行时间持续增长，表现为长时间 running 但无实际进展。
- **OB-005** → **OB-014**: 线程池中的工作线程被这些长时间等待锁的会话长期占用，无法处理新的连接请求。新的客户端连接到达时，由于没有空闲的工作线程可用，请求被放入线程池的等待队列中，导致队列不断积压，外部表现为连接延迟或连接被拒绝告警。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发告警，显示数据库主节点连接池队列积压，大量应用连接超时或被拒绝。通过 gsql 连接数据库响应极慢。

**观察到的现象**: OB-014

### 排查过程 [T+5m]

首先检查数据库整体负载和会话状态。

**观察到的现象**: OB-005, OB-014

**执行的命令**:

```sql
gsql -d postgres -c "SELECT count(*), state FROM dbe_perf.session_stat GROUP BY state;"
```

```sql
gsql -d postgres -c "SELECT count(*) FROM dbe_perf.thread_wait_status WHERE wait_status = 'pending';"
```

```sql
gsql -d postgres -c "SELECT * FROM dbe_perf.session_stat WHERE state = 'active' ORDER BY duration DESC LIMIT 10;"
```

**关键发现**: 发现大量会话状态为 'active'，且执行时间（duration）非常长（超过30分钟）。线程池等待队列（pending）中有数十个连接。活跃会话中最长的几个都在执行对同一张核心订单表的更新操作。

**考虑的假设**: B4-RC-02, B4-RC-04, B3-RC-01
**排除的假设**: B4-RC-02 (大量慢查询长期占用线程)：虽然观察到慢查询，但根本原因是它们被阻塞，而非自身执行慢。, B4-RC-04 (连接数超过线程池容量)：检查发现当前总连接数远未达到 max_connections 和线程池容量上限。

### 根因确认 [T+15m]

深入分析长时间运行会话的等待事件和锁信息，定位阻塞源。

**确认根因**: B3-RC-01
**证据**: 执行查询 `SELECT pg_blocking_pids(pid), * FROM dbe_perf.session_stat WHERE state='active' AND wait_event_type='Lock' LIMIT 5;` 发现，多个被阻塞的会话都在等待同一个后端进程PID（例如 7890）。进一步查询该阻塞进程：`SELECT query_start, state_change, query, xact_start FROM pg_stat_activity WHERE pid = 7890;`。结果显示该进程在约40分钟前开始了一个事务（xact_start），但当前查询（query）字段显示为一个简单的 `SELECT 1;`，表明主业务逻辑已执行完但事务未提交。结合应用日志确认，这是一个由后台调度任务开启的批量数据处理事务，因逻辑缺陷未提交，一直持有对核心订单表的更新锁。

### 修复措施

终止阻塞源头事务，并修复应用逻辑。

**修复操作**:

- 在确认业务影响后，使用 `SELECT pg_terminate_backend(7890);` 终止该长事务进程。
- 立即观察到被阻塞的会话开始继续执行，线程池等待队列迅速清空。
- 联系应用团队修复后台任务代码，确保事务及时提交，并增加事务超时机制。
- 建议在数据库中设置 `idle_in_transaction_session_timeout` 参数，自动清理空闲过长的事务。
