# 客户端未读取查询结果导致线程池队列积压

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `B2-RC-03_EP-THR_L1` |
| 生成模式 | direct |
| 根因 | B2-RC-03 — 客户端未读取结果致发送缓冲区满 |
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
  - `thread_pool_attr` = `16, 100`
  - `max_connections` = `1000`
  - `tcp_keepalives_idle` = `60`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| B2-RC-03 | RC | 客户端未读取结果致发送缓冲区满 | root_cause |
| OB-005 | OB | 语句长时间running无进展 | intermediate |
| OB-014 | OB | 线程池队列积压 | surface |

### 因果边

- **B2-RC-03** → **OB-005**: 客户端应用在发起查询后，未及时通过fetch操作读取结果集。数据库服务端进程（backend）在完成查询计算后，会将结果数据写入TCP发送缓冲区。当发送缓冲区因客户端未读取而填满后，服务端进程会阻塞在write系统调用上，等待缓冲区有可用空间。从外部看，该查询语句状态持续为‘running’，但实际执行已完成，只是在等待网络I/O。
- **OB-005** → **OB-014**: 多个服务端进程因发送缓冲区满而长时间处于‘running’状态，持续占用线程池中的工作线程。由于线程池大小（thread_pool_attr）配置有限，这些被占用的线程无法释放以处理新请求。新的客户端连接请求到达时，因无空闲线程可用，只能进入等待队列，导致线程池队列持续积压。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发告警，显示数据库主节点线程池队列长度持续超过阈值（如80），大量新建连接请求被排队等待，部分应用报错‘连接被拒绝’或‘连接超时’。

**观察到的现象**: OB-014

### 排查过程 [T+5m]

DBA登录主节点，首先检查数据库连接和线程状态。

**观察到的现象**: OB-005, OB-015

**执行的命令**:

```sql
gsql -d postgres -c "SELECT count(*), state FROM pg_stat_activity WHERE pid <> pg_backend_pid() GROUP BY state;"
```

```sql
gsql -d postgres -c "SELECT * FROM dbe_perf.thread_wait_status WHERE node_name = 'dn_6001' AND thread_name like '%worker%' ORDER BY lwtid;"
```

```sql
gsql -d postgres -c "SELECT pid, query_start, state, query, wait_event_type, wait_event FROM pg_stat_activity WHERE state = 'active' ORDER BY query_start;"
```

**关键发现**: 发现大量（例如30个）会话状态为‘active’，且其查询（query）字段显示为已完成计算的SELECT语句（如‘SELECT * FROM large_table’），但这些会话的wait_event_type为‘Client’，wait_event为‘ClientWrite’。同时，thread_wait_status显示对应的工作线程状态为‘wait cmd’。活跃会话数已接近thread_pool_attr中配置的工作线程数（16）。

**考虑的假设**: B2-RC-01, B2-RC-02, B4-RC-02
**排除的假设**: B2-RC-01（锁等待）：检查pg_locks和pg_stat_activity，未发现这些‘active’会话在等待任何锁（locktype）。, B2-RC-02（I/O排队）：检查OS级磁盘I/O指标（如iostat）和数据库bgwriter、checkpoint状态，未发现异常高I/O等待。这些会话的wait_event非IO类型。, B4-RC-02（大量慢查询）：查询已运行时间（now()-query_start）并不长，且执行计划并非低效。问题核心是查询完成后卡住，而非执行慢。

### 根因确认 [T+20m]

结合‘ClientWrite’等待事件，怀疑是客户端未及时消费结果导致服务端发送阻塞。进一步在数据库服务器上使用网络工具追踪相关连接。

**确认根因**: B2-RC-03
**证据**: 1. 在数据库服务器上对几个卡住的进程PID执行 `ss -tip | grep -A1 -B1 <pid>`，发现其对应TCP连接的发送队列（Send-Q）积压了大量数据（例如几百KB），而接收队列（Recv-Q）为0，表明数据已送达客户端OS但未被应用层读取。
2. 联系应用团队，确认其部分服务实例因内部逻辑缺陷，在发起某些大数据量查询后，未完整调用fetch获取所有结果行，导致连接挂起。
3. 模拟复现：使用gsql发起一个大结果集查询但不执行\g或fetch，在另一个会话中观察该进程状态，重现了‘active’ + ‘ClientWrite’等待现象。

### 修复措施

修复客户端应用逻辑，确保查询后及时完整读取结果集。临时缓解数据库压力。

**修复操作**:

- 协调应用团队修复有缺陷的服务实例，确保数据库游标被正确关闭或结果集被完全消费。
- 对于已卡住的连接，在评估业务影响后，使用 `SELECT pg_terminate_backend(pid);` 终止部分会话以释放线程池资源。
- 建议应用侧配置查询超时（如statement_timeout）和合理的fetch size，避免单次操作数据量过大。
- 审视并适当调整 `thread_pool_attr` 和 `max_connections` 的配置比例，但明确根本原因在于客户端行为。
