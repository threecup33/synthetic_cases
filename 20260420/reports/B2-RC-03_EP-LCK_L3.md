# 客户端未消费结果集导致发送阻塞，间接引发锁超时与死锁告警

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `B2-RC-03_EP-LCK_L3` |
| 生成模式 | direct |
| 根因 | B2-RC-03 — 客户端未读取结果致发送缓冲区满 |
| 表象入口 | OB-011 — 死锁日志出现 |
| 入口组 | EP-LCK |
| 复杂度等级 | L2 (score=7) |
| 链路深度 | 4 |
| 涉及 OB 数 | 5 |
| 误导假设数 | 1 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 主备
- 节点数: 2
- 数据库版本: openGauss 5.0.0
- 关键配置:
  - `lock_timeout` = `30s`
  - `max_connections` = `1000`
  - `shared_buffers` = `16GB`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| B2-RC-03 | RC | 客户端未读取结果致发送缓冲区满 | root_cause |
| OB-005 | OB | 语句长时间running无进展 | intermediate |
| OB-010 | OB | 锁等待出现 | intermediate |
| OB-012 | OB | 锁等待时间超过lock_timeout | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | intermediate |
| OB-011 | OB | 死锁日志出现 | surface |

### 因果边

- **B2-RC-03** → **OB-005**: 应用客户端在处理完业务逻辑后，未及时调用 fetch 或关闭游标，导致数据库服务端发送缓冲区（TCP send buffer）被查询结果填满，服务端进程因无法发送数据而阻塞在 write 系统调用上，查询状态持续为 running。
- **OB-005** → **OB-010**: 该被阻塞的服务端进程持有一个事务ID锁（TransactionId lock）或其它锁。由于进程被卡在发送缓冲区满的I/O等待中，无法继续执行事务提交或释放锁资源的操作，导致锁被长期持有。
- **OB-010** → **OB-012**: 其他并发事务（例如更新同一行数据）需要获取被该进程持有的锁，因此进入锁等待状态。由于锁持有者（被卡住的进程）无法释放锁，等待时间不断累积，最终超过了数据库配置的 lock_timeout 参数值。
- **OB-012** → **OB-004**: 锁等待超时后，数据库会主动取消等待锁的查询，并向客户端返回错误。从应用视角看，这些并发更新操作的响应时间因等待超时而显著升高，表现为业务接口超时或报错。
- **OB-004** → **OB-011**: 应用层在收到锁超时错误后，通常会进行重试或回滚。在复杂的业务逻辑下，重试操作可能以不同的顺序再次请求相同的锁资源，与系统中其他正在等待或持有锁的事务形成循环等待条件，从而触发数据库的死锁检测机制，在日志中生成死锁报告。

## 误导假设

### 假设 1: B2-RC-01 — 等待行锁被其他事务阻塞

- 支持该假设的 OB: OB-010, OB-012
- 排除证据: 通过 gsql 连接数据库，查询 dbe_perf.wait_events 视图，发现大量等待事件为 'ClientWrite' 或 'Streaming'，而非 'Lock' 或 'TransactionId'。同时，查询 pg_catalog.pg_locks 并与 pg_catalog.pg_stat_activity 关联，发现持有锁的会话状态为 'active'，但其 wait_event 显示为客户端I/O等待，且该会话的查询已执行完毕（query 字段显示为 SELECT 语句，但 state 为 active），表明它不是在等待其他行锁，而是卡在了向客户端发送结果的阶段。

## 诊断过程

### 告警触发 [T+0m]

监控平台收到数据库死锁告警。应用日志中也频繁出现 'deadlock detected' 错误，导致部分订单更新失败。

**观察到的现象**: OB-011

### 排查过程 [T+5m]

DBA 登录主库，首先检查当前锁和等待情况。初步观察发现存在锁等待和超时，怀疑是常见的行锁竞争。

**观察到的现象**: OB-010, OB-012, OB-004

**执行的命令**:

```sql
gsql -d postgres -c "SELECT pid, locktype, relation::regclass, mode, granted, fastpath FROM pg_catalog.pg_locks WHERE NOT granted;"
```

```sql
gsql -d postgres -c "SELECT pid, state, query, wait_event_type, wait_event FROM dbe_perf.session_stat_activity WHERE state != 'idle';"
```

```sql
tail -n 50 /gaussdb/data/pg_log/postgresql-*.log | grep -A 5 -B 5 'deadlock'
```

**关键发现**: 发现多个会话在等待 ExclusiveLock。查看活动会话，有几个长时间处于 'active' 状态的 SELECT 查询引起了注意。死锁日志显示涉及两个更新事务在争夺同一张表的行锁。

**考虑的假设**: B2-RC-01

### 排查过程 [T+20m]

深入分析持有锁的‘慢查询’会话。发现这些SELECT查询逻辑简单，按常理应已执行完毕。检查其等待事件和网络状态。

**观察到的现象**: OB-005

**执行的命令**:

```sql
gsql -d postgres -c "SELECT s.pid, s.query, s.state, s.wait_event, s.client_addr, s.backend_start, pg_catalog.pg_size_pretty(pg_catalog.pg_stat_get_activity_send_size(s.pid)) as send_size FROM dbe_perf.session_stat_activity s WHERE s.pid IN (SELECT DISTINCT pid FROM pg_catalog.pg_locks WHERE NOT granted);"
```

```sql
ss -tnp | grep `ps aux | grep gaussdb | grep -v grep | awk '{print $2}'` | grep ESTAB
```

```sql
gsql -d postgres -c "SELECT * FROM dbe_perf.wait_events ORDER BY wait_count DESC LIMIT 10;"
```

**关键发现**: 关键发现：持有锁的会话，其 wait_event 为 'ClientWrite'，且 send_size 持续为一个较大的非零值（例如几MB），状态却为 'active'。这表明查询执行已结束，结果集已生成，但数据堆积在服务端的发送缓冲区，未能成功送达客户端。同时，wait_events 视图中 'ClientWrite' 事件计数异常高。

**考虑的假设**: B2-RC-01, B2-RC-03
**排除的假设**: B2-RC-01

### 根因确认 [T+35m]

结合应用排查，确认问题根源。联系应用开发人员，检查对应服务的代码逻辑。

**确认根因**: B2-RC-03
**证据**: 应用代码 review 发现，在使用数据库连接池执行一个返回大量结果（数十万行）的统计查询后，业务逻辑层在获取前几行数据后便因逻辑判断提前返回，但未关闭数据库游标（Cursor）或连接。连接池将该物理连接归还后，新的业务复用该连接，但服务端仍试图向这个可能已不关心结果的客户端发送剩余数据，导致 TCP 发送窗口满，服务端进程阻塞。该进程持有的事务锁无法释放，进而引发后续一系列锁超时和死锁。在数据库端，通过 `netstat` 查看该会话对应的 TCP 连接，发现 Send-Q 积压巨大，而 Recv-Q 为 0，证实了客户端未读取数据。

### 修复措施

修复措施分为应用侧和数据库侧。

**修复操作**:

- 1. 应用侧紧急修复：修改问题代码，确保在任何执行路径下，数据库游标和结果集都被正确关闭和释放。对于大结果集查询，考虑使用分页或限制返回行数。
- 2. 数据库侧临时缓解：使用 `SELECT pg_catalog.pg_terminate_backend(pid)` 终止 identified 的阻塞源头会话，立即释放锁。
- 3. 长期防护：考虑在数据库连接池配置或ORM框架中设置 `statement_timeout` 或 `query_timeout`，防止单个查询无限期占用资源。建议应用侧增加查询结果集大小的检查和限制。
