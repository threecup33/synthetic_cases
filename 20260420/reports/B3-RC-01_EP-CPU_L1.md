# 长事务持锁引发CPU忙等待风暴

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `B3-RC-01_EP-CPU_L1` |
| 生成模式 | direct |
| 根因 | B3-RC-01 — 长事务未及时提交持锁 |
| 表象入口 | OB-016 — CPU使用率持续超过90% |
| 入口组 | EP-CPU |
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
  - `lockwait_timeout` = `120s`
  - `enable_thread_pool` = `off`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| B3-RC-01 | RC | 长事务未及时提交持锁 | root_cause |
| OB-010 | OB | 锁等待出现 | intermediate |
| OB-016 | OB | CPU使用率持续超过90% | surface |

### 因果边

- **B3-RC-01** → **OB-010**: 一个长时间未提交的事务持有了关键业务表的行锁（FOR UPDATE），导致后续大量并发更新同一批数据的DML操作被阻塞，在pg_stat_activity中形成锁等待链。
- **OB-010** → **OB-016**: 被阻塞的会话在等待锁释放期间，其关联的后端进程并未休眠，而是持续以轮询（spinlock）或高频率重试的方式尝试获取锁，这种忙等待（busy-waiting）行为消耗了大量CPU资源。

## 诊断过程

### 告警触发 [T+0m]

监控平台触发CPU使用率告警，显示数据库主节点CPU使用率持续超过95%，load average达到32（机器为16核）。业务侧反馈多个核心交易接口响应时间变慢，部分出现超时。

**观察到的现象**: OB-016

### 排查过程 [T+5m]

登录主节点，首先使用top命令确认是gaussdb进程消耗了绝大部分CPU。通过gsql连接数据库，查询当前活跃会话和锁等待情况。

**观察到的现象**: OB-010, OB-018

**执行的命令**:

```sql
gsql -d postgres -c "SELECT pid, query_start, state, query FROM pg_stat_activity WHERE state != 'idle' ORDER BY query_start;"
```

```sql
gsql -d postgres -c "SELECT w.query as waiting_query, w.pid as waiting_pid, w.usename as waiting_user, l.query as locking_query, l.pid as locking_pid, l.usename as locking_user, l.mode as lock_mode, l.granted, l.relation::regclass FROM pg_stat_activity w JOIN pg_locks l1 ON w.pid = l1.pid AND NOT l1.granted JOIN pg_locks l ON l1.relation = l.relation AND l1.locktype = l.locktype AND l1.pid != l.pid JOIN pg_stat_activity l ON l.pid = l.pid WHERE l.granted;"
```

```sql
gsql -d postgres -c "SELECT * FROM dbe_perf.wait_events WHERE wait_status = 'waiting';"
```

**关键发现**: 发现大量会话（超过50个）状态为‘active’，但查询内容均为对同一张核心订单表的UPDATE操作。锁查询结果显示，这些会话都在等待同一个‘RowShareLock’（由SELECT ... FOR UPDATE产生）。找到一个持有该锁且已运行超过2小时的会话，其查询是一个未提交的SELECT ... FOR UPDATE事务。CPU高消耗的进程PID与这些被阻塞的会话PID完全对应。

**考虑的假设**: C1-RC-01, C1-RC-02, B3-RC-01
**排除的假设**: C1-RC-01（大量并发全表扫描）：检查pg_stat_statements，未发现高IO消耗的全表扫描语句。, C1-RC-02（高并发短查询CPU争抢）：虽然并发高，但查询本身是简单的UPDATE，正常情况下CPU消耗很低，与观测到的高CPU不符。

### 根因确认 [T+15m]

确认根因为一个被应用程序遗忘的长事务（SELECT ... FOR UPDATE），该事务未及时提交，长期持有关键业务表的行锁。

**确认根因**: B3-RC-01
**证据**: 1. 锁查询明确显示锁等待链的源头是一个运行超过2小时的会话（pid: 8848）。2. 查询该会话的详细事务信息：`gsql -d postgres -c "SELECT * FROM pg_stat_activity WHERE pid = 8848;"`，显示其来自某个批处理应用，执行了`BEGIN; SELECT * FROM orders WHERE status='PENDING' FOR UPDATE;` 后未提交。3. 被阻塞的UPDATE会话（pid: 9001, 9002...）的等待事件为‘Lock’，且locking_pid指向8848。这些被阻塞进程在操作系统层面的CPU使用率均很高，符合‘忙等待’特征。

### 修复措施

终止源头长事务，并优化应用事务管理。

**修复操作**:

- 在确认该长事务可以终止后，使用超级用户执行：`SELECT pg_terminate_backend(8848);` 终止持有锁的源头会话。
- 观察锁等待链迅速消失，被阻塞的UPDATE语句相继完成，系统CPU使用率在1分钟内从95%下降至正常水平（15%左右）。
- 通知应用团队检查批处理程序的逻辑，确保事务及时提交或设置超时（如`statement_timeout`）。
- 建议对类似批处理作业增加数据库层面的监控，对长事务进行告警。
