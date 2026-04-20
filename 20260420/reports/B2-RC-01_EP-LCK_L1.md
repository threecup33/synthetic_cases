# 并发更新热点账户导致死锁与语句Hang

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `B2-RC-01_EP-LCK_L1` |
| 生成模式 | direct |
| 根因 | B2-RC-01 — 等待行锁被其他事务阻塞 |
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
  - `deadlock_timeout` = `1s`
  - `lock_timeout` = `0`
  - `max_connections` = `500`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| B2-RC-01 | RC | 等待行锁被其他事务阻塞 | root_cause |
| OB-005 | OB | 语句长时间running无进展 | intermediate |
| OB-011 | OB | 死锁日志出现 | surface |

### 因果边

- **B2-RC-01** → **OB-005**: 事务T1持有表t1中某行的行锁（例如，FOR UPDATE），事务T2尝试更新同一行时，因无法获取锁而进入等待状态，导致其SQL语句在pg_stat_activity中长时间显示为‘active’但无进展。
- **OB-005** → **OB-011**: 当第三个事务T3也尝试获取被T1和T2以不同顺序锁定的资源（例如，T1锁了行A，T2等待行A但持有行B，T3锁了行B并等待行A）时，形成了循环等待依赖，GaussDB的死锁检测器（deadlock_timeout后）检测到该情况，主动中断其中一个事务并记录死锁日志。

## 诊断过程

### 告警触发 [T+0m]

DBA收到应用告警，显示多个转账业务请求超时失败。检查数据库日志（$GAUSSLOG/pg_log/dn_6001/postgresql-2024-xx-xx_xxxxxx.log），发现频繁出现‘deadlock detected’错误日志。

**观察到的现象**: OB-011

### 排查过程 [T+5m]

登录主库，首先检查当前活动会话，发现多个会话长时间处于‘active’状态，执行相同的UPDATE语句但无进展。同时，检查锁等待情况。

**观察到的现象**: OB-005, OB-010

**执行的命令**:

```sql
gsql -d postgres -p 26000 -c "SELECT pid, usename, application_name, state, query, now() - xact_start AS xact_duration FROM pg_stat_activity WHERE state = 'active' AND query LIKE '%UPDATE account%' ORDER BY xact_start;"
```

```sql
gsql -d postgres -p 26000 -c "SELECT w.locktype, w.pid AS waiting_pid, w.relation::regclass, w.mode, w.page, w.tuple, b.pid AS blocking_pid, b.mode AS blocking_mode FROM pg_locks w JOIN pg_locks b ON w.database = b.database AND w.relation = b.relation AND w.page = b.page AND w.tuple = b.tuple WHERE NOT w.granted AND b.granted AND w.pid != b.pid;"
```

```sql
gsql -d postgres -p 26000 -c "SELECT relname, n_dead_tup, last_autovacuum FROM pg_stat_user_tables WHERE relname = 'account';"
```

**关键发现**: 1. 发现5个会话执行`UPDATE account SET balance = balance - ? WHERE id = ?`已超过30秒，状态为‘active’。2. 锁查询显示这些会话在等待同一个表（account）上同一行的行锁（tuple），且被另一个未提交的事务阻塞。3. account表的死元组数量正常，autovacuum近期有执行。

**考虑的假设**: B1-RC-06, B2-RC-02
**排除的假设**: B1-RC-06 (autovacuum清理速率追不上写入产生死元组速率): 排除，因为pg_stat_user_tables显示n_dead_tup不高，且last_autovacuum时间很近，表膨胀不是主要原因。, B2-RC-02 (存储子系统被并发任务挤占致I/O排队): 排除，通过`iostat -x 1`观察磁盘await和util指标正常，且语句等待的是锁而非I/O事件。

### 根因确认 [T+15m]

深入分析阻塞链和业务逻辑。找到持有锁的阻塞会话，并检查其执行语句。同时，与应用开发确认转账业务逻辑。

**确认根因**: B2-RC-01
**证据**: 1. 通过`pg_blocking_pids()`函数追溯，发现源头阻塞事务T1执行了一个复杂的批量处理`SELECT ... FOR UPDATE`语句，锁定了大量账户行，但未提交。2. 应用代码确认，转账业务逻辑为：先查询并锁定转出账户（SELECT ... FOR UPDATE），再查询并锁定转入账户，最后执行两个UPDATE。当高并发对少数几个热门账户（如系统账户）进行双向转账时，容易形成事务T1锁A等B，事务T2锁B等A的循环等待。3. 死锁日志中的等待关系图与上述分析吻合。根本原因是热点行上的行锁竞争，以及应用层获取锁的顺序不一致，最终触发了死锁。

### 修复措施

短期解决当前阻塞，长期优化应用逻辑。

**修复操作**:

- 紧急措施：使用`SELECT pg_terminate_backend(pid)`终止源头长事务T1（需业务确认可中断），释放锁，让其他等待事务继续。
- 应用优化：建议修改转账逻辑，对所有账户更新操作强制按账户ID全局统一排序（例如，始终先锁ID小的账户，再锁ID大的账户），以消除循环等待条件。
- 数据库层面：评估并适当调低`deadlock_timeout`，让死锁更快被检测和化解，但需注意检测开销。
