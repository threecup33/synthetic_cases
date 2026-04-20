# 长事务阻塞CM健康检查致集群不可用

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `A6-RC-02_EP-CLU_L2` |
| 生成模式 | direct |
| 根因 | A6-RC-02 — 长事务未提交持续占用资源 |
| 表象入口 | OB-041 — 集群进入不可用状态 |
| 入口组 | EP-CLU |
| 复杂度等级 | L2 (score=4) |
| 链路深度 | 3 |
| 涉及 OB 数 | 3 |
| 误导假设数 | 0 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 分布式
- 节点数: 6
- 数据库版本: GaussDB 6.0
- 关键配置:
  - `lock_timeout` = `1min`
  - `statement_timeout` = `0`
  - `thread_pool_workers` = `64`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| A6-RC-02 | RC | 长事务未提交持续占用资源 | root_cause |
| OB-005 | OB | 语句长时间running无进展 | intermediate |
| OB-040 | OB | CM检测到DN下线 | intermediate |
| OB-041 | OB | 集群进入不可用状态 | surface |

### 因果边

- **A6-RC-02** → **OB-005**: 一个未提交的长事务持有AccessExclusiveLock锁，阻塞了后续所有需要访问相同表的DDL和部分DML操作，导致这些被阻塞的语句在pg_stat_activity中长时间处于‘active’状态，无法完成。
- **OB-005** → **OB-040**: 被长事务阻塞的语句中，包含了集群管理组件（CM Agent）定期执行的健康检查SQL（例如查询系统表状态）。这些检查语句因锁等待而超时失败，导致CM连续多次无法获取DN的心跳或状态信息，误判该DN已故障下线。
- **OB-040** → **OB-041**: 在分布式（CN/DN）架构下，CM检测到主DN下线后，会尝试触发备DN升主。但由于备DN与主DN之间存在复制延迟或网络问题，升主流程失败。CM无法在仲裁时间内选出新的主DN，导致该分片（shard）无可用数据节点，整个集群进入不可用状态，拒绝所有读写请求。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发告警，显示生产集群状态为‘不可用’。通过gsql连接任意CN节点均失败，报错‘FATAL: No available connection to the Datanode’。集群管理界面显示，其中一个分片（Group 1）的主DN状态为‘Down’，且备DN状态为‘Standby’，该分片无主节点。

**观察到的现象**: OB-041

### 排查过程 [T+5m]

首先通过cm_ctl工具检查集群状态，确认Group 1的主DN（dn_6001）被CM标记为故障。尝试登录故障DN主机，发现GaussDB进程仍在运行。通过gsql直连该DN的本地端口，可以连接但执行简单查询（如SELECT 1）响应极慢或超时。检查dbe_perf.session_stat_activity视图，发现大量会话状态为‘active’，但查询已运行很长时间。进一步查看锁等待情况。

**观察到的现象**: OB-005, OB-040

**执行的命令**:

```sql
cm_ctl query -Cvid
```

```sql
gsql -p 6001 -d postgres -c "SELECT datid, pid, state, query, xact_start, now()-xact_start as duration FROM dbe_perf.session_stat_activity WHERE state='active' ORDER BY duration DESC LIMIT 10;"
```

```sql
gsql -p 6001 -d postgres -c "SELECT locktype, relation::regclass, mode, granted, pid, wait_event FROM pg_catalog.pg_locks WHERE NOT granted ORDER BY pid;"
```

```sql
gsql -p 6001 -d postgres -c "SELECT relation::regclass, mode, pid, granted FROM pg_catalog.pg_locks WHERE relation = 'pg_class'::regclass;"
```

**关键发现**: 发现一个PID为 12345 的会话，其事务开始时间（xact_start）在2小时前，状态为‘idle in transaction’。该会话持有一个对‘pg_class’系统表的AccessExclusiveLock锁。同时，有数十个其他会话（包括一些CM Agent发起的查询）在等待同一个锁，其wait_event为‘Lock’，状态为‘active’但已持续数分钟无进展。CM的健康检查SQL因需要读取系统表，也被该锁阻塞。

**考虑的假设**: A6-RC-05, A4-RC-03, A3-RC-01
**排除的假设**: A6-RC-05（线程池耗尽）：检查thread_pool_status视图，活跃线程数未达到上限，且被阻塞的会话已在线程池中，非因无法获取线程而排队。, A4-RC-03（CN与DN连接中断）：直连DN可通，且DN进程内存在大量活跃会话，证明网络连接和进程本身未中断。, A3-RC-01（网络抖动致选主超时）：检查CM日志和网络监控，在故障时间点附近未发现明显的网络丢包或延迟激增。问题根源于DN内部锁争用，而非节点间通信问题。

### 根因确认 [T+25m]

定位到持锁的长事务会话（PID 12345）。查询其对应的应用信息和最后执行的SQL。确认该事务由一个批处理作业开启，在执行了一系列更新后未提交，且连接未断开，导致事务一直处于打开状态。该事务持有的AccessExclusiveLock阻塞了所有后续需要访问pg_class（如检查表是否存在、获取表结构）的查询，其中就包括CM Agent定期执行的健康检查语句。CM因健康检查连续超时，误判DN故障并触发故障切换流程，最终因备库升主失败导致集群不可用。

**确认根因**: A6-RC-02
**证据**: 1. dbe_perf.session_stat_activity显示PID 12345的会话xact_start为2小时前，状态为‘idle in transaction’。2. pg_locks显示该会话持有对pg_class的AccessExclusiveLock，且大量其他会话（PID包含CM Agent进程）在等待此锁。3. 结合应用日志，确认该会话对应的批处理作业在2小时前开始，但作业脚本中存在异常分支未执行COMMIT或ROLLBACK。

### 修复措施

在确保数据一致性的前提下，终止阻塞源头——长事务会话，释放锁资源。随后由CM自动恢复集群状态。

**修复操作**:

- 1. 在dn_6001上，使用超级用户执行：SELECT pg_terminate_backend(12345); 终止长事务会话。
- 2. 观察pg_locks和session_stat_activity，确认锁等待链解除，被阻塞的CM健康检查语句迅速完成。
- 3. 等待约1分钟后，使用cm_ctl query -Cvid观察，CM重新识别到dn_6001为健康状态，并恢复其为主DN角色。
- 4. 集群状态自动恢复为‘可用’，业务连接恢复正常。
- 5. 后续优化：为应用批处理作业增加事务超时（statement_timeout）和锁等待超时（lock_timeout）设置；优化作业脚本的异常处理逻辑，确保事务总是被提交或回滚。
