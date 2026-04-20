# 线程池配置不足引发CPU饱和与查询延迟

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `B4-RC-01_EP-CPU_L3` |
| 生成模式 | direct |
| 根因 | B4-RC-01 — 线程池大小配置不足 |
| 表象入口 | OB-016 — CPU使用率持续超过90% |
| 入口组 | EP-CPU |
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
  - `thread_pool_size` = `16`
  - `max_connections` = `500`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| B4-RC-01 | RC | 线程池大小配置不足 | root_cause |
| OB-015 | OB | 活跃线程数达到配置上限 | intermediate |
| OB-014 | OB | 线程池队列积压 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | intermediate |
| OB-017 | OB | load average超过CPU核数 | intermediate |
| OB-016 | OB | CPU使用率持续超过90% | surface |

### 因果边

- **B4-RC-01** → **OB-015**: 线程池最大线程数（thread_pool_size）配置过低，无法承载业务并发连接数，导致所有工作线程迅速被占满。
- **OB-015** → **OB-014**: 活跃线程数达到上限后，新的客户端连接请求无法立即获得工作线程，只能在队列中等待，形成积压。
- **OB-014** → **OB-004**: 查询请求在队列中等待分配线程的时间被计入总响应时间，导致用户感知的查询响应时间显著升高。
- **OB-014** → **OB-017**: 大量等待执行的查询请求（处于队列中）被操作系统调度器视为可运行状态（R状态），导致系统负载（load average）急剧上升，超过CPU物理核心数。
- **OB-017** → **OB-016**: 高系统负载意味着大量进程在CPU就绪队列中等待调度，CPU上下文切换开销巨大，且少量获得CPU的线程（数据库工作线程）需要处理积压的请求，持续处于高计算状态，导致CPU使用率持续超过90%。

## 误导假设

### 假设 1: B4-RC-02 — 大量慢查询长期占用线程

- 支持该假设的 OB: OB-004, OB-016
- 排除证据: 通过查询 `dbe_perf.session_stat_activity` 视图，发现大量处于 `active` 状态的会话其 `state_change` 时间很近，且查询语句本身并不复杂（多为简单点查）。进一步使用 `gsql` 连接后执行 `EXPLAIN (ANALYZE, BUFFERS)` 分析几个典型查询，其执行时间均在毫秒级，排除了单个慢查询长期占用线程的可能性。

## 诊断过程

### 告警触发 [T+0m]

监控平台触发CPU使用率告警，显示某CN节点的CPU使用率持续超过95%，持续时间超过10分钟。同时，业务侧反馈应用查询响应变慢，部分页面超时。

**观察到的现象**: OB-016

### 排查过程 [T+5m]

DBA首先登录告警CN节点，使用操作系统命令确认高CPU和负载。随后连接数据库，检查当前活动会话和资源使用情况。

**观察到的现象**: OB-017, OB-018, OB-014

**执行的命令**:

```sql
top -H -p `pidof gaussdb`
```

```sql
gsql -p 25308 -d postgres -c "SELECT count(*), state FROM dbe_perf.session_stat_activity WHERE node_name = current_node GROUP BY state;"
```

```sql
gsql -p 25308 -d postgres -c "SELECT * FROM dbe_perf.thread_wait_status WHERE node_name = current_node LIMIT 20;"
```

**关键发现**: 1. 操作系统 `top` 命令显示 `gaussdb` 进程下多个线程CPU使用率高，且系统 `load average` 达到 32（该节点CPU为16核）。2. `session_stat_activity` 显示大量会话处于 `active` 状态。3. `thread_wait_status` 显示大量线程状态为 `thread pool wait`。

**考虑的假设**: B4-RC-02, B4-RC-01
**排除的假设**: B4-RC-02 (理由见上方refutation_evidence)

### 根因确认 [T+20m]

排除慢查询后，聚焦于线程池本身。检查线程池相关配置和实时状态，对比业务并发需求。

**确认根因**: B4-RC-01
**证据**: 1. 执行 `gs_guc check -N all -I all -c thread_pool_size` 确认所有CN节点的 `thread_pool_size` 均为16。2. 查询 `pg_stat_activity` 发现当前活跃连接数峰值接近200。3. 查询线程池状态视图：`gsql -c \"SELECT node_name, total_thread_num, idle_thread_num, waiting_thread_num FROM dbe_perf.thread_pool_status;\"` 结果显示 `idle_thread_num` 为0，`waiting_thread_num` 持续大于50。这证明16个工作线程远不足以处理近200的并发请求，是典型的线程池容量配置不足。

### 修复措施

动态调整线程池大小以缓解问题，并规划长期优化。

**修复操作**:

- 1. 使用 `gs_guc set -N cn1 -Z coordinator -c \"thread_pool_size=64\"` 命令动态调整告警CN节点的线程池大小（根据CPU核数*4的经验值）。
- 2. 通知业务方短暂重启应用连接池，使新配置生效。
- 3. 监控CPU使用率、负载和查询响应时间，观察指标恢复正常。
- 4. 制定配置规范，要求 `thread_pool_size` 配置需参考业务最大并发连接数（`max_connections`的合理比例）和CPU核心数。
