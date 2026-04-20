# 线程池配置过小导致查询响应时间飙升

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `A6-RC-05_EP-QRY_L1` |
| 生成模式 | direct |
| 根因 | A6-RC-05 — 线程池耗尽新请求无法处理 |
| 表象入口 | OB-004 — 查询响应时间异常升高 |
| 入口组 | EP-QRY |
| 复杂度等级 | L2 (score=3) |
| 链路深度 | 2 |
| 涉及 OB 数 | 2 |
| 误导假设数 | 0 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 分布式
- 节点数: 3
- 数据库版本: GaussDB 6.0
- 关键配置:
  - `thread_pool_size` = `16`
  - `max_connections` = `1000`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| A6-RC-05 | RC | 线程池耗尽新请求无法处理 | root_cause |
| OB-014 | OB | 线程池队列积压 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | surface |

### 因果边

- **A6-RC-05** → **OB-014**: 线程池大小（thread_pool_size）配置过小，无法处理突发的并发连接请求。当活跃线程数达到上限后，新到达的客户端连接请求无法立即分配到工作线程，只能在队列中等待，导致队列积压。
- **OB-014** → **OB-004**: 由于线程池队列积压，新提交的SQL查询无法立即被处理，必须在队列中等待空闲线程。这个等待时间被计入查询总响应时间，导致从应用视角看，查询响应时间（包括排队时间）异常升高，甚至触发应用超时。

## 诊断过程

### 告警触发 [T+0m]

业务应用监控告警，显示多个核心交易接口的数据库查询平均响应时间从平时的50ms左右飙升至5秒以上，大量请求超时失败。用户投诉系统卡顿。

**观察到的现象**: OB-004

### 排查过程 [T+5m]

DBA登录其中一个CN节点，首先检查数据库负载和活动会话。

**观察到的现象**: OB-016, OB-017, OB-018

**执行的命令**:

```sql
gsql -d postgres -c "SELECT count(*), state FROM dbe_perf.session_stat_activity WHERE usename NOT LIKE 'gs%' GROUP BY state;"
```

```sql
gsql -d postgres -c "SELECT pid, application_name, state, wait_event, query FROM dbe_perf.session_stat_activity WHERE state = 'active' ORDER BY query_start LIMIT 10;"
```

```sql
top -H -p `head -1 /proc/`pidof gaussdb`/task 2>/dev/null | head -1 | awk '{print $2}'`
```

**关键发现**: 发现大量会话状态为‘active’，但执行的SQL本身并不复杂。CPU使用率（OB-016）和Load Average（OB-017）均处于高位，但并未达到极限。初步怀疑是锁竞争或资源争抢。

**考虑的假设**: B3-RC-01, B1-RC-10
**排除的假设**: B3-RC-01：检查pg_locks视图，未发现大量阻塞的锁等待（OB-010）。, B1-RC-10：活跃会话数并未达到max_connections上限，且连接数本身不是直接原因。

### 根因确认 [T+15m]

进一步排查线程池状态，这是GaussDB/opengauss管理并发连接的核心机制。

**执行的命令**:

```sql
gsql -d postgres -c "SELECT * FROM dbe_perf.threadpool_status;"
```

```sql
gsql -d postgres -c "SHOW thread_pool_size;"
```

```sql
gsql -d postgres -c "SELECT count(*) as waiting_conns FROM dbe_perf.session_stat_activity WHERE state = 'active' AND wait_event_type = 'IPC' AND wait_event = 'ThreadPoolTask';"
```

**确认根因**: A6-RC-05
**证据**: 关键证据来自dbe_perf.threadpool_status视图。发现‘waiting_task_cnt’字段值持续高达数十甚至上百，而‘thread_pool_size’配置仅为16。同时，大量会话的wait_event显示为‘ThreadPoolTask’，表明它们正在等待线程池分配工作线程。这直接证明了线程池资源已耗尽（OB-015的等效现象），新请求在队列（OB-014）中积压，导致整体响应时间恶化（OB-004）。根本原因是静态配置thread_pool_size=16，远小于业务高峰期的并发需求。

### 修复措施

动态调整线程池大小以缓解当前压力，并规划长期优化。

**修复操作**:

- 1. 在线调整参数（需重启部分线程池worker生效，非完全重启实例）：gs_guc reload -Z coordinator -N all -I all -c "thread_pool_size=64"
- 2. 监控dbe_perf.threadpool_status，观察‘waiting_task_cnt’是否下降至0附近。
- 3. 观察业务监控，确认查询响应时间恢复至正常水平。
- 4. 后续与业务侧沟通，评估常态并发量，并考虑设置连接池（如PgBouncer）或在应用层控制并发，避免直接冲击数据库线程池。
