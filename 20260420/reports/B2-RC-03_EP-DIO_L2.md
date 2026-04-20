# 客户端未消费结果集导致数据库I/O等待飙升

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `B2-RC-03_EP-DIO_L2` |
| 生成模式 | direct |
| 根因 | B2-RC-03 — 客户端未读取结果致发送缓冲区满 |
| 表象入口 | OB-028 — 磁盘I/O等待率高（await持续高） |
| 入口组 | EP-DIO |
| 复杂度等级 | L2 (score=4) |
| 链路深度 | 3 |
| 涉及 OB 数 | 3 |
| 误导假设数 | 0 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 主备
- 节点数: 2
- 数据库版本: openGauss 5.0.0
- 关键配置:
  - `max_connections` = `1000`
  - `shared_buffers` = `32GB`
  - `work_mem` = `64MB`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| B2-RC-03 | RC | 客户端未读取结果致发送缓冲区满 | root_cause |
| OB-005 | OB | 语句长时间running无进展 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | intermediate |
| OB-028 | OB | 磁盘I/O等待率高（await持续高） | surface |

### 因果边

- **B2-RC-03** → **OB-005**: 客户端应用在发起查询后，未及时通过fetch操作读取结果集，导致数据库服务端进程（backend）的发送缓冲区（TCP send buffer）被占满。由于TCP流控，服务端进程无法继续发送数据，因此该查询语句在数据库层面显示为长时间处于‘running’状态，无法完成。
- **OB-005** → **OB-004**: 大量处于‘running’状态的查询进程长期占用数据库连接和线程池资源，阻塞了后续新查询的执行。同时，这些被阻塞的进程持有的锁（如AccessShareLock）也可能影响其他事务，导致整体系统查询响应时间显著升高。
- **OB-004** → **OB-028**: 查询响应时间升高，导致应用端事务整体处理时间变长，事务持有锁的时间也随之延长。这加剧了行锁、页锁等锁竞争。被阻塞的写事务（UPDATE/DELETE）需要等待锁释放，其产生的WAL日志无法及时刷盘，同时checkpoint、autovacuum等后台进程的I/O请求也因锁竞争而排队。最终，大量并发的、被阻塞的I/O请求堆积在存储层，导致磁盘I/O等待时间（await）持续处于高位。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发告警，显示数据库主节点磁盘I/O等待时间（await）持续超过100ms，远超基线（<10ms）。同时，业务侧反馈多个关键查询页面加载超时。

**观察到的现象**: OB-028

### 排查过程 [T+5m]

DBA登录主节点，首先检查数据库活跃会话和锁信息，以排除常见的锁竞争或慢查询问题。

**观察到的现象**: OB-005, OB-004

**执行的命令**:

```sql
gsql -d postgres -c "SELECT pid, state, query, wait_event_type, wait_event FROM dbe_perf.session_stat_activity WHERE state != 'idle' ORDER BY query_start;"
```

```sql
gsql -d postgres -c "SELECT locktype, relation::regclass, mode, granted, pid FROM pg_locks l JOIN dbe_perf.session_stat_activity a ON l.pid = a.pid WHERE a.state != 'idle' ORDER BY a.query_start;"
```

```sql
iostat -x 1 5
```

**关键发现**: iostat确认await指标持续高位。pg_stat_activity显示有数十个查询状态为‘active’，但执行时间已超过10分钟，查询内容为几个固定的报表类SELECT语句。锁查询显示这些长时间运行的查询大多持有AccessShareLock，但未发现严重的排他锁等待链。

**考虑的假设**: B2-RC-01, B2-RC-02
**排除的假设**: B2-RC-01：未在pg_locks中发现典型的行锁（tuple）等待链，且长时间运行的查询多为只读SELECT，排除行锁阻塞。, B2-RC-02：检查了系统级监控，发现磁盘util并未达到100%，且当时并无备份、大量数据导入等已知高I/O任务，排除存储被外部任务挤占。

### 根因确认 [T+20m]

进一步分析长时间‘active’的查询。通过检查网络状态和进程详细状态，发现这些后端进程的TCP发送缓冲区异常。

**确认根因**: B2-RC-03
**证据**: 1. 使用ss命令检查这些长时间运行查询对应后端进程的网络连接状态：`ss -tnp | grep <pid>`，发现其TCP Send-Q（待发送队列）积压了数MB的数据，而Recv-Q为0。
2. 在应用服务器侧，使用netstat检查与数据库连接的对应套接字，发现其Recv-Q（待接收队列）同样积压了大量数据，与应用日志核对，确认该应用模块在处理大数据量报表时，存在未及时调用fetchall()或循环fetch()的代码缺陷，导致结果集滞留在网络缓冲区。
3. 在数据库端，尝试向其中一个被卡住的后端进程发送SIGINT（Ctrl+C）取消查询，命令立即成功，且该连接释放，这证实了服务端进程本身并未在CPU或I/O上忙碌，而是在等待网络发送。

### 修复措施

修复客户端应用代码，确保查询后及时消费结果集，并设置合理的语句超时和网络超时。临时重启有问题的应用实例以释放被阻塞的数据库连接。

**修复操作**:

- 联系应用团队，定位并修复未消费结果集的代码模块。增加查询超时（statement_timeout）和结果集获取超时逻辑。
- 在数据库端，使用`SELECT pg_terminate_backend(pid) FROM dbe_perf.session_stat_activity WHERE state = 'active' AND query_start < now() - interval '10 min';` 强制终止已卡住的查询，释放资源。
- 观察磁盘I/O await指标，在终止卡住查询后的几分钟内逐渐恢复正常。
