# 应用未消费查询结果导致服务端进程阻塞，引发查询响应时间飙升

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `B2-RC-03_EP-QRY_L1` |
| 生成模式 | direct |
| 根因 | B2-RC-03 — 客户端未读取结果致发送缓冲区满 |
| 表象入口 | OB-004 — 查询响应时间异常升高 |
| 入口组 | EP-QRY |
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
  - `max_connections` = `1000`
  - `shared_buffers` = `16GB`
  - `work_mem` = `64MB`
  - `statement_timeout` = `0`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| B2-RC-03 | RC | 客户端未读取结果致发送缓冲区满 | root_cause |
| OB-005 | OB | 语句长时间running无进展 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | surface |

### 因果边

- **B2-RC-03** → **OB-005**: 应用客户端在发起查询后，未及时读取或丢弃查询结果，导致数据库服务端进程的发送缓冲区（TCP send buffer）被填满。由于TCP流控，服务端进程在等待客户端读取数据以腾出发送缓冲区空间，因此查询状态持续显示为‘running’，但实际执行已结束，进程处于I/O等待状态。
- **OB-005** → **OB-004**: 大量查询因发送缓冲区满而长时间处于‘running’状态，阻塞了服务端线程/进程资源。当新的查询请求到达时，可能因线程池资源被占用而排队，或需要等待网络I/O超时，最终导致从应用视角观察到的查询响应时间（从发起请求到收到首条结果）异常升高甚至超时。

## 诊断过程

### 告警触发 [T+0m]

DBA收到应用团队告警，多个业务模块的数据库查询响应时间从平时的毫秒级飙升至数十秒，部分查询触发应用侧超时（30秒）。监控大盘显示数据库主节点（Primary）的QPS（每秒查询量）无明显变化，但平均查询响应时间（P99）曲线异常陡增。

**观察到的现象**: OB-004

### 排查过程 [T+5m]

DBA首先登录主节点，使用gsql连接数据库，检查当前活动会话和锁等待情况，以排除常见的锁竞争或慢查询问题。

**观察到的现象**: OB-005, OB-018

**执行的命令**:

```sql
gsql -d postgres -p 5432 -c "SELECT pid, usename, application_name, state, query, now() - xact_start AS xact_duration, now() - query_start AS query_duration FROM pg_stat_activity WHERE state != 'idle' ORDER BY query_duration DESC LIMIT 20;"
```

```sql
gsql -d postgres -p 5432 -c "SELECT locktype, relation::regclass, mode, granted, pid, now() - xact_start AS hold_duration FROM pg_locks l JOIN pg_stat_activity a ON l.pid = a.pid WHERE NOT granted OR a.state = 'active' ORDER BY hold_duration DESC;"
```

**关键发现**: 发现大量会话状态为‘active’，但query_duration（查询已运行时间）非常长（超过100秒）。这些会话的查询语句本身并不复杂（如简单SELECT）。同时，未发现明显的锁等待链（granted均为true）。这排除了B2-RC-01（等待行锁）和B3-RC-01（长事务持锁）的可能性。

**考虑的假设**: B2-RC-01, B3-RC-01, B2-RC-02
**排除的假设**: B2-RC-01，B3-RC-01：pg_locks视图未显示未授予的锁或长事务持有排他锁。, B2-RC-02：检查操作系统iostat，磁盘await和utilization均在正常范围，排除存储I/O排队。

### 根因确认 [T+15m]

DBA进一步检查这些长时间‘active’会话的详细状态和网络层面信息。通过查询更详细的会话状态并结合操作系统网络连接信息，定位问题根源。

**确认根因**: B2-RC-03
**证据**: 1. 使用`netstat -anp | grep <pid>`检查其中一个长时间‘active’的数据库进程PID，发现其对应的TCP连接状态为ESTABLISHED，但发送队列（Send-Q）积压了数MB的数据，而接收队列（Recv-Q）为0。这表明服务端有数据要发送给客户端，但客户端没有接收。
2. 查询`dbe_perf.session_stat`视图（或使用`pg_stat_get_activity`函数扩展信息），确认这些会话的`wait_event`类型为‘ClientWrite’或类似的网络发送等待事件（具体名称可能因版本而异，但原理一致）。
3. 与应用团队核实，确认有部分后台作业在发起大数据量查询后，因逻辑缺陷，在获取结果集指针后未及时遍历读取全部数据，导致连接和结果集悬挂。

### 修复措施

修复措施分为紧急恢复和长期根治。

**修复操作**:

- 紧急操作：与业务方确认后，使用`SELECT pg_terminate_backend(pid)`终止部分确认已异常的应用会话，快速释放数据库端资源。
- 配置优化：临时调整`tcp_keepalives_idle`和`tcp_keepalives_interval`参数，并设置`statement_timeout`，防止单一查询无限期占用资源。
- 应用修复：推动应用团队修复有缺陷的代码逻辑，确保查询后必须完整消费结果集或主动取消查询，并为数据库连接配置合理的socket读取超时。
