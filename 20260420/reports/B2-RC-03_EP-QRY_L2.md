# 应用未及时读取结果集导致线程池积压与查询响应飙升

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `B2-RC-03_EP-QRY_L2` |
| 生成模式 | direct |
| 根因 | B2-RC-03 — 客户端未读取结果致发送缓冲区满 |
| 表象入口 | OB-004 — 查询响应时间异常升高 |
| 入口组 | EP-QRY |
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
  - `max_thread_num` = `100`
  - `thread_pool_attr` = `'100,2,(cpubindinfo)'`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| B2-RC-03 | RC | 客户端未读取结果致发送缓冲区满 | root_cause |
| OB-005 | OB | 语句长时间running无进展 | intermediate |
| OB-014 | OB | 线程池队列积压 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | surface |

### 因果边

- **B2-RC-03** → **OB-005**: 客户端应用在处理完业务逻辑后，未及时调用 fetch 或 close 方法读取查询结果，导致数据库服务端发送缓冲区（TCP send buffer）被占满。服务端进程因无法向网络发送更多数据而阻塞在 write 系统调用上，从数据库视角看，该查询语句状态持续为 ‘running’，但实际执行计划已完成，只是在等待网络发送。
- **OB-005** → **OB-014**: 多个服务端进程因发送缓冲区满而长时间处于‘active’状态，持续占用线程池中的工作线程。由于线程池大小有限（例如 max_thread_num），这些被阻塞的线程无法释放，导致新的客户端连接请求无法分配到工作线程，只能在队列中等待，形成线程池队列积压。
- **OB-014** → **OB-004**: 新到达的查询请求因线程池队列积压，需要等待较长时间才能被工作线程处理。从客户端感知到的查询响应时间（从发送请求到收到第一条结果）显著增加，表现为整体查询响应时间异常升高。

## 诊断过程

### 告警触发 [T+0m]

DBA收到应用团队告警，多个业务模块的查询接口响应时间（P99）从平时的几十毫秒飙升至数秒，部分请求超时。通过监控大盘，观察到数据库主节点的平均查询响应时间曲线出现尖峰。

**观察到的现象**: OB-004

### 排查过程 [T+5m]

DBA首先登录主节点，使用gsql连接数据库，检查当前活动会话和资源使用情况。

**观察到的现象**: OB-005, OB-014

**执行的命令**:

```sql
gsql -d postgres -p 5432 -c "SELECT pid, application_name, state, query, wait_event_type, wait_event FROM dbe_perf.session_stat WHERE state = 'active' ORDER BY query_start LIMIT 20;"
```

```sql
gsql -d postgres -p 5432 -c "SELECT count(*) as active_count FROM dbe_perf.session_stat WHERE state = 'active';"
```

```sql
gsql -d postgres -p 5432 -c "SELECT count(*) as waiting_count FROM dbe_perf.session_stat WHERE state = 'active' AND wait_event_type = 'Client';"
```

```sql
gsql -d postgres -p 5432 -c "SELECT * FROM dbe_perf.thread_wait_status WHERE thread_name LIKE '%worker%' AND status = 'wait';"
```

```sql
gsql -d postgres -p 5432 -c "SHOW thread_pool_attr;"
```

**关键发现**: 1. 发现大量会话状态为‘active’，但 wait_event_type 为 ‘Client’，wait_event 为 ‘ClientWrite’，且执行时间（now()-query_start）很长。
2. 这些会话的查询语句本身并不复杂（如简单SELECT）。
3. 线程池状态显示，几乎所有工作线程（worker）都处于‘wait’状态，且线程池队列中有积压的请求。
4. 活跃会话数接近线程池配置上限（max_thread_num）。

**考虑的假设**: B2-RC-01, B2-RC-02, B2-RC-03
**排除的假设**: B2-RC-01：排除。检查pg_locks视图，未发现这些‘active’会话持有或等待行锁（relation锁）。, B2-RC-02：排除。检查OS层iostat和数据库dbe_perf.session_iostat视图，磁盘I/O等待（await）和读写延迟均在正常范围，未发现存储子系统瓶颈。

### 根因确认 [T+15m]

结合‘ClientWrite’等待事件和线程池积压现象，怀疑是客户端问题。DBA联系应用团队，获取其中一个响应慢的应用实例的网络连接信息，并在数据库端进行深入跟踪。

**确认根因**: B2-RC-03
**证据**: 1. 在数据库端使用 `ss -tnp | grep <数据库PID>` 查看其中一个阻塞进程的网络状态，发现其TCP发送缓冲区（Send-Q）持续有大量数据堆积，而接收缓冲区（Recv-Q）为0，说明数据已送达客户端OS但未被应用层读取。
2. 与应用团队共同排查，发现其使用了某个ORM框架的默认配置，在一次事务中执行了多个查询，但在处理完业务逻辑后，未对最后一个结果集调用 `close()` 方法，导致连接池中的该物理连接一直持有未读取的结果集。
3. 该问题在应用发布新版本后集中出现，与故障时间点吻合。数据库端大量会话因同样原因阻塞在发送阶段，吃满线程池，导致新请求排队。

### 修复措施

修复措施分为紧急恢复和长期根治。

**修复操作**:

- 紧急恢复：与应用团队协调，重启有问题的应用实例，强制释放数据库连接，使被占用的数据库工作线程得以释放。
- 长期根治：1. 应用侧修复代码，确保在所有代码路径上正确关闭数据库结果集和连接。2. 数据库侧考虑临时调高 `tcp_keepalives_idle` 和 `tcp_keepalives_interval` 参数，以便更快地检测和清理僵死的TCP连接（需评估对正常连接的影响）。3. 建议应用侧配置合理的查询超时（statement_timeout）和连接池超时。
