# 存储过程死循环导致线程池耗尽与查询积压

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `B2-RC-04_EP-THR_L3` |
| 生成模式 | direct |
| 根因 | B2-RC-04 — 函数/存储过程内部死循环 |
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
  - `max_thread_num` = `500`
  - `thread_pool_waiter` = `100`
  - `session_timeout` = `10min`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| B2-RC-04 | RC | 函数/存储过程内部死循环 | root_cause |
| OB-005 | OB | 语句长时间running无进展 | intermediate |
| OB-015 | OB | 活跃线程数达到配置上限 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | intermediate |
| OB-018 | OB | pg_stat_activity显示大量active查询 | intermediate |
| OB-014 | OB | 线程池队列积压 | surface |

### 因果边

- **B2-RC-04** → **OB-005**: 应用程序调用了一个包含逻辑错误的存储过程，该过程内部存在死循环，导致执行该过程的会话永远无法完成，在数据库层面表现为查询长时间处于‘active’运行状态且无任何进展。
- **OB-005** → **OB-015**: 多个并发会话同时调用该有问题的存储过程，每个会话都会占用一个工作线程。由于这些会话永不结束，它们占用的线程也永不释放，最终导致活跃工作线程数达到线程池配置的最大值（max_thread_num）。
- **OB-015** → **OB-018**: 活跃线程数达到上限后，新的连接请求无法立即获得工作线程来处理。这些新请求的连接会先被接受，其查询会进入‘active’状态，但实际在等待线程分配，导致pg_stat_activity中积压大量显示为‘active’但实际未执行的查询。
- **OB-018** → **OB-004**: 大量查询在队列中等待可用线程，导致这些查询的端到端响应时间（包括排队时间）急剧增加。即使获得线程的查询，也可能因为系统资源紧张（CPU调度）而执行变慢。
- **OB-004** → **OB-014**: 查询响应时间恶化导致应用端连接持有时间变长，进一步加剧了线程资源的紧张。当等待队列（thread_pool_waiter）长度持续增长并超过监控阈值时，触发线程池队列积压告警，这是DBA最先观察到的表象。

## 误导假设

### 假设 1: B2-RC-01 — 等待行锁被其他事务阻塞

- 支持该假设的 OB: OB-005, OB-010
- 排除证据: DBA通过gsql连接数据库后，查询dbe_perf.wait_events视图，发现大量等待事件并非‘row lock’。同时，执行`SELECT pg_blocking_pids(pid) FROM pg_stat_activity WHERE state='active' AND wait_event_type IS NOT NULL;`查询，未发现明显的锁等待链。检查pg_locks视图，也未发现大量事务持有冲突的行锁。这排除了锁阻塞导致语句Hang的假设。

## 诊断过程

### 告警触发 [T+0m]

监控平台触发告警：数据库线程池等待队列长度超过阈值（100），大量应用连接请求被排队，部分前端应用报错“连接被拒”或“查询超时”。

**观察到的现象**: OB-014

### 排查过程 [T+5m]

DBA登录主库，首先检查系统负载和连接状态。使用gsql执行命令查看当前活动会话和线程池状态。

**观察到的现象**: OB-018, OB-005, OB-015

**执行的命令**:

```sql
gsql -d postgres -c "SELECT count(*), state FROM pg_stat_activity WHERE pid <> pg_backend_pid() GROUP BY state;"
```

```sql
gsql -d postgres -c "SELECT * FROM dbe_perf.threadpool_status;"
```

```sql
gsql -d postgres -c "SELECT current_timestamp - xact_start AS xact_duration, current_timestamp - query_start AS query_duration, query, pid FROM pg_stat_activity WHERE state = 'active' ORDER BY query_duration DESC LIMIT 10;"
```

**关键发现**: 发现pg_stat_activity中有超过450个会话状态为‘active’，且其中数十个会话的query_duration已超过8分钟，远高于正常业务查询时间。线程池状态显示活跃线程数（thread_busy_num）为500（已达max_thread_num上限），等待队列（thread_waiter_num）为85。大量长时间运行的查询都在执行同一个存储过程 `proc_calculate_bonus()`。

**考虑的假设**: B2-RC-01, B2-RC-04
**排除的假设**: B2-RC-01 (通过检查锁等待事件和锁链关系，未发现行锁阻塞证据)

### 根因确认 [T+20m]

聚焦于长时间运行的存储过程 `proc_calculate_bonus`。为了确认其内部状态，DBA尝试分析其执行逻辑，并检查是否有进程卡在系统调用。

**确认根因**: B2-RC-04
**证据**: 1. 联系研发获取该存储过程源码，发现其中一段循环逻辑的退出条件存在边界错误，在特定输入参数下会变成无限循环。
2. 在操作系统层面，对其中一个执行该过程的PID使用 `strace -p <pid>` 命令，观察到进程在频繁进行用户态计算（大量 `gettimeofday` 和内存操作），并未阻塞在I/O或锁相关的系统调用上，符合死循环特征。
3. 通过 `gsql -d postgres -c \"SELECT pg_terminate_backend(pid) FROM pg_stat_activity WHERE query LIKE '%proc_calculate_bonus%' AND state='active' AND query_duration > interval '5 minutes';\"` 终止部分相关会话后，线程池等待队列迅速下降，系统恢复，反向验证了该存储过程是问题源头。

### 修复措施

修复存储过程逻辑错误，并采取临时措施恢复服务。

**修复操作**:

- 紧急联系应用负责人，停止调用有问题的存储过程 `proc_calculate_bonus`。
- 在数据库层面，批量终止所有正在执行该问题存储过程的会话：`SELECT pg_terminate_backend(pid) FROM pg_stat_activity WHERE query LIKE '%proc_calculate_bonus%' AND state='active';`。
- 线程池资源立即释放，排队连接得到处理，告警消除。
- 将修复后的存储过程代码提交给DBA审核，并在业务低峰期进行部署更新。
- 建议在存储过程中增加执行超时控制，或使用 `statement_timeout` 会话参数为特定复杂操作设置超时。
