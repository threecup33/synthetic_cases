# 长事务阻塞线程池导致应用连接排队告警

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `A6-RC-02_EP-THR_L1` |
| 生成模式 | direct |
| 根因 | A6-RC-02 — 长事务未提交持续占用资源 |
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
  - `thread_pool_attr` = `'16,2, (nobind)'`
  - `max_connections` = `500`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| A6-RC-02 | RC | 长事务未提交持续占用资源 | root_cause |
| OB-015 | OB | 活跃线程数达到配置上限 | intermediate |
| OB-014 | OB | 线程池队列积压 | surface |

### 因果边

- **A6-RC-02** → **OB-015**: 一个或多个长事务（例如，未提交的批量数据导入或分析查询）长时间持有数据库连接和线程池中的工作线程，导致这些线程无法被释放以供新请求使用。
- **OB-015** → **OB-014**: 由于线程池中所有活跃线程均被长事务占用，新的客户端连接请求无法立即获得处理线程，只能进入等待队列，从而形成线程池队列积压。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发告警，显示应用连接数据库时出现大量超时和连接被拒。应用日志显示大量连接请求在等待数据库响应。

**观察到的现象**: OB-014

### 排查过程 [T+5m]

DBA 登录主库，首先检查数据库连接和线程池状态。

**观察到的现象**: OB-015, OB-005

**执行的命令**:

```sql
gsql -d postgres -c "SELECT count(*), state FROM pg_stat_activity WHERE pid <> pg_backend_pid() GROUP BY state;"
```

```sql
gsql -d postgres -c "SELECT * FROM dbe_perf.thread_wait_status WHERE node_name = 'dn_6001' AND thread_name LIKE 'worker%';"
```

```sql
gsql -d postgres -c "SELECT pid, usename, application_name, client_addr, state, query_start, xact_start, query FROM pg_stat_activity WHERE state = 'active' ORDER BY xact_start ASC LIMIT 10;"
```

**关键发现**: 1. `pg_stat_activity` 显示有大量状态为 'active' 的会话。2. `dbe_perf.thread_wait_status` 显示所有 worker 线程状态均为 'running'，且无空闲线程。3. 发现数个会话的 `xact_start` 时间在数小时前，但查询仍在执行中，疑似长事务。

**考虑的假设**: A6-RC-05, A6-RC-02
**排除的假设**: A6-RC-05: 线程池耗尽新请求无法处理。此假设是现象的直接描述，但需要找到线程被耗尽的原因。排查发现线程池配置（16个worker）并未改变，且历史负载正常，因此需要寻找是什么占用了线程。

### 根因确认 [T+15m]

进一步分析长时间运行的会话，确认其具体操作和持续时间。

**确认根因**: A6-RC-02
**证据**: 执行 `SELECT pg_terminate_backend(pid), ...` 终止一个疑似长事务的会话后，立即观察到线程池中出现空闲 worker，队列积压开始缓解。进一步查询 `pg_stat_activity` 历史快照（如有）或与应用团队确认，发现其中一个长时间 'active' 的会话是一个由ETL工具发起的、未设置超时且未提交的大批量历史数据汇总分析查询。该查询已运行超过3小时，持续占用一个工作线程和数据库连接。

### 修复措施

终止阻塞的长事务，并优化相关作业设置预防措施。

**修复操作**:

- 使用 `SELECT pg_terminate_backend(pid);` 终止已确认的、非关键的长事务会话。
- 与应用及ETL团队沟通，为批量分析作业增加合理的 `statement_timeout` 和 `idle_in_transaction_session_timeout` 参数设置。
- 建议在业务低峰期执行此类大型作业，并考虑分批执行。
- 加强监控，对事务持续时间超过阈值的会话进行告警。
