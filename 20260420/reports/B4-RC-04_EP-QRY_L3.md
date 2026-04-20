# 应用连接池配置不当导致线程池队列积压引发查询超时

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `B4-RC-04_EP-QRY_L3` |
| 生成模式 | direct |
| 根因 | B4-RC-04 — 连接数超过线程池容量 |
| 表象入口 | OB-004 — 查询响应时间异常升高 |
| 入口组 | EP-QRY |
| 复杂度等级 | L2 (score=7) |
| 链路深度 | 4 |
| 涉及 OB 数 | 5 |
| 误导假设数 | 1 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 分布式
- 节点数: 3
- 数据库版本: GaussDB 6.0
- 关键配置:
  - `thread_pool_attr` = `'thread_pool_size=64, thread_pool_workers=256'`
  - `max_connections` = `5000`
  - `lock_timeout` = `30s`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| B4-RC-04 | RC | 连接数超过线程池容量 | root_cause |
| OB-014 | OB | 线程池队列积压 | intermediate |
| OB-005 | OB | 语句长时间running无进展 | intermediate |
| OB-012 | OB | 锁等待时间超过lock_timeout | intermediate |
| OB-018 | OB | pg_stat_activity显示大量active查询 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | surface |

### 因果边

- **B4-RC-04** → **OB-014**: 应用连接数超过线程池配置的线程数上限，新连接请求无法立即分配到工作线程，只能在队列中等待，导致线程池队列积压。
- **OB-014** → **OB-005**: 队列中的查询请求需要等待工作线程释放后才能被处理，在等待期间，这些查询在应用端表现为长时间处于‘running’状态但无实际进展。
- **OB-005** → **OB-012**: 长时间运行的查询可能持有锁（如行锁），后续查询在等待这些锁时，由于持有锁的查询本身也在等待线程，导致锁等待时间被拉长，最终超过lock_timeout设置。
- **OB-012** → **OB-018**: 大量查询因锁等待超时而失败或重试，同时新的查询又不断进入队列，使得pg_stat_activity视图中持续显示大量状态为‘active’的会话，但其中很多实际上在等待锁或线程。
- **OB-018** → **OB-004**: 大量活跃会话争抢有限的线程和锁资源，导致每个查询的实际执行时间（包括等待时间）大幅增加，整体查询响应时间异常升高，触发应用超时和用户投诉。

## 误导假设

### 假设 1: B4-RC-01 — 线程池大小配置不足

- 支持该假设的 OB: OB-014, OB-005
- 排除证据: DBA检查了线程池配置 `thread_pool_attr`，发现 `thread_pool_size` 设置为64，`thread_pool_workers` 设置为256，配置值本身并不低。进一步查看 `dbe_perf.thread_wait_status` 发现，当前活跃工作线程数并未达到 `thread_pool_workers` 的上限，排除了线程池本身容量配置过小的假设。

## 诊断过程

### 告警触发 [T+0m]

业务应用监控告警显示，多个核心服务的数据库查询响应时间（P99）从正常的50ms内飙升至5秒以上，大量请求超时，用户端出现操作失败和页面加载缓慢的投诉。

**观察到的现象**: OB-004

### 排查过程 [T+5m]

DBA首先登录CN节点，使用gsql连接数据库，检查当前活动会话和系统负载。

**观察到的现象**: OB-018

**执行的命令**:

```sql
gsql -d postgres -c "SELECT count(*), state FROM dbe_perf.session group by state;"
```

```sql
gsql -d postgres -c "SELECT * FROM dbe_perf.thread_wait_status LIMIT 10;"
```

**关键发现**: 发现 `pg_stat_activity`（通过dbe_perf.session视图）显示有超过300个会话状态为‘active’。同时，`dbe_perf.thread_wait_status` 显示大量线程处于‘latch wait’或‘stream wait’状态。初步怀疑是线程池问题或锁等待。

**考虑的假设**: B4-RC-01, B2-RC-01
**排除的假设**: B2-RC-01 被暂时搁置，因为未在锁视图中发现大量明确的锁等待链。

### 排查过程 [T+15m]

深入检查线程池状态和锁信息。首先排除了线程池配置不足的假设。然后检查是否有查询长时间运行。

**观察到的现象**: OB-005, OB-012

**执行的命令**:

```sql
gsql -d postgres -c "SHOW thread_pool_attr;"
```

```sql
gsql -d postgres -c "SELECT waiting_reason, count(*) FROM dbe_perf.thread_wait_status group by waiting_reason;"
```

```sql
gsql -d postgres -c "SELECT pid, query_start, state, wait_event_type, wait_event FROM dbe_perf.session WHERE state='active' ORDER BY query_start LIMIT 20;"
```

**关键发现**: 线程池配置正常。`thread_wait_status` 中大量线程的 `waiting_reason` 为‘stream’。进一步查看长时间运行的active会话，发现很多查询的 `wait_event_type` 为‘Lock’，且执行时间已超过 `lock_timeout` (30s)。检查 `pg_stat_activity` 时也注意到大量会话的‘state_change’时间很久但状态仍是‘active’。

**考虑的假设**: B4-RC-01
**排除的假设**: B4-RC-01 被排除，证据见 red_herrings 部分。

### 排查过程 [T+25m]

既然不是线程池容量不足，那么可能是连接数超过了线程池能处理的并发数。检查当前总连接数和线程池队列。

**观察到的现象**: OB-014

**执行的命令**:

```sql
gsql -d postgres -c "SELECT count(*) FROM dbe_perf.session WHERE pid <> pg_backend_pid();"
```

```sql
gsql -d postgres -c "SELECT * FROM dbe_perf.threadpool_status;"
```

**关键发现**: 当前总连接数高达480+，接近 `max_connections` 上限。`dbe_perf.threadpool_status` 视图显示，`queue_size`（队列大小）指标持续在100以上，且 `queue_wait_time` 很高。这表明大量连接请求在排队等待工作线程。

**考虑的假设**: B4-RC-04

### 根因确认 [T+35m]

根因确认。与应用团队沟通并检查其连接池配置。

**确认根因**: B4-RC-04
**证据**: 1. 当前数据库连接数（480+）远大于线程池工作线程数（256）。2. `dbe_perf.threadpool_status` 显示高 `queue_size` 和 `queue_wait_time`，直接证明线程池队列积压。3. 应用团队确认，在流量高峰前调整了应用服务实例数，但未同步下调每个实例的数据库连接池最大大小，导致总连接需求激增，超过了线程池的并发处理能力。

### 修复措施

临时扩容线程池以缓解，长期需调整应用连接池配置。

**修复操作**:

- 1. 临时动态调整线程池参数（需评估内存）：`gs_guc reload -Z coordinator -N all -I all -c 'thread_pool_attr=\'thread_pool_size=64, thread_pool_workers=512\''`。
- 2. 通知应用团队立即调整其连接池配置，将每个实例的 `maxPoolSize` 减半，使总连接数预期值低于300。
- 3. 监控 `dbe_perf.threadpool_status` 队列大小和查询响应时间，确认问题缓解。
