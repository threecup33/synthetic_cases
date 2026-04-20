# 客户端未读取结果导致发送缓冲区满，引发磁盘I/O等待率异常升高

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `B2-RC-03_EP-DIO_L1` |
| 生成模式 | direct |
| 根因 | B2-RC-03 — 客户端未读取结果致发送缓冲区满 |
| 表象入口 | OB-028 — 磁盘I/O等待率高（await持续高） |
| 入口组 | EP-DIO |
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
  - `shared_buffers` = `32GB`
  - `work_mem` = `64MB`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| B2-RC-03 | RC | 客户端未读取结果致发送缓冲区满 | root_cause |
| OB-005 | OB | 语句长时间running无进展 | intermediate |
| OB-028 | OB | 磁盘I/O等待率高（await持续高） | surface |

### 因果边

- **B2-RC-03** → **OB-005**: 客户端应用在处理完业务逻辑后，未及时调用 `fetch` 或 `close` 读取查询结果，导致数据库服务端进程（backend）的发送缓冲区（TCP send buffer）被占满。由于TCP流控，服务端无法继续发送数据，该后端进程被阻塞在 `write` 系统调用上，查询状态持续显示为 `active` 且无进展。
- **OB-005** → **OB-028**: 大量后端进程因发送缓冲区满而被阻塞在 `write` 系统调用上，这些进程处于 `D`（不可中断睡眠）状态，持续等待内核I/O子系统完成网络数据包发送。内核I/O调度器处理这些阻塞的写请求，导致磁盘I/O队列深度增加，`iostat` 工具显示的 `await`（平均I/O等待时间）指标持续升高。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发告警，显示数据库主节点磁盘I/O等待时间（await）持续超过100ms，远高于平时的5ms。同时，业务侧反馈部分查询响应变慢。

**观察到的现象**: OB-028

### 排查过程 [T+5m]

DBA登录主节点，首先检查系统负载和I/O状态，排除了存储硬件和系统级问题。随后检查数据库内部活动。

**观察到的现象**: OB-005, OB-028

**执行的命令**:

```sql
iostat -x 1
```

```sql
top -c
```

```sql
gsql -p 26000 -d postgres -c "SELECT pid, query, state, wait_event, wait_event_type FROM dbe_perf.session_stat WHERE state = 'active' ORDER BY query_start;"
```

```sql
gsql -p 26000 -d postgres -c "SELECT count(*), state FROM dbe_perf.session_stat GROUP BY state;"
```

**关键发现**: `iostat` 确认 `await` 指标异常高。`top` 显示大量 `gaussdb` 进程处于 `D` 状态。数据库内部查询发现，`dbe_perf.session_stat` 视图中有数十个查询状态为 `active`，但 `wait_event` 为空或显示 `ClientWrite`，且这些查询已运行数分钟，远超其正常执行时间（秒级）。活跃会话数接近 `max_connections` 配置上限。

**考虑的假设**: B2-RC-01, B2-RC-02, C4-RC-01
**排除的假设**: B2-RC-01：检查 `pg_locks` 和 `dbe_perf.wait_events`，未发现大量行锁等待。, B2-RC-02：检查 `pg_stat_activity` 中其他后台进程（如autovacuum, checkpoint）和并发批量任务，未发现异常高I/O的查询。存储性能基线对比正常。, C4-RC-01：检查近期业务变更，无新增高随机读负载的SQL。且 `iostat` 显示 `%util` 未饱和，排除纯粹负载突增。

### 根因确认 [T+20m]

聚焦于大量长时间 `active` 且无进展的查询。通过检查这些查询的客户端连接信息和网络状态，定位根因。

**确认根因**: B2-RC-03
**证据**: 1. 对其中一个长时间 `active` 的进程PID（如12345）执行 `ss -tnp | grep 12345`，发现其对应的TCP连接发送队列（Send-Q）积压了数MB的数据，而接收队列（Recv-Q）为0，表明客户端没有消费数据。
2. 联系应用团队，确认其使用了某个ORM框架，该框架在特定错误处理分支中未正确关闭数据库游标（Cursor），导致连接池中的连接持有未读取的查询结果。
3. 在数据库端，使用 `gsql` 执行 `SELECT pg_cancel_backend(12345);` 终止一个阻塞进程后，观察到其TCP连接状态变为 `CLOSE_WAIT`，并最终释放，同时系统 `D` 状态进程减少一个，`iostat` 的 `await` 有轻微下降。这验证了“客户端未读取结果阻塞服务端写”的因果链。

### 修复措施

修复客户端应用代码，确保在所有执行路径（包括异常路径）中都正确关闭数据库游标和连接。临时缓解数据库压力。

**修复操作**:

- 紧急联系应用团队修复代码缺陷，确保 `fetchall()` 后或发生异常时调用 `close()` 方法。
- 在数据库端，使用脚本批量识别并终止状态为 `active` 但 `wait_event_type` 为 `Client` 且执行时间过长的会话：`SELECT pg_terminate_backend(pid) FROM dbe_perf.session_stat WHERE state = 'active' AND wait_event_type = 'Client' AND now() - query_start > interval '5 min';`
- 观察 `iostat` 的 `await` 指标和系统 `D` 状态进程数逐渐恢复正常。
