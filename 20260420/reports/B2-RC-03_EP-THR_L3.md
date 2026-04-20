# 应用未消费查询结果致线程池饱和与连接排队

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `B2-RC-03_EP-THR_L3` |
| 生成模式 | direct |
| 根因 | B2-RC-03 — 客户端未读取结果致发送缓冲区满 |
| 表象入口 | OB-014 — 线程池队列积压 |
| 入口组 | EP-THR |
| 复杂度等级 | L2 (score=7) |
| 链路深度 | 4 |
| 涉及 OB 数 | 5 |
| 误导假设数 | 1 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 主备
- 节点数: 3
- 数据库版本: openGauss 5.0.0
- 关键配置:
  - `thread_pool_worker` = `64`
  - `max_connections` = `1000`
  - `session_timeout` = `10min`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| B2-RC-03 | RC | 客户端未读取结果致发送缓冲区满 | root_cause |
| OB-005 | OB | 语句长时间running无进展 | intermediate |
| OB-015 | OB | 活跃线程数达到配置上限 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | intermediate |
| OB-018 | OB | pg_stat_activity显示大量active查询 | intermediate |
| OB-014 | OB | 线程池队列积压 | surface |

### 因果边

- **B2-RC-03** → **OB-005**: 客户端应用在处理完业务逻辑后，未及时调用fetch读取查询结果，导致数据库服务端发送缓冲区被占满，TCP窗口变为0，服务端进程被阻塞在发送数据的系统调用上，查询状态持续为‘running’但无实际进展。
- **OB-005** → **OB-015**: 大量处于‘running’状态的会话进程因发送缓冲区满而被阻塞，无法释放其占用的线程池工作线程。这些线程被长时间占用，导致活跃工作线程数迅速达到thread_pool_worker配置的上限。
- **OB-015** → **OB-004**: 由于活跃工作线程数达到上限，线程池无法分配新的线程来处理新到达的客户端连接请求。新请求被迫在队列中等待，导致这些新查询的响应时间（从连接到开始执行）急剧升高。
- **OB-004** → **OB-018**: 新连接请求在队列中等待，但连接建立后，其查询状态在pg_stat_activity中显示为‘active’。同时，那些被阻塞的旧会话状态也保持‘active’。这导致视图中累积了大量状态为‘active’的会话记录。
- **OB-018** → **OB-014**: 线程池管理器（thread pool）检测到所有工作线程均被占用，且仍有连接请求到达，于是将这些请求放入等待队列。监控系统通过查询dbe_perf.thread_wait_status或相关视图，观察到线程池队列长度（pending_list）持续增长，触发‘线程池队列积压’告警。

## 误导假设

### 假设 1: B2-RC-01 — 等待行锁被其他事务阻塞

- 支持该假设的 OB: OB-005, OB-010
- 排除证据: DBA通过gsql连接数据库，查询dbe_perf.wait_events视图，发现大量等待事件并非‘Lock’相关（如‘RowLock’），而是‘ClientWrite’或‘Streaming’相关。同时，执行`SELECT pg_blocking_pids(pid) FROM pg_stat_activity WHERE state='active' AND wait_event_type='Lock';` 查询，返回结果为空，确认没有会话在等待行锁。排除了锁竞争导致语句Hang的假设。

## 诊断过程

### 告警触发 [T+0m]

监控平台触发告警：数据库主节点‘线程池队列积压’（OB-014）。同时，应用侧反馈部分业务接口响应超时，新建数据库连接缓慢。

**观察到的现象**: OB-014

### 排查过程 [T+5m]

DBA登录主库，首先检查数据库整体状态和活跃会话。

**观察到的现象**: OB-015, OB-005, OB-018

**执行的命令**:

```sql
gsql -d postgres -c "SELECT count(*), state FROM pg_stat_activity WHERE pid <> pg_backend_pid() GROUP BY state;"
```

```sql
gsql -d postgres -c "SELECT * FROM dbe_perf.thread_wait_status WHERE thread_name like '%worker%' LIMIT 10;"
```

**关键发现**: 发现大量会话（超过60个）状态为‘active’。thread_wait_status显示几乎所有worker线程状态均为‘wait client’，且pending_list队列长度不为0。活跃线程数已达thread_pool_worker（64）的配置上限（OB-015）。许多‘active’会话的state_change时间已过去数分钟，但查询本身并不复杂（OB-005， OB-018）。

**考虑的假设**: B2-RC-01, B2-RC-03
**排除的假设**: B2-RC-01：通过检查等待事件和锁依赖关系，未发现行锁等待链。

### 根因确认 [T+15m]

聚焦于那些长时间‘active’的会话。通过操作系统工具和数据库内部信息，分析这些会话卡住的原因。

**确认根因**: B2-RC-03
**证据**: 1. 对几个长时间‘active’的会话PID使用`ss -tnp | grep -E 'ESTAB.*pid=<PID>'`查看TCP状态，发现发送队列（Send-Q）积压了大量数据，而接收队列（Recv-Q）为0，表明客户端没有接收数据。
2. 在数据库端，对其中一个会话执行`SELECT pg_catalog.pg_stat_get_backend_pid(s.backendid), pg_catalog.pg_stat_get_backend_activity(s.backendid) FROM pg_catalog.pg_stat_get_activity(NULL) AS s WHERE pid=<PID>;`，确认其正在执行一个简单的SELECT查询。
3. 联系应用团队，确认其最近部署的版本中，某个批处理模块在发起查询后，由于逻辑错误，在循环中只执行了`gsql`命令或JDBC的`executeQuery`，但没有循环调用`ResultSet.next()`来取回所有数据，导致连接和线程被挂起。这直接导致了服务端发送缓冲区满（B2-RC-03）。

### 修复措施

修复应用逻辑并重启受影响的数据库连接。

**修复操作**:

- 1. 立即通知应用团队回滚有缺陷的批处理版本。
- 2. 对于已阻塞的数据库会话，在评估业务影响后，使用`SELECT pg_terminate_backend(pid) FROM pg_stat_activity WHERE application_name = '问题批处理应用' AND state = 'active' AND state_change < now() - interval '5 minutes';` 终止其连接，释放线程池工作线程。
- 3. 建议应用团队在代码中确保总是完整消费查询结果集，并为数据库操作设置合理的超时时间。
- 4. 监控线程池队列长度和‘wait client’事件数量，确认指标恢复正常。
