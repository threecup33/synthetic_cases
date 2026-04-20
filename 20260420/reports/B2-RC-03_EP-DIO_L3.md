# 客户端未读取结果导致线程池耗尽引发磁盘I/O等待告警

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `B2-RC-03_EP-DIO_L3` |
| 生成模式 | direct |
| 根因 | B2-RC-03 — 客户端未读取结果致发送缓冲区满 |
| 表象入口 | OB-028 — 磁盘I/O等待率高（await持续高） |
| 入口组 | EP-DIO |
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
  - `max_connections` = `1000`
  - `thread_pool_workers` = `64`
  - `shared_buffers` = `8GB`
  - `work_mem` = `64MB`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| B2-RC-03 | RC | 客户端未读取结果致发送缓冲区满 | root_cause |
| OB-005 | OB | 语句长时间running无进展 | intermediate |
| OB-014 | OB | 线程池队列积压 | intermediate |
| OB-015 | OB | 活跃线程数达到配置上限 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | intermediate |
| OB-028 | OB | 磁盘I/O等待率高（await持续高） | surface |

### 因果边

- **B2-RC-03** → **OB-005**: 客户端应用因网络或自身处理能力问题，未及时读取查询结果，导致数据库服务端发送缓冲区满，TCP窗口关闭，发送进程被阻塞，查询状态持续为running但无进展。
- **OB-005** → **OB-014**: 大量被阻塞的查询长时间占用数据库会话和线程池中的工作线程，导致新的查询请求无法获取线程资源，在队列中积压。
- **OB-014** → **OB-015**: 线程池队列积压导致所有配置的工作线程（max_thread_pool_workers）均被占用，活跃线程数达到上限，系统无法处理新的并发请求。
- **OB-015** → **OB-004**: 由于所有工作线程被阻塞的查询占用，新的查询请求（包括系统监控、业务查询等）需要长时间排队等待，导致整体查询响应时间异常升高。
- **OB-004** → **OB-028**: 大量查询（包括被阻塞的和新排队的）在等待期间，其关联的后台进程（如autovacuum、checkpoint）以及部分需要磁盘I/O的查询仍在运行，它们与系统其他I/O任务争抢磁盘资源，导致磁盘I/O等待队列变长，await指标持续升高。

## 误导假设

### 假设 1: B2-RC-01 — 等待行锁被其他事务阻塞

- 支持该假设的 OB: OB-005, OB-010
- 排除证据: 使用 gsql 连接数据库，查询 dbe_perf.wait_events 和 pg_stat_activity，发现大量会话的 wait_event 并非 'transactionid' 或 'tuple' 等锁等待事件，而是 'ClientWrite' 或 'ClientRead'。同时，查询 pg_locks 视图，未发现与这些长时间运行会话相关的行级锁（ExclusiveLock/RowExclusiveLock）冲突。排除了行锁阻塞的可能性。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发磁盘I/O等待率（await）持续超过50ms的告警，告警对象为主数据库节点。同时，业务侧反馈部分查询响应变慢。

**观察到的现象**: OB-028

### 排查过程 [T+5m]

登录主节点，首先检查系统级I/O状态，确认iostat显示await指标异常。随后检查数据库活动会话和线程池状态。

**观察到的现象**: OB-005, OB-014, OB-015, OB-010

**执行的命令**:

```sql
iostat -x 1 5
```

```sql
gsql -d postgres -c "SELECT count(*), state FROM dbe_perf.session_stat_activity WHERE pid <> pg_backend_pid() GROUP BY state;"
```

```sql
gsql -d postgres -c "SELECT * FROM dbe_perf.thread_wait_status WHERE node_name = (SELECT local_node_name FROM pgxc_node WHERE node_type='C');"
```

```sql
gsql -d postgres -c "SELECT wait_event, count(*) FROM dbe_perf.wait_events GROUP BY wait_event ORDER BY count DESC;"
```

**关键发现**: 1. iostat确认磁盘await持续在80ms左右。2. 发现大量会话（约50个）状态为 'active' 但已运行超过10分钟。3. 线程池显示所有64个工作线程均为 'active' 状态，且队列中有请求等待。4. 等待事件统计中，'ClientWrite' 事件数量最多。

**考虑的假设**: B2-RC-01, B2-RC-02, B2-RC-03
**排除的假设**: B2-RC-01：通过检查 pg_locks 和 wait_events，未发现行锁争用证据。, B2-RC-02：检查后台进程（如gs_basebackup, gs_dump）和并发大查询，未发现异常的集中I/O任务。

### 根因确认 [T+25m]

深入分析长时间 'active' 的会话，检查其查询语句和客户端状态。

**确认根因**: B2-RC-03
**证据**: 使用 gsql 执行：SELECT pid, application_name, client_addr, query_start, state, sent_count, write_count FROM dbe_perf.session_stat_activity WHERE state = 'active' AND pid <> pg_backend_pid() ORDER BY query_start; 发现多个来自同一应用服务器（client_addr）的会话，执行的是相同的报表查询，sent_count 和 write_count 值在最初增长后长时间停滞，但查询状态仍为 'active'。结合 netstat 检查对应客户端连接，发现 TCP 发送窗口（Send-Q）堆积巨大，而接收窗口（Recv-Q）为0，表明服务端数据已发出但客户端未接收。确认是客户端应用进程僵死或网络层丢包，导致未读取查询结果，进而使数据库端发送缓冲区满，阻塞了工作线程。

### 修复措施

定位并修复客户端问题，清理数据库阻塞会话。

**修复操作**:

- 1. 联系应用运维团队，重启故障的应用服务器进程。
- 2. 在确认客户端连接已中断后，使用 `SELECT pg_terminate_backend(pid) FROM dbe_perf.session_stat_activity WHERE client_addr = '故障应用IP' AND state = 'active';` 终止残留的数据库会话。
- 3. 观察线程池状态恢复，活跃线程数下降，队列清空。
- 4. 建议应用侧增加查询超时和连接池健康检查机制，避免类似情况发生。
