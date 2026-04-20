# 线程池配置不足致连接风暴引发集群服务降级

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `A6-RC-05_EP-THR_L3` |
| 生成模式 | direct |
| 根因 | A6-RC-05 — 线程池耗尽新请求无法处理 |
| 表象入口 | OB-014 — 线程池队列积压 |
| 入口组 | EP-THR |
| 复杂度等级 | L3 (score=7) |
| 链路深度 | 4 |
| 涉及 OB 数 | 5 |
| 误导假设数 | 1 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 分布式
- 节点数: 6
- 数据库版本: GaussDB 6.0
- 关键配置:
  - `thread_pool_attr` = `'16,2,(nobind)'`
  - `max_connections` = `5000`
  - `session_timeout` = `10min`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| A6-RC-05 | RC | 线程池耗尽新请求无法处理 | root_cause |
| OB-015 | OB | 活跃线程数达到配置上限 | intermediate |
| OB-005 | OB | 语句长时间running无进展 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | intermediate |
| OB-042 | OB | 客户端连接全部被拒绝 | intermediate |
| OB-014 | OB | 线程池队列积压 | surface |

### 因果边

- **A6-RC-05** → **OB-015**: 线程池大小配置不足，无法容纳突增的并发连接请求，导致所有工作线程被占用。
- **OB-015** → **OB-005**: 所有工作线程被占用后，新提交的查询请求无法立即获得执行线程，在队列中等待，表现为长时间running但无实际进展。
- **OB-005** → **OB-004**: 大量查询在队列中等待，导致端到端的查询响应时间（包括排队时间）显著升高。
- **OB-004** → **OB-042**: 应用端感知到查询超时，触发重连机制，新的连接请求涌入。由于线程池已满，新的连接请求无法被处理，直接被拒绝。
- **OB-042** → **OB-014**: 连接被拒绝后，应用端持续重试，这些重试请求在数据库的线程池队列中持续积压，等待可用的工作线程。

## 误导假设

### 假设 1: A6-RC-02 — 长事务未提交持续占用资源

- 支持该假设的 OB: OB-005, OB-004
- 排除证据: 通过 gsql 连接数据库后，查询 `dbe_perf.session_stat` 和 `pg_stat_activity`，发现大量 `state` 为 `active` 的会话，其 `backend_start` 时间并不久远，且 `xact_start` 时间也较近，未发现持有锁超过数分钟的长事务。同时，查询 `pg_locks` 视图，未发现大量 `AccessExclusiveLock` 或长时间等待的锁。排除了长事务持锁阻塞其他会话的假设。

## 诊断过程

### 告警触发 [T+0m]

监控平台触发告警：多个业务应用报告数据库连接超时，部分查询响应时间（P99）从正常的200ms飙升至30秒以上。同时，集群管理平台显示CN节点（协调节点）的线程池队列长度持续增长。

**观察到的现象**: OB-014, OB-004

### 排查过程 [T+5m]

DBA首先尝试通过gsql连接CN节点，发现连接缓慢。登录CN节点操作系统，使用top命令查看，发现数据库进程CPU使用率正常（~40%），但load average（~25）远高于CPU核数（16核）。检查数据库日志（`pg_log/postgresql-*.log`），未发现ERROR级别日志，但存在大量`WARNING: connection refused, too many clients already`信息。

**观察到的现象**: OB-017, OB-042

**执行的命令**:

```sql
top -c -u omm
```

```sql
tail -100 /var/chroot/data/GaussDB/install/data/dn1/pg_log/postgresql-*.log
```

**关键发现**: 操作系统负载高，数据库日志显示连接被拒绝。

**考虑的假设**: A6-RC-02, A6-RC-05

### 排查过程 [T+10m]

DBA通过一个已存在的管理连接，查询数据库内部状态。首先怀疑是长事务或锁竞争导致。检查当前活动会话和锁信息。

**观察到的现象**: OB-018, OB-005

**执行的命令**:

```sql
gsql -p 25308 -d postgres -c "SELECT pid, state, backend_start, xact_start, query_start, query FROM dbe_perf.session_stat WHERE state='active' ORDER BY xact_start LIMIT 20;"
```

```sql
gsql -p 25308 -d postgres -c "SELECT locktype, relation::regclass, mode, granted, pid, age(now(), xact_start) AS age FROM pg_locks l JOIN pg_stat_activity a ON l.pid = a.pid WHERE a.state='active' AND NOT granted ORDER BY age DESC LIMIT 10;"
```

**关键发现**: 活动会话数量接近线程池工作线程数上限，但每个会话的事务开始时间（xact_start）都不长，没有发现明显的长事务。锁等待情况也不严重。这初步排除了长事务持锁（A6-RC-02）的根因。

**考虑的假设**: A6-RC-02
**排除的假设**: A6-RC-02

### 排查过程 [T+15m]

将排查重点转向线程池。查询线程池的实时状态，确认工作线程是否已耗尽。

**观察到的现象**: OB-015

**执行的命令**:

```sql
gsql -p 25308 -d postgres -c "SELECT * FROM dbe_perf.thread_wait_status;"
```

```sql
gsql -p 25308 -d postgres -c "SELECT setting FROM pg_settings WHERE name='thread_pool_attr';"
```

```sql
gsql -p 25308 -d postgres -c "SELECT count(*) FROM pg_stat_activity WHERE state NOT IN ('idle', 'idle in transaction');"
```

**关键发现**: `thread_pool_attr`配置为`'16,2,(nobind)'`，表示总工作线程数为16。`dbe_perf.thread_wait_status`显示所有工作线程状态均为`working`。`pg_stat_activity`中非空闲状态会话数约为18个，超过了工作线程数，说明有查询在排队。

**考虑的假设**: A6-RC-05

### 根因确认 [T+20m]

结合所有现象，根因指向线程池配置不足。进一步追溯，发现业务在告警前启动了一个新的批量任务，该任务会瞬间建立上百个短连接执行简单查询。线程池工作线程数（16）远小于`max_connections`（5000），在突发连接压力下迅速耗尽。耗尽的线程池无法处理新的连接和查询请求，导致连接被拒、查询排队、响应时间飙升的连锁反应。

**确认根因**: A6-RC-05
**证据**: 1. `thread_pool_attr`配置为16个工作线程，是静态硬限制。2. `dbe_perf.thread_wait_status`显示所有工作线程状态为`working`，无空闲线程。3. `pg_stat_activity`中非空闲会话数超过工作线程数，证实有排队。4. 日志中大量`connection refused`警告与应用连接超时告警时间点吻合，且发生在业务批量任务启动后。

### 修复措施

采取紧急措施与长期优化。

**修复操作**:

- 【紧急】与业务侧协调，临时暂停触发问题的批量任务，减轻数据库压力。
- 【临时调整】动态调整线程池参数（需在业务低峰期）：`gs_guc reload -Z coordinator -N all -I all -c 'thread_pool_attr=\'32,4,(nobind)\''`，将工作线程数从16增加到32，并适当增加分组。
- 【长期优化】评估业务峰值并发模式，结合CN节点CPU核数（16核），将`thread_pool_attr`永久调整为`'32,4,(nobind)'`。
- 【应用侧】建议业务批量任务使用连接池，控制并发连接数，并将短连接改为长连接模式。
