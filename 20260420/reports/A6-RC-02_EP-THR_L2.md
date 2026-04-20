# 长事务阻塞导致线程池队列积压

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `A6-RC-02_EP-THR_L2` |
| 生成模式 | direct |
| 根因 | A6-RC-02 — 长事务未提交持续占用资源 |
| 表象入口 | OB-014 — 线程池队列积压 |
| 入口组 | EP-THR |
| 复杂度等级 | L1 (score=4) |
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
  - `thread_pool_attr` = `'16,64'`
  - `lockwait_timeout` = `20min`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| A6-RC-02 | RC | 长事务未提交持续占用资源 | root_cause |
| OB-005 | OB | 语句长时间running无进展 | intermediate |
| OB-015 | OB | 活跃线程数达到配置上限 | intermediate |
| OB-014 | OB | 线程池队列积压 | surface |

### 因果边

- **A6-RC-02** → **OB-005**: 一个未提交的长事务（例如，一个持有锁的批量更新操作）会阻塞后续依赖相同数据行的DML语句，导致这些语句在pg_stat_activity中长时间处于‘active’状态，无法完成执行。
- **OB-005** → **OB-015**: 大量被阻塞的DML语句持续占用数据库工作线程（backend process），导致活跃线程数达到max_connections或线程池配置的上限，新的连接请求无法立即获得工作线程。
- **OB-015** → **OB-014**: 当活跃线程数达到上限后，新到达的客户端连接请求无法立即被处理，只能进入线程池的等待队列，在dbe_perf.thread_wait_status或pg_stat_activity中观察到大量‘waiting’状态的会话，形成队列积压。

## 诊断过程

### 告警触发 [T+0m]

监控系统告警显示，业务应用连接数据库时频繁出现超时和连接被拒绝的错误。应用日志显示大量‘Connection pool exhausted’或‘Connection timeout’错误。DBA登录数据库时也感觉响应缓慢。

**观察到的现象**: OB-014

### 排查过程 [T+5m]

DBA首先连接到主库，检查当前数据库连接和线程状态。

**观察到的现象**: OB-014, OB-015, OB-005

**执行的命令**:

```sql
gsql -d postgres -c "SELECT count(*) FROM pg_stat_activity WHERE state='active';"
```

```sql
gsql -d postgres -c "SELECT * FROM dbe_perf.thread_wait_status WHERE wait_status='waiting in thread pool';"
```

```sql
gsql -d postgres -c "SELECT pid, application_name, client_addr, state, query_start, xact_start, query FROM pg_stat_activity WHERE state='active' ORDER BY xact_start ASC LIMIT 10;"
```

**关键发现**: 1. 活跃会话数（state='active'）已达到max_connections上限（1000）。2. 线程池等待队列中有超过200个会话。3. 发现一个最早的活跃事务（xact_start）开始于2小时前，其SQL是一个对核心业务表的大批量UPDATE操作，但尚未提交。该会话状态为‘active’，但query字段显示为空（可能已执行完但事务未结束）。

**考虑的假设**: B4-RC-01, B4-RC-02, A6-RC-02
**排除的假设**: B4-RC-01 (线程池大小配置不足)：检查thread_pool_attr配置为‘16,64’，即16个线程组，每组64个线程，理论可处理1024个连接，配置本身充足。, B4-RC-02 (大量慢查询长期占用线程)：检查pg_stat_activity，除长事务外，其他会话的query_start时间较新，且查询本身不复杂。问题焦点在于大量会话被阻塞，而非自身执行慢。

### 根因确认 [T+15m]

DBA进一步分析锁等待情况，确认阻塞源头。

**确认根因**: A6-RC-02
**证据**: 执行查询 `gsql -d postgres -c "SELECT pid, relation, mode, granted FROM pg_locks WHERE pid = <长事务PID> AND mode LIKE '%Exclusive%';"` 发现该长事务持有了目标表的RowExclusiveLock。再执行 `gsql -d postgres -c "SELECT waiting_pid, waiting_query, blocking_pid, blocking_query FROM dbe_perf.waiting_on_lock WHERE blocking_pid = <长事务PID>;"`，结果显示有超过300个会话正在等待被这个长事务持有的锁。这证实了一个未提交的长事务（批量UPDATE后未COMMIT）持有了大量行锁，阻塞了后续所有对相同行的DML操作，导致这些操作对应的线程被长期占用，最终耗尽线程池资源，引发队列积压。

### 修复措施

与业务方确认该长事务可中断后，采取紧急措施终止该事务以释放锁和线程资源。随后优化批量操作逻辑，并加强事务监控。

**修复操作**:

- 使用超级用户执行 `SELECT pg_terminate_backend(<长事务PID>);` 终止阻塞源头事务。
- 观察线程池队列和活跃连接数迅速下降，应用连接恢复。
- 建议业务侧将大批量UPDATE操作拆分为小批次，每批次后及时提交，并设置合理的statement_timeout。
- 部署监控脚本，定期扫描 `pg_stat_activity` 中事务持续时间过长的会话并告警。
