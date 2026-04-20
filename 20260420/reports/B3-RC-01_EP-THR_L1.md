# 长事务持锁导致线程池积压与连接排队

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `B3-RC-01_EP-THR_L1` |
| 生成模式 | direct |
| 根因 | B3-RC-01 — 长事务未及时提交持锁 |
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
  - `max_connections` = `1000`
  - `thread_pool_attr` = `'16, 256'`
  - `lockwait_timeout` = `1min`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| B3-RC-01 | RC | 长事务未及时提交持锁 | root_cause |
| OB-010 | OB | 锁等待出现 | intermediate |
| OB-014 | OB | 线程池队列积压 | surface |

### 因果边

- **B3-RC-01** → **OB-010**: 一个长时间运行且未提交的事务（例如，一个未提交的批量数据修改操作）持有了关键业务表上的行级排他锁（ExclusiveLock）。后续需要访问相同数据行的并发事务（如UPDATE或SELECT FOR UPDATE）被阻塞，进入锁等待状态。
- **OB-010** → **OB-014**: 大量并发事务因等待同一个长事务持有的锁而被阻塞。这些被阻塞的事务占用了数据库线程池中的工作线程，使其处于‘active’但实际‘idle in transaction’的等待状态。由于线程池大小有限，新的连接请求无法分配到空闲线程，只能在队列中积压，导致应用端连接超时或告警。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发告警，显示数据库连接池排队数激增，应用日志中出现大量数据库连接超时错误。通过gsql连接数据库时响应缓慢。

**观察到的现象**: OB-014

### 排查过程 [T+5m]

登录主库，首先检查数据库整体状态和活跃会话。

**观察到的现象**: OB-010, OB-015

**执行的命令**:

```sql
gsql -d postgres -c "SELECT count(*), state FROM dbe_perf.session group by state;"
```

```sql
gsql -d postgres -c "SELECT count(*) FROM dbe_perf.thread_wait_status WHERE wait_status = 'waiting';"
```

```sql
gsql -d postgres -c "SELECT datname, usename, application_name, state, query_start, xact_start, query FROM dbe_perf.session WHERE state != 'idle' ORDER BY xact_start ASC LIMIT 20;"
```

**关键发现**: 发现大量会话状态为‘active’，但进一步查询显示许多会话的等待事件为‘Lock’。活跃会话数接近线程池工作线程上限（16）。发现一个最早的会话，其事务开始时间（xact_start）在2小时前，正在执行一个复杂的UPDATE语句，状态为‘active’。

**考虑的假设**: B4-RC-02, B4-RC-04, B3-RC-01
**排除的假设**: B4-RC-02 (大量慢查询长期占用线程)：虽然存在慢查询，但根本原因是锁等待，而非查询本身执行慢。, B4-RC-04 (连接数超过线程池容量)：当前连接数并未超过max_connections，排队是因为工作线程被锁等待占用，而非连接数超限。

### 根因确认 [T+15m]

深入分析锁等待链，定位阻塞源头。

**执行的命令**:

```sql
gsql -d postgres -c "SELECT w.query as waiting_query, w.pid as waiting_pid, w.xact_start as waiting_xact_start, b.query as blocking_query, b.pid as blocking_pid, b.xact_start as blocking_xact_start, b.state as blocking_state FROM dbe_perf.waiting_locks wl JOIN dbe_perf.session w ON wl.pid = w.pid JOIN dbe_perf.locks bl ON wl.lockid = bl.lockid AND wl.pid != bl.pid JOIN dbe_perf.session b ON bl.pid = b.pid WHERE wl.granted = 'f' AND bl.granted = 't' ORDER BY b.xact_start;"
```

**确认根因**: B3-RC-01
**证据**: 锁等待查询清晰地显示了一个阻塞链：一个PID为`12345`的会话（其事务开始于2小时前，执行一个大批量UPDATE）持有了表`t_order`上的行锁。超过50个其他会话（包括关键的支付业务会话）都在等待这个PID`12345`会话释放锁。这些被阻塞的会话占用了几乎所有工作线程，导致线程池队列积压。确认根因为长事务（PID 12345）未及时提交，长期持有行锁。

### 修复措施

与开发团队确认后，终止阻塞源头长事务，并优化业务逻辑。

**修复操作**:

- 使用 `SELECT pg_terminate_backend(12345);` 终止阻塞源头会话（长事务）。
- 监控显示，锁等待链迅速解除，被阻塞的会话继续执行，线程池队列积压快速下降。
- 与业务方沟通，将原大批量UPDATE操作拆分为小批次提交，并设置合理的语句超时（statement_timeout）。
- 建议在业务代码中避免在事务中进行长时间的业务逻辑处理，尽快提交事务释放锁。
