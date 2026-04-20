# 客户端未及时消费大结果集导致线程池队列积压

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `B2-RC-03_EP-THR_L2` |
| 生成模式 | direct |
| 根因 | B2-RC-03 — 客户端未读取结果致发送缓冲区满 |
| 表象入口 | OB-014 — 线程池队列积压 |
| 入口组 | EP-THR |
| 复杂度等级 | L2 (score=4) |
| 链路深度 | 3 |
| 涉及 OB 数 | 3 |
| 误导假设数 | 0 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 主备
- 节点数: 3
- 数据库版本: openGauss 5.0.0
- 关键配置:
  - `max_thread_num` = `100`
  - `thread_pool_attr` = `'100,2,(cpubind:0-3)'`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| B2-RC-03 | RC | 客户端未读取结果致发送缓冲区满 | root_cause |
| OB-005 | OB | 语句长时间running无进展 | intermediate |
| OB-015 | OB | 活跃线程数达到配置上限 | intermediate |
| OB-014 | OB | 线程池队列积压 | surface |

### 因果边

- **B2-RC-03** → **OB-005**: 客户端应用在处理大结果集时，未及时调用 fetch 或关闭游标，导致数据库服务端进程（backend）需要将查询结果缓存在发送缓冲区中。当发送缓冲区满后，服务端进程会阻塞在向客户端发送数据的系统调用上，等待客户端读取数据以腾出缓冲区空间，从数据库视角看，该查询语句状态持续为‘running’但无实际进展。
- **OB-005** → **OB-015**: 多个会话因客户端未读取结果而长时间处于‘active’状态，持续占用数据库工作线程（backend process）。由于线程池配置了最大工作线程数（max_thread_num），这些被阻塞的线程无法释放，导致活跃线程数逐渐达到配置上限。
- **OB-015** → **OB-014**: 当所有工作线程都被因发送缓冲区满而阻塞的会话占用后，新的客户端连接请求无法立即分配到工作线程进行处理，只能进入线程池的等待队列中排队，从而形成线程池队列积压。

## 诊断过程

### 告警触发 [T+0m]

监控系统告警显示，数据库主节点连接池队列积压，大量应用连接请求超时或被拒绝。通过 gsql 连接数据库执行简单查询也出现明显延迟。

**观察到的现象**: OB-014

### 排查过程 [T+5m]

登录数据库主节点，首先检查当前活跃会话和线程池状态。

**观察到的现象**: OB-015, OB-005

**执行的命令**:

```sql
gsql -d postgres -c "SELECT count(*), state FROM pg_stat_activity WHERE pid <> pg_backend_pid() GROUP BY state;"
```

```sql
gsql -d postgres -c "SELECT * FROM dbe_perf.thread_wait_status WHERE node_name = 'dn_6001_6002';"
```

```sql
gsql -d postgres -c "SELECT waiting_reason, count(*) FROM dbe_perf.wait_events WHERE node_name = 'dn_6001_6002' GROUP BY waiting_reason ORDER BY count DESC;"
```

**关键发现**: 发现大量会话（超过90个）状态为‘active’，但等待事件为‘ClientWrite’。线程池状态显示活跃线程数已达配置上限100，且有数十个连接在队列中等待。初步怀疑是慢查询或锁竞争导致线程被长时间占用。

**考虑的假设**: B2-RC-01, B2-RC-02
**排除的假设**: B2-RC-01：检查 pg_locks 和 pg_stat_activity 的 wait_event_type/wait_event 字段，未发现大量会话等待‘Lock’或‘transactionid’等锁事件。, B2-RC-02：检查操作系统 iostat 和数据库 dbe_perf.session_iostat 视图，磁盘 I/O 使用率和 await 时间均在正常范围内，排除存储 I/O 排队问题。

### 根因确认 [T+15m]

进一步分析处于‘active’状态的会话正在执行的SQL。发现多个会话执行的是同一个报表查询，该查询会返回数百万行结果。检查网络监控，发现这些会话对应的应用服务器与数据库之间的网络出流量极低，与预期的大结果集传输不符。

**确认根因**: B2-RC-03
**证据**: 1. 通过 `SELECT pg_catalog.pg_stat_get_backend_pid(sessid), pg_catalog.pg_stat_get_backend_activity(sessid) FROM dbe_perf.session_stat WHERE state='active' AND wait_event='ClientWrite';` 确认多个阻塞会话执行相同的大结果集查询。
2. 在数据库服务器端使用 `ss -tnp | grep ESTAB | grep <应用服务器IP>:<数据库端口>` 观察TCP发送队列，发现对应连接的发送队列（Send-Q）持续积压且增长缓慢，表明客户端读取速度极慢。
3. 与应用团队确认，该报表应用在查询发起后，因逻辑问题未及时循环 fetch 结果集，导致数据库端发送缓冲区满，backend进程阻塞在写网络套接字上。

### 修复措施

修复客户端应用逻辑并重启受影响的数据库连接。

**修复操作**:

- 1. 紧急联系应用团队，定位并修复报表模块中未及时消费结果集的代码缺陷。
- 2. 对于当前已阻塞的数据库会话，在评估业务影响后，使用 `SELECT pg_terminate_backend(pid) FROM pg_stat_activity WHERE wait_event='ClientWrite' AND application_name='ReportApp';` 终止部分会话以释放线程池资源。
- 3. 建议应用侧为类似查询增加 `statement_timeout` 或使用游标分页（`FETCH ... LIMIT`）方式处理大结果集。
- 4. 监控修复后应用连接的行为，确认线程池队列积压告警消除。
