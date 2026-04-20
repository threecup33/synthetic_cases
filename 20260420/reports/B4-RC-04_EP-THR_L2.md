# 应用连接池配置过大导致线程池队列积压与查询响应延迟

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `B4-RC-04_EP-THR_L2` |
| 生成模式 | direct |
| 根因 | B4-RC-04 — 连接数超过线程池容量 |
| 表象入口 | OB-014 — 线程池队列积压 |
| 入口组 | EP-THR |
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
  - `thread_pool_attr` = `'16,2,(cpubind:0-3)'`
  - `max_connections` = `5000`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| B4-RC-04 | RC | 连接数超过线程池容量 | root_cause |
| OB-015 | OB | 活跃线程数达到配置上限 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | intermediate |
| OB-014 | OB | 线程池队列积压 | surface |

### 因果边

- **B4-RC-04** → **OB-015**: 应用端连接池配置过大，并发连接请求数超过数据库线程池配置的 max_thread_num，导致所有工作线程被占用，活跃线程数达到上限。
- **OB-015** → **OB-004**: 所有工作线程被占用后，新到达的查询请求无法立即获得执行线程，必须在队列中等待，导致查询的整体响应时间（包含等待时间）显著升高。
- **OB-004** → **OB-014**: 由于查询响应时间变长，每个查询占用线程的时间增加，导致线程周转率下降，新请求在队列中的等待时间变长，队列积压现象更加明显和持续。

## 诊断过程

### 告警触发 [T+0m]

监控平台触发告警，显示数据库主节点查询平均响应时间（P99）从正常的10ms内飙升至超过5秒。同时，应用侧反馈部分业务接口超时。登录数据库后，使用 gsql 连接时偶现连接缓慢。

**观察到的现象**: OB-004

### 排查过程 [T+5m]

首先检查数据库负载和资源使用情况，排除CPU、内存、磁盘I/O等基础资源瓶颈。然后聚焦于数据库内部的并发处理能力。

**观察到的现象**: OB-015, OB-014, OB-018

**执行的命令**:

```sql
gsql -d postgres -c "SELECT count(*), state FROM pg_stat_activity WHERE pid <> pg_backend_pid() GROUP BY state;"
```

```sql
gsql -d postgres -c "SELECT * FROM dbe_perf.thread_wait_status WHERE node_name = 'dn_6001';"
```

```sql
gsql -d postgres -c "SHOW thread_pool_attr;"
```

```sql
gsql -d postgres -c "SELECT * FROM dbe_perf.global_threadpool_status;"
```

**关键发现**: 1. pg_stat_activity 显示大量（约300个）状态为 'active' 的会话。2. thread_wait_status 显示大量线程状态为 'wait cmd'。3. thread_pool_attr 配置为 '16,2,(cpubind:0-3)'，表示线程池大小为16。4. global_threadpool_status 显示 'stream_thread_num' 为16（已达上限），'waiting_task_cnt' 队列中有超过50个任务在等待。

**考虑的假设**: B4-RC-01, B4-RC-02, B4-RC-04
**排除的假设**: B4-RC-01：线程池大小16对于当前硬件（4核）是常规配置，非明显不足。, B4-RC-02：检查 pg_stat_activity 中 active 会话的 query 和执行时间，未发现大量异常慢查询。

### 根因确认 [T+15m]

确认线程池饱和的根本原因是并发连接数超过了线程池的处理能力。

**确认根因**: B4-RC-04
**证据**: 1. 与应用团队确认，其业务服务在高峰时段启动了50个实例，每个实例连接池配置为 minIdle=10, maxTotal=20。理论最大连接数可达1000。2. 对比数据库 max_connections(5000) 和实际并发活跃连接数（~300），连接数并未超过数据库总连接限制，但远超过线程池工作线程数（16）。3. 在压力测试中，逐步增加并发连接发起简单查询，观察到当并发连接数超过20时，global_threadpool_status 中的 waiting_task_cnt 开始线性增长，与生产现象吻合。

### 修复措施

协调应用与数据库配置，限制并发连接数，并优化线程池配置。

**修复操作**:

- 紧急措施：与应用团队协调，临时将应用连接池的 maxTotal 参数从20下调至8，总理论连接数从1000降至400，以快速缓解队列压力。
- 配置优化：评估业务负载模式后，将数据库的 thread_pool_attr 参数从 '16,2,(cpubind:0-3)' 调整为 '32,4,(cpubind:0-7)'，增加工作线程数和分组，以匹配更高的并发请求。
- 长期规划：推动应用架构优化，引入连接中间件或优化业务逻辑，减少不必要的数据库连接持有时间，并建立连接池配置与数据库线程池容量的联动评审机制。
