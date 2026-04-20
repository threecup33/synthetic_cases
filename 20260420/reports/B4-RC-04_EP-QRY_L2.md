# 应用连接池配置不当导致线程池队列积压，引发查询响应时间飙升

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `B4-RC-04_EP-QRY_L2` |
| 生成模式 | direct |
| 根因 | B4-RC-04 — 连接数超过线程池容量 |
| 表象入口 | OB-004 — 查询响应时间异常升高 |
| 入口组 | EP-QRY |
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
  - `thread_pool_attr` = `'16, 256, (nobind)'`
  - `max_connections` = `5000`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| B4-RC-04 | RC | 连接数超过线程池容量 | root_cause |
| OB-014 | OB | 线程池队列积压 | intermediate |
| OB-015 | OB | 活跃线程数达到配置上限 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | surface |

### 因果边

- **B4-RC-04** → **OB-014**: 当应用发起的并发连接数超过线程池配置的最大工作线程数时，新到达的查询请求无法立即分配到工作线程，只能在队列中等待，导致线程池队列积压。
- **OB-014** → **OB-015**: 线程池队列积压的直接原因是所有可用的工作线程都已被占用，处于活跃状态，处理现有连接上的查询，因此活跃线程数持续保持在配置上限。
- **OB-015** → **OB-004**: 由于所有工作线程都在处理现有请求，队列中的新查询必须等待线程释放。这个等待时间被计入查询响应时间，导致大量查询的响应时间从毫秒级激增至秒级甚至分钟级，表现为异常升高。

## 诊断过程

### 告警触发 [T+0m]

业务应用监控告警显示，多个核心服务的数据库查询平均响应时间从平时的10ms左右飙升至5秒以上，大量前端请求超时，用户投诉激增。

**观察到的现象**: OB-004

### 排查过程 [T+5m]

DBA登录主库，首先检查是否有慢查询或锁等待。使用gsql连接数据库，查询当前活动会话和等待事件。

**观察到的现象**: OB-005

**执行的命令**:

```sql
gsql -d postgres -c "SELECT pid, query, state, wait_event_type, wait_event FROM pg_stat_activity WHERE state != 'idle' ORDER BY query_start;"
```

```sql
gsql -d postgres -c "SELECT * FROM dbe_perf.wait_events WHERE wait_count > 0 ORDER BY wait_count DESC LIMIT 10;"
```

**关键发现**: 发现大量会话状态为‘active’，但wait_event_type多为‘Activity’，具体为‘ThreadPoolListener’，表明在等待线程池分配工作线程。未发现明显的锁等待（如AccessExclusiveLock）。

**考虑的假设**: B2-RC-01, B3-RC-01
**排除的假设**: B2-RC-01，B3-RC-01。因为pg_locks视图未显示大量行锁或表锁等待，且wait_events视图中的主要等待事件是线程池相关，而非Lock。

### 根因确认 [T+15m]

深入检查线程池状态和连接数。查询线程池监控视图和当前连接数。

**执行的命令**:

```sql
gsql -d postgres -c "SELECT * FROM dbe_perf.threadpool_status;"
```

```sql
gsql -d postgres -c "SELECT count(*) FROM pg_stat_activity WHERE pid <> pg_backend_pid();"
```

```sql
gsql -d postgres -c "SHOW thread_pool_attr;"
```

**确认根因**: B4-RC-04
**证据**: 关键证据：1. `dbe_perf.threadpool_status` 显示 `reserved_threads`（活跃线程数）为16（已达上限），`waiting_tasks`（队列中任务数）为189。2. `pg_stat_activity` 显示当前活跃连接数超过400个。3. `SHOW thread_pool_attr` 显示配置为‘16,256,(nobind)’，即最大工作线程数为16，队列长度为256。结论：应用并发连接数（>400）远超线程池工作线程数（16），导致大量连接上的查询在队列中等待，是查询响应时间升高的根本原因。

### 修复措施

临时扩容线程池工作线程数以缓解队列压力，长期需调整应用连接池配置。

**修复操作**:

- 1. 动态调整线程池配置（需重启生效，作为长期方案）：`gs_guc reload -D /gaussdb/data/db1 -c "thread_pool_attr='32,512,(nobind)'"`。
- 2. 紧急联系应用团队，要求其立即缩小应用服务器数据库连接池的最大连接数，从每实例100调整为20，以匹配数据库线程池处理能力。
- 3. 监控线程池队列长度（waiting_tasks）和查询响应时间，确认问题缓解。
