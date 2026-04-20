# 客户端未读取结果集导致发送阻塞，进而引发锁等待超时与死锁日志

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `B2-RC-03_EP-LCK_L2` |
| 生成模式 | direct |
| 根因 | B2-RC-03 — 客户端未读取结果致发送缓冲区满 |
| 表象入口 | OB-011 — 死锁日志出现 |
| 入口组 | EP-LCK |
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
  - `lock_timeout` = `30s`
  - `max_connections` = `1000`
  - `statement_timeout` = `0`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| B2-RC-03 | RC | 客户端未读取结果致发送缓冲区满 | root_cause |
| OB-005 | OB | 语句长时间running无进展 | intermediate |
| OB-012 | OB | 锁等待时间超过lock_timeout | intermediate |
| OB-011 | OB | 死锁日志出现 | surface |

### 因果边

- **B2-RC-03** → **OB-005**: 应用客户端发起查询后，未及时读取结果集。数据库服务端进程（backend）需要将结果数据写入TCP发送缓冲区，但客户端接收窗口满导致发送阻塞。服务端进程因此被阻塞在发送数据的系统调用上，从数据库视角看，该查询语句状态持续为‘active’且无进展。
- **OB-005** → **OB-012**: 该被阻塞的查询语句持有一个事务级锁（如行锁）。由于语句被卡在发送阶段，事务无法提交，导致该锁被长时间持有。其他需要获取相同锁的事务（T2）进入等待状态。当等待时间超过数据库配置的 lock_timeout 参数（默认0，即不超时，但案例中假设配置了超时）后，T2的事务被强制中断并报锁等待超时错误。
- **OB-012** → **OB-011**: 当事务T2因锁等待超时被中断时，它会回滚并释放其已持有的所有锁。如果此时有第三个事务T3，其锁获取顺序与T1、T2形成了循环等待（例如 T1锁A等T2锁B，T2锁B等T1锁A，T3锁C等T1锁A，同时T2锁B等T3锁C），T2的回滚操作打破了僵局，使得数据库死锁检测机制能够识别出T1和T3之间形成了新的、简化的死锁环（T1等T3，T3等T1），从而在日志中记录死锁信息并回滚其中一个事务。

## 诊断过程

### 告警触发 [T+0m]

监控系统告警显示数据库主节点 pg_log 中出现死锁日志。应用日志同时报出大量锁等待超时错误（Lock wait timeout exceeded）。

**观察到的现象**: OB-011

### 排查过程 [T+5m]

DBA登录主库，首先检查当前活动会话和锁等待情况。

**观察到的现象**: OB-005, OB-012

**执行的命令**:

```sql
gsql -d postgres -c "SELECT pid, state, query, xact_start, now()-xact_start as duration FROM pg_stat_activity WHERE state='active' AND pid <> pg_backend_pid() ORDER BY duration DESC;"
```

```sql
gsql -d postgres -c "SELECT w.pid as waiting_pid, w.query as waiting_query, b.pid as blocking_pid, b.query as blocking_query, b.state as blocking_state, b.xact_start as blocking_txn_start, now() - b.xact_start as blocking_txn_duration FROM dbe_perf.waiting_locks wl JOIN dbe_perf.locks bl ON wl.lockid = bl.lockid AND wl.pid != bl.pid JOIN pg_stat_activity w ON wl.pid = w.pid JOIN pg_stat_activity b ON bl.pid = b.pid WHERE NOT wl.granted;"
```

**关键发现**: 发现多个会话状态为‘active’，但执行时间（duration）异常长（超过10分钟）。锁等待查询显示，这些长会话（blocking_pid）正是阻塞源，它们持有着行锁，但它们的‘blocking_query’是一个已经执行完成的简单SELECT语句。令人困惑的是，这些阻塞会话的‘blocking_state’也是‘active’。

**考虑的假设**: B2-RC-01, B2-RC-02
**排除的假设**: B2-RC-01（等待行锁被其他事务阻塞）：排查发现阻塞源事务本身并未等待其他锁，它们就是锁的持有者。, B2-RC-02（存储I/O排队致语句Hang）：检查系统iostat，磁盘await指标正常，且这些阻塞查询是已经完成执行的SELECT，不应有大量I/O。

### 根因确认 [T+20m]

进一步检查阻塞会话的网络和进程状态。怀疑这些会话可能卡在结果发送阶段。

**确认根因**: B2-RC-03
**证据**: 1. 在操作系统层面，对其中一个阻塞的backend PID使用 `ss -tip` 查看TCP状态，发现其发送队列（Send-Q）积压了大量数据，而接收队列（Recv-Q）为0，表明对端（客户端）没有接收。
2. 使用 `netstat -anp | grep <pid>` 确认了客户端IP和端口。
3. 联系应用团队确认，对应IP的客户端程序存在Bug，在发起某些查询后，连接池中的连接没有正确读取全部结果集便复用于其他请求，导致TCP窗口关闭，服务端发送缓冲区满。
4. 这些被卡住的SELECT事务在业务逻辑中位于一个显式事务块内（BEGIN; SELECT ...; UPDATE ...; COMMIT;），SELECT执行后持有了某些行锁，但由于结果发送被阻塞，后续UPDATE无法执行，事务无法提交，锁无法释放。

### 修复措施

修复客户端程序Bug，并临时清理故障会话。

**修复操作**:

- 1. 通知应用团队修复客户端连接池逻辑，确保每个查询的结果集被完全消费。
- 2. 在数据库端，使用 `SELECT pg_terminate_backend(<pid>);` 终止已确认的、因发送阻塞而Hang的backend进程，释放锁资源。
- 3. 建议应用侧为查询添加合理的 `statement_timeout` 或使用 `SET LOCAL statement_timeout` 在事务内控制单条语句执行时间，避免无限期等待发送。
