# 业务高峰期DDL操作引发锁等待，导致线程池队列积压

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `B3-RC-02_EP-THR_L1` |
| 生成模式 | direct |
| 根因 | B3-RC-02 — DDL操作与DML争AccessExclusiveLock |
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
  - `thread_pool_attr` = `'16, 64'`
  - `lockwait_timeout` = `20min`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| B3-RC-02 | RC | DDL操作与DML争AccessExclusiveLock | root_cause |
| OB-010 | OB | 锁等待出现 | intermediate |
| OB-014 | OB | 线程池队列积压 | surface |

### 因果边

- **B3-RC-02** → **OB-010**: 一个在线业务高峰期执行的 `ALTER TABLE ADD COLUMN` DDL操作，需要获取目标表的AccessExclusiveLock。该锁与正在运行的多个DML事务（持有AccessShareLock或RowExclusiveLock）冲突，导致这些DML事务被阻塞，进入锁等待状态。
- **OB-010** → **OB-014**: 大量DML事务因等待AccessExclusiveLock而长时间处于‘active’状态，持续占用数据库会话线程。由于线程池大小有限，这些被阻塞的线程无法释放，导致新的客户端连接请求无法分配到线程，在队列中积压，表现为线程池队列积压。

## 诊断过程

### 告警触发 [T+0m]

监控系统告警显示数据库连接池队列积压，大量应用连接超时，业务出现大面积报错。通过gsql连接数据库时响应缓慢。

**观察到的现象**: OB-014

### 排查过程 [T+5m]

登录数据库主节点，首先检查当前活跃会话和线程池状态。

**观察到的现象**: OB-015, OB-010

**执行的命令**:

```sql
gsql -d postgres -c "SELECT count(*) FROM dbe_perf.session_stat WHERE state='active';"
```

```sql
gsql -d postgres -c "SELECT * FROM dbe_perf.thread_wait_status WHERE thread_name LIKE '%pool%';"
```

```sql
gsql -d postgres -c "SELECT pid, query, state, wait_event_type, wait_event FROM pg_stat_activity WHERE state NOT LIKE 'idle%' ORDER BY state_change DESC LIMIT 20;"
```

**关键发现**: 1. 活跃会话数接近max_connections上限。2. 线程池工作线程全部处于‘active’状态，且有大量请求排队。3. 大量会话的state为‘active’，但wait_event_type为‘Lock’，wait_event为‘relation’。这表明存在大量的锁等待。

**考虑的假设**: B4-RC-02, B3-RC-01
**排除的假设**: B4-RC-02（大量慢查询）：通过检查pg_stat_activity，发现大量被阻塞的查询本身执行计划简单，并非慢查询。, B3-RC-01（长事务持锁）：查询pg_stat_activity和pg_locks，未发现长时间运行未提交的事务持有冲突锁。

### 根因确认 [T+15m]

深入分析锁等待的源头，定位到具体的阻塞关系。

**确认根因**: B3-RC-02
**证据**: 执行以下命令，查询锁等待链：`gsql -d postgres -c "SELECT w.query as waiting_query, w.pid as waiting_pid, b.query as blocking_query, b.pid as blocking_pid, b.state as blocking_state, l.mode as held_mode, l2.mode as req_mode FROM pg_locks l JOIN pg_stat_activity b ON l.pid = b.pid JOIN pg_locks l2 ON l.relation = l2.relation AND l2.granted = false JOIN pg_stat_activity w ON l2.pid = w.pid WHERE l.granted = true AND l.relation IS NOT NULL;"`。结果显示，一个`ALTER TABLE core_order ADD COLUMN remark text;`的DDL操作（blocking_pid）持有了`AccessExclusiveLock`，阻塞了数十个对`core_order`表的`SELECT`和`UPDATE`操作（waiting_pid）。该DDL在业务高峰时段被执行，是引发大规模锁等待的直接原因。

### 修复措施

1. 立即终止引发阻塞的DDL操作。2. 与开发团队制定规范，禁止在业务高峰时段执行DDL。3. 评估使用`ALTER TABLE ... ADD COLUMN ... DEFAULT ... NOT NULL`的可行性，以减少锁持有时间。

**修复操作**:

- 使用 `SELECT pg_terminate_backend(blocking_pid);` 终止执行DDL的会话。
- 观察线程池队列和锁等待情况，确认系统逐渐恢复正常。
- 建立数据库变更窗口制度，将DDL操作安排在业务低峰期执行。
