# 客户端未读取结果导致发送缓冲区满，进而引发死锁告警

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `B2-RC-03_EP-LCK_L1` |
| 生成模式 | direct |
| 根因 | B2-RC-03 — 客户端未读取结果致发送缓冲区满 |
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
  - `max_connections` = `500`
  - `shared_buffers` = `16GB`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| B2-RC-03 | RC | 客户端未读取结果致发送缓冲区满 | root_cause |
| OB-010 | OB | 锁等待出现 | intermediate |
| OB-011 | OB | 死锁日志出现 | surface |

### 因果边

- **B2-RC-03** → **OB-010**: 客户端应用在处理完业务逻辑后，未及时读取数据库返回的查询结果，导致数据库服务端发送缓冲区（TCP send buffer）被占满。服务端进程因此阻塞在向该客户端发送数据的系统调用上，无法释放其持有的锁资源。
- **OB-010** → **OB-011**: 持有锁的事务（Tx-A）因发送缓冲区满而阻塞，长时间无法提交或回滚。其他事务（Tx-B）在请求被Tx-A锁定的资源时，会进入锁等待状态。当多个事务形成循环等待依赖（例如，Tx-B等待Tx-A，Tx-A因客户端未读取结果而阻塞，Tx-C又等待Tx-B持有的其他锁），且等待时间超过死锁检测周期（deadlock_timeout）后，数据库的死锁检测器会触发并记录死锁日志。

## 诊断过程

### 告警触发 [T+0m]

监控系统告警显示数据库主节点出现死锁。检查 pg_log 目录下的 postgresql-2024-xx-xx_xxxxxx.log 文件，发现存在多条死锁日志，涉及多个业务表。应用日志也报告了“deadlock detected”错误。

**观察到的现象**: OB-011

### 排查过程 [T+5m]

登录主节点，使用 gsql 连接数据库，查询当前锁等待和活动会话信息。

**观察到的现象**: OB-010

**执行的命令**:

```sql
gsql -d postgres -p 5432 -c "SELECT pid, locktype, relation::regclass, mode, granted, fastpath FROM pg_locks WHERE NOT granted;"
```

```sql
gsql -d postgres -p 5432 -c "SELECT pid, state, query, wait_event_type, wait_event FROM dbe_perf.session WHERE state = 'active';"
```

```sql
gsql -d postgres -p 5432 -c "SELECT pg_blocking_pids(pid) AS blocking_pids, pid, state, query FROM dbe_perf.session WHERE state = 'active' AND cardinality(pg_blocking_pids(pid)) > 0;"
```

**关键发现**: 发现多个会话（pid: 1001, 1002）处于‘active’状态，但 wait_event_type 为 ‘Client’， wait_event 为 ‘ClientWrite’。这些会话持有 ExclusiveLock 或 RowExclusiveLock，并且是其他等待锁会话的阻塞源。然而，这些阻塞会话的查询本身是简单的 UPDATE 或 SELECT FOR UPDATE，理论上执行很快。

**考虑的假设**: B2-RC-01, B3-RC-01
**排除的假设**: B2-RC-01: 检查被阻塞会话等待的锁模式，并非简单的行锁冲突，且持有锁的会话查询逻辑简单，不涉及复杂的长事务逻辑。B3-RC-01: 查询 pg_stat_activity 中事务开始时间，持有锁的会话事务持续时间并不长，排除长事务持锁的可能。

### 根因确认 [T+15m]

进一步检查持有锁但状态异常的会话。怀疑是服务端与客户端通信问题。通过系统视图和操作系统工具检查这些会话的网络状态。

**确认根因**: B2-RC-03
**证据**: 1. 使用 `ss -tnp | grep 5432` 查看数据库连接，发现 pid 1001 和 1002 对应的 TCP 连接，发送队列（Send-Q）积压了大量数据（超过1MB），而接收队列（Recv-Q）为空。这表明数据已从数据库发出，但客户端未接收。
2. 联系应用团队，确认对应客户端进程因内部逻辑缺陷，在发起数据库写操作（UPDATE）后，未等待或读取操作完成的确认信息，便进入了一个长时间的计算循环，导致 TCP 接收缓冲区未被清空。
3. 数据库服务端进程在尝试发送查询结果（如 UPDATE 返回的行数）时，因客户端接收窗口为0（发送缓冲区满）而阻塞在 write 系统调用，表现为‘ClientWrite’等待。该进程持有的锁因此无法释放，最终与其他事务形成循环等待，触发死锁检测。

### 修复措施

修复客户端应用逻辑，确保在数据库操作后及时读取结果。临时重启受影响的客户端进程以释放数据库端阻塞的会话。

**修复操作**:

- 1. 临时措施：使用 `SELECT pg_terminate_backend(1001), pg_terminate_backend(1002);` 终止被卡住的服务端会话，立即释放锁资源，解除死锁。
- 2. 根本解决：修复客户端应用程序代码，在所有数据库操作调用后，强制读取并处理返回结果（即使不关心结果，也需要调用类似 `fetchall()` 或 `commit()` 的方法来清空通道），确保TCP发送缓冲区不被占满。
- 3. 优化：考虑在应用层配置合理的SQL执行超时（statement_timeout）和事务超时（idle_in_transaction_session_timeout），防止类似情况长时间挂起资源。
