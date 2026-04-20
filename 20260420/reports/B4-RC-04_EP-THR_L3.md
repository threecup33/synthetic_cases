# 应用连接池激增致线程池队列积压故障

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `B4-RC-04_EP-THR_L3` |
| 生成模式 | direct |
| 根因 | B4-RC-04 — 连接数超过线程池容量 |
| 表象入口 | OB-014 — 线程池队列积压 |
| 入口组 | EP-THR |
| 复杂度等级 | L2 (score=7) |
| 链路深度 | 4 |
| 涉及 OB 数 | 5 |
| 误导假设数 | 1 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 分布式
- 节点数: 6
- 数据库版本: GaussDB 6.0
- 关键配置:
  - `thread_pool_attr` = `'200, 1000'`
  - `max_connections` = `5000`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| B4-RC-04 | RC | 连接数超过线程池容量 | root_cause |
| OB-015 | OB | 活跃线程数达到配置上限 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | intermediate |
| OB-005 | OB | 语句长时间running无进展 | intermediate |
| OB-010 | OB | 锁等待出现 | intermediate |
| OB-014 | OB | 线程池队列积压 | surface |

### 因果边

- **B4-RC-04** → **OB-015**: 应用端连接池配置不当，并发连接请求数（例如500）远超过数据库线程池最大线程数（例如200），导致所有可用线程被立即占用，活跃线程数达到配置上限。
- **OB-015** → **OB-004**: 活跃线程数达到上限后，新到达的查询请求无法立即获得执行线程，需要在队列中等待，导致查询的整体响应时间（包含等待时间）显著升高。
- **OB-004** → **OB-005**: 由于大量查询在队列中等待，从应用视角看，这些查询状态为‘running’但长时间没有返回结果，表现为语句长时间running无进展。
- **OB-005** → **OB-010**: 长时间运行的查询（包括在队列中等待的查询）可能持有锁（如行锁、表锁），后续获得执行机会的查询如果访问相同资源，会因等待这些锁而阻塞，导致锁等待出现。
- **OB-010** → **OB-014**: 锁等待进一步延长了查询的执行时间，导致线程被占用的周期变长，新请求在队列中的等待时间也随之增加，队列长度持续累积，形成线程池队列积压的直观表象。

## 误导假设

### 假设 1: B4-RC-01 — 线程池大小配置不足

- 支持该假设的 OB: OB-014, OB-015
- 排除证据: 通过查询系统视图 `pg_catalog.pg_settings` 确认 `thread_pool_attr` 配置为 `'200, 1000'`（最大线程数200，队列长度1000），此配置对于当前业务负载的预期并发（约150）是充足的。同时，检查历史监控，在故障发生前，活跃线程数长期在120-150之间波动，从未达到200上限，排除了静态配置不足的可能性。

## 诊断过程

### 告警触发 [T+0m]

监控平台触发告警，显示业务应用大量数据库查询超时。登录到其中一个Coordinator节点（CN），使用 `gsql` 连接后查询 `dbe_perf.session_stat` 和 `dbe_perf.thread_wait_status`，发现大量会话状态为‘active’但执行时间极短，同时 `thread_pool_status` 视图显示等待队列长度持续超过500且有增长趋势。

**观察到的现象**: OB-014

### 排查过程 [T+5m]

首先怀疑是线程池配置过小。检查配置并回顾历史负载。
1. 检查线程池配置：`gsql -c "SELECT name, setting FROM pg_catalog.pg_settings WHERE name LIKE 'thread_pool%';"`
2. 查询当前和历史活跃线程数：`gsql -c "SELECT count(*) FROM dbe_perf.thread_wait_status WHERE tid is not NULL;"` 并结合监控历史图表。
发现配置充足，历史负载未触顶，初步排除配置问题（B4-RC-01）。
接着排查当前运行状态：
3. 查询 `dbe_perf.session_stat` 视图，统计不同状态会话数，发现‘active’状态会话数接近 `max_connections`，远超线程池容量。
4. 使用 `top` 和 `gsql -c "SELECT * FROM dbe_perf.session_cpu_statistics ORDER BY cpu_time DESC LIMIT 10;"` 观察，CPU使用率并未异常满载，排除了CPU瓶颈导致处理慢的假设。
5. 查询 `dbe_perf.wait_events`，观察到大量 `lwlock:ThreadPoolWorkerListLock` 和 `Lock` 类型的等待事件。

**观察到的现象**: OB-015, OB-004, OB-005, OB-010

**执行的命令**:

```sql
gsql -c "SELECT name, setting FROM pg_catalog.pg_settings WHERE name LIKE 'thread_pool%';"
```

```sql
gsql -c "SELECT count(*) FROM dbe_perf.thread_wait_status WHERE tid is not NULL;"
```

```sql
gsql -c "SELECT count(*), state FROM dbe_perf.session_stat GROUP BY state;"
```

```sql
gsql -c "SELECT * FROM dbe_perf.session_cpu_statistics ORDER BY cpu_time DESC LIMIT 10;"
```

```sql
gsql -c "SELECT wait_event, count(*) FROM dbe_perf.wait_events GROUP BY wait_event ORDER BY count DESC LIMIT 5;"
```

**关键发现**: 1. `thread_pool_attr` 配置为 '200, 1000'。2. 当前活跃线程数已达200（上限）。3. 数据库总连接数（active+idle）高达480。4. CPU使用率正常（~60%）。5. 主要等待事件为线程池锁和行锁。

**考虑的假设**: B4-RC-01, B1-RC-10, B2-RC-01
**排除的假设**: B4-RC-01 (配置检查与历史负载证明配置充足), B1-RC-10 (资源争抢是结果而非原因，需找源头), B2-RC-01 (锁等待是现象，需追溯锁等待的成因)

### 根因确认 [T+20m]

聚焦于连接数异常激增。与应用团队紧急沟通，得知半小时前某应用服务进行了重启部署，新的连接池配置被错误应用，将每个实例的最大连接数从50调整为250，导致总连接请求峰值超过线程池容量。
通过分析 `pg_catalog.pg_stat_activity` 中 `application_name` 和 `backend_start` 时间分布，确认故障时间点后新增了大量来自该应用的连接。

**确认根因**: B4-RC-04
**证据**: 1. 故障时间点与应用重启时间完全吻合。2. `pg_catalog.pg_stat_activity` 查询显示，来自问题应用 `application_name='ProblematicApp'` 的连接数从正常的约100个激增至450个。3. 计算 `(问题应用连接数) > (thread_pool_attr 最大线程数)`，证明连接数超过了线程池容量。

### 修复措施

1. 立即联系应用团队回滚错误的连接池配置，并重启应用服务，将连接数降至正常水平。
2. 临时在数据库端，使用 `pg_catalog.pg_terminate_backend()` 谨慎清理部分空闲（`state='idle'`）且来自问题应用的会话，快速缓解队列压力。
3. 事后推动建立数据库连接数审批与监控机制，对应用连接池配置进行管控，并设置 `pg_catalog.pg_stat_activity` 中连接数的告警阈值。

**修复操作**:

- 协调应用团队回滚配置并重启服务。
- 执行 `SELECT pg_terminate_backend(pid) FROM pg_catalog.pg_stat_activity WHERE application_name='ProblematicApp' AND state='idle' AND pid <> pg_backend_pid() LIMIT 100;`
- 建立应用连接池配置上线前向DBA报备流程。
