# 长事务行锁阻塞引发线程池积压与I/O等待率升高

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `B2-RC-01_EP-DIO_L3` |
| 生成模式 | direct |
| 根因 | B2-RC-01 — 等待行锁被其他事务阻塞 |
| 表象入口 | OB-028 — 磁盘I/O等待率高（await持续高） |
| 入口组 | EP-DIO |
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
  - `thread_pool_attr` = `'16,2,(nobind)'`
  - `lock_timeout` = `'5min'`
  - `work_mem` = `64MB`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| B2-RC-01 | RC | 等待行锁被其他事务阻塞 | root_cause |
| OB-010 | OB | 锁等待出现 | intermediate |
| OB-005 | OB | 语句长时间running无进展 | intermediate |
| OB-014 | OB | 线程池队列积压 | intermediate |
| OB-018 | OB | pg_stat_activity显示大量active查询 | intermediate |
| OB-028 | OB | 磁盘I/O等待率高（await持续高） | surface |

### 因果边

- **B2-RC-01** → **OB-010**: 一个长事务持有了某关键业务表的行锁（FOR UPDATE），后续大量并发更新该表的DML事务因等待该行锁而被阻塞，在pg_locks中形成等待链。
- **OB-010** → **OB-005**: 被阻塞的DML事务状态为‘active’，但执行时间（query_start）远早于当前时间，在pg_stat_activity中表现为长时间运行但无进展。
- **OB-005** → **OB-014**: 大量被阻塞的会话长时间占用数据库工作线程（backend），导致线程池中可用的工作线程被耗尽，新的连接请求进入队列等待，线程池监控显示队列积压。
- **OB-014** → **OB-018**: 由于线程池队列积压，大量客户端连接成功建立但SQL请求无法立即获得工作线程执行，在pg_stat_activity中表现为大量状态为‘active’但实际是排队等待线程的查询，活跃会话数异常高。
- **OB-018** → **OB-028**: 大量处于‘active’状态的会话（包括被阻塞的和排队的）持续持有数据库连接并可能执行一些轻量级操作（如心跳查询），这些连接本身以及数据库为管理它们而产生的后台活动（如WAL写入、检查点）持续产生磁盘I/O请求。当I/O子系统并发请求数超过其处理能力时，平均等待时间（await）持续升高。

## 误导假设

### 假设 1: B2-RC-02 — 存储子系统被并发任务挤占致I/O排队

- 支持该假设的 OB: OB-028
- 排除证据: 使用 `iostat -x 1` 观察磁盘设备，发现 `%util` 并未持续接近100%，且 `avgqu-sz`（平均队列长度）不高。同时，检查后台进程 `gs_basebackup`、`gs_dump` 等均未运行。使用 `SELECT * FROM dbe_perf.session_stat_activity WHERE application_name LIKE '%gs_%'` 也未发现大量并发备份或导出任务。这表明高 `await` 并非由存储层本身的并发负载导致，而是数据库内部行为引发的I/O模式问题。

## 诊断过程

### 告警触发 [T+0m]

监控平台触发告警，显示数据库主节点所在服务器的磁盘I/O等待时间（await）持续超过50ms（阈值20ms），且已持续10分钟。同时伴随数据库连接数缓慢上升告警。

**观察到的现象**: OB-028

### 排查过程 [T+5m]

DBA登录主节点服务器和数据库，首先排除存储层自身问题，然后检查数据库内部状态。

**观察到的现象**: OB-018, OB-014

**执行的命令**:

```sql
iostat -x 1
```

```sql
gsql -d postgres -c "SELECT count(*), state FROM pg_stat_activity GROUP BY state;"
```

```sql
gsql -d postgres -c "SELECT * FROM dbe_perf.thread_wait_status WHERE wait_status NOT LIKE '%Idle%' LIMIT 20;"
```

**关键发现**: iostat显示 `await` 高但 `%util` 仅60%，`avgqu-sz`为3。数据库内发现大量（>150）状态为‘active’的会话，远超平时水平。thread_wait_status显示部分会话在等待‘LWLock’或‘transaction lock’。

**考虑的假设**: B2-RC-02, B2-RC-01
**排除的假设**: B2-RC-02：证据见red_herrings部分。

### 根因确认 [T+15m]

聚焦于锁等待分析，定位阻塞源头。

**确认根因**: B2-RC-01
**证据**: 执行锁等待分析查询：`SELECT w.query AS waiting_query, w.pid AS waiting_pid, b.query AS blocking_query, b.pid AS blocking_pid, b.xact_start AS blocking_start FROM pg_locks l1 JOIN pg_stat_activity w ON l1.pid = w.pid JOIN pg_locks l2 ON (l1.database, l1.relation, l1.transactionid) IS NOT DISTINCT FROM (l2.database, l2.relation, l2.transactionid) AND l1.pid <> l2.pid AND l1.granted AND NOT l2.granted JOIN pg_stat_activity b ON l2.pid = b.pid LIMIT 5;` 发现一个pid为`8848`的事务，在2小时前开始，执行了一条`SELECT * FROM orders WHERE order_id=100 FOR UPDATE;` 但一直未提交。大量其他更新`orders`表的DML（如`UPDATE orders SET status='shipped' WHERE order_id=100`）都在等待这个行锁。`pg_stat_activity`中该阻塞事务状态为`idle in transaction`。

### 修复措施

终止阻塞源头事务，恢复系统。

**修复操作**:

- 1. 尝试联系应用所有者确认事务`8848`可被终止。
- 2. 使用 `SELECT pg_terminate_backend(8848);` 终止阻塞事务。
- 3. 观察监控，`await`指标在1分钟内回落至正常水平，活跃会话数下降。
- 4. 后续建议：审查应用代码，确保事务及时提交；考虑设置`idle_in_transaction_session_timeout`参数。
