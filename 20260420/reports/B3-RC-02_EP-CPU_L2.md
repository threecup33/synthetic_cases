# 业务高峰DDL加列触发锁竞争，导致线程池积压与CPU异常高负载

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `B3-RC-02_EP-CPU_L2` |
| 生成模式 | direct |
| 根因 | B3-RC-02 — DDL操作与DML争AccessExclusiveLock |
| 表象入口 | OB-016 — CPU使用率持续超过90% |
| 入口组 | EP-CPU |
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
  - `max_connections` = `1000`
  - `thread_pool_attr` = `'16, 2, (nobind)'`
  - `lockwait_timeout` = `20min`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| B3-RC-02 | RC | DDL操作与DML争AccessExclusiveLock | root_cause |
| OB-010 | OB | 锁等待出现 | intermediate |
| OB-014 | OB | 线程池队列积压 | intermediate |
| OB-016 | OB | CPU使用率持续超过90% | surface |

### 因果边

- **B3-RC-02** → **OB-010**: 运维人员在业务高峰时段对核心交易表执行了ALTER TABLE ADD COLUMN操作，该DDL需要获取AccessExclusiveLock。与此同时，大量并发的DML（INSERT/UPDATE）事务正在对该表进行操作，它们持有或正在等待AccessShareLock/RowExclusiveLock。DDL的AccessExclusiveLock与DML的锁冲突，导致DML事务被阻塞，形成锁等待队列。
- **OB-010** → **OB-014**: 由于大量DML事务被DDL操作阻塞，这些事务占用的数据库连接/线程无法释放，持续处于等待状态。新的业务请求持续到达，但可用的空闲线程数迅速减少，导致新请求在GaussDB的线程池中排队积压，等待可用的工作线程。
- **OB-014** → **OB-016**: 线程池队列中的请求虽然未获得执行线程，但负责监听和分发请求的网络线程、以及部分系统后台线程仍在高负荷运行。同时，少数未被阻塞的短查询和系统查询在争抢CPU资源。由于大量工作线程被锁等待挂起，系统无法有效处理积压的请求，导致CPU在调度和上下文切换上的开销增大，整体利用率被少数活跃线程和系统线程推高至90%以上，形成CPU饱和但业务吞吐量极低的矛盾现象。

## 诊断过程

### 告警触发 [T+0m]

监控平台触发主机CPU使用率持续超过90%的告警，告警持续10分钟未恢复。通过系统监控查看，数据库主节点load average达到32（机器为16核），但业务侧反馈大量交易超时，应用日志显示数据库响应缓慢。

**观察到的现象**: OB-016

### 排查过程 [T+5m]

登录数据库主节点，首先使用gsql连接数据库，检查当前活动会话和资源使用情况。

**观察到的现象**: OB-010, OB-014

**执行的命令**:

```sql
gsql -d postgres -p 5432 -c "SELECT count(*), state FROM pg_stat_activity WHERE pid <> pg_backend_pid() GROUP BY state;"
```

```sql
gsql -d postgres -p 5432 -c "SELECT * FROM dbe_perf.wait_events WHERE wait_status = 'wait' ORDER BY wait_count DESC LIMIT 10;"
```

```sql
gsql -d postgres -p 5432 -c "SELECT locktype, relation::regclass, mode, granted, pid, query FROM pg_locks l JOIN pg_stat_activity a ON l.pid = a.pid WHERE relation = 't_order'::regclass::oid OR query LIKE '%t_order%';"
```

```sql
gsql -d postgres -p 5432 -c "SELECT * FROM dbe_perf.thread_wait_status WHERE thread_name LIKE '%Worker%' AND status = 'pending';"
```

**关键发现**: 1. pg_stat_activity显示大量会话状态为'active'，但查询执行时间都很短（秒级），与业务反馈的超时不符。2. wait_events视图显示'LWLock'和'Lock'事件等待数最高。3. 查询pg_locks发现，大量会话在等待对't_order'表的'AccessShareLock'或'RowExclusiveLock'，而其中一个会话持有着'AccessExclusiveLock'，其查询为'ALTER TABLE t_order ADD COLUMN new_col INT DEFAULT 0;'。4. thread_wait_status显示有大量'Worker'线程状态为'pending'，表明线程池队列已积压。

**考虑的假设**: C1-RC-02, B4-RC-02
**排除的假设**: C1-RC-02: 高并发短查询CPU争抢。证据：虽然CPU高，但检查pg_stat_activity中正在运行的查询都很简单，且历史QPS监控显示当前并发并未显著高于平日高峰，排除单纯查询量过大导致。, B4-RC-02: 大量慢查询长期占用线程。证据：检查长时间运行的会话，除了那个ALTER TABLE的DDL，其他会话的当前查询执行时间并不长，它们是因为锁等待而显得'运行'时间长，并非本身是慢查询。

### 根因确认 [T+15m]

结合锁信息和线程状态，确认根因是DDL操作引发的锁竞争连锁反应。

**确认根因**: B3-RC-02
**证据**: 关键证据：1. 锁查询结果明确显示一个ALTER TABLE DDL会话持有了t_order表的AccessExclusiveLock。2. 数十个业务DML会话（INSERT INTO t_order ...）和查询会话（SELECT ... FROM t_order）在等待该表的AccessShareLock或RowExclusiveLock，这些锁与AccessExclusiveLock互斥。3. 该DDL在业务高峰时段（上午10点）被执行，与CPU告警时间点完全吻合。4. 线程池积压（OB-014）是锁等待（OB-010）的直接后果，而CPU高负载（OB-016）又是线程池积压导致系统调度开销增大的结果。因果链清晰。

### 修复措施

立即终止阻塞源DDL会话，解除锁竞争；优化运维流程。

**修复操作**:

- 使用超级用户连接数据库，执行：SELECT pg_terminate_backend(<DDL会话的pid>); 终止持有AccessExclusiveLock的DDL会话。
- 锁释放后，观察pg_stat_activity和系统监控，确认被阻塞的DML会话迅速完成，线程池队列清空，CPU使用率在1分钟内回落至正常水平（30%以下）。
- 与运维团队制定规范：禁止在业务高峰时段对核心表执行DDL操作。此类操作必须在变更窗口（如凌晨）进行，并提前使用`LOCK TABLE ... IN SHARE MODE`或查询`pg_stat_activity`确认无活跃事务冲突。
