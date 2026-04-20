# 线程池耗尽导致CN节点CPU饱和

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `A6-RC-05_EP-CPU_L2` |
| 生成模式 | direct |
| 根因 | A6-RC-05 — 线程池耗尽新请求无法处理 |
| 表象入口 | OB-016 — CPU使用率持续超过90% |
| 入口组 | EP-CPU |
| 复杂度等级 | L2 (score=4) |
| 链路深度 | 3 |
| 涉及 OB 数 | 3 |
| 误导假设数 | 0 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 分布式
- 节点数: 6
- 数据库版本: GaussDB 6.0
- 关键配置:
  - `thread_pool_size` = `64`
  - `max_connections` = `5000`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| A6-RC-05 | RC | 线程池耗尽新请求无法处理 | root_cause |
| OB-014 | OB | 线程池队列积压 | intermediate |
| OB-015 | OB | 活跃线程数达到配置上限 | intermediate |
| OB-016 | OB | CPU使用率持续超过90% | surface |

### 因果边

- **A6-RC-05** → **OB-014**: 线程池（thread pool）中所有工作线程（worker thread）均被占用，新到达的客户端连接请求无法立即获得处理线程，只能在队列中排队等待，导致队列长度持续增长。
- **OB-014** → **OB-015**: 由于线程池大小（thread_pool_size）配置固定，所有工作线程已被活跃查询占用，`pg_stat_activity`视图显示大量`active`状态的会话，且活跃会话数等于或接近`thread_pool_size`的配置值。
- **OB-015** → **OB-016**: 所有活跃线程都在高并发地执行计算密集型查询（如复杂聚合、排序），导致CPU资源被完全争抢，系统负载（load average）飙升，`top`或`gs_collector`监控显示数据库进程CPU使用率持续超过90%。

## 诊断过程

### 告警触发 [T+0m]

监控平台触发告警，显示业务访问的CN（Coordinator Node）节点CPU使用率持续超过95%，持续时间超过10分钟。业务侧反馈应用查询响应时间显著变慢，部分请求超时。

**观察到的现象**: OB-016

### 排查过程 [T+5m]

登录问题CN节点，首先检查当前活跃会话和系统负载。

**观察到的现象**: OB-014, OB-015, OB-016, OB-017

**执行的命令**:

```sql
gsql -d postgres -c "SELECT count(*), state FROM pg_stat_activity WHERE pid <> pg_backend_pid() GROUP BY state;"
```

```sql
gsql -d postgres -c "SELECT * FROM dbe_perf.thread_wait_status WHERE node_name = 'cn_001';"
```

```sql
top -b -n 1 | grep gaussdb
```

```sql
cat /proc/loadavg
```

**关键发现**: 1. `pg_stat_activity`显示有64个会话状态为`active`，其余大量会话状态为`idle`。2. `dbe_perf.thread_wait_status`显示`thread_pool`的`waiting_task_cnt`（等待任务数）高达数百。3. `top`显示`gaussdb`进程CPU使用率98%，`load average`为48（该节点CPU核数为32）。

**考虑的假设**: C1-RC-01, C1-RC-02, A6-RC-05
**排除的假设**: C1-RC-01（大量并发全表扫描）：检查`dbe_perf.statement`视图，当前活跃查询多为带索引的复杂聚合查询，并非全表扫描。, C1-RC-02（高并发短查询CPU争抢）：活跃查询执行时间均较长（>10s），不符合短查询特征。

### 根因确认 [T+15m]

进一步分析线程池配置与当前连接、请求的匹配关系。

**执行的命令**:

```sql
gs_guc check -N cn_001 -I all -c thread_pool_size
```

```sql
gsql -d postgres -c "SELECT setting FROM pg_settings WHERE name='thread_pool_size';"
```

```sql
gsql -d postgres -c "SELECT count(*) FROM pg_stat_activity WHERE state = 'active';"
```

```sql
gsql -d postgres -c "SELECT query FROM pg_stat_activity WHERE state = 'active' LIMIT 5;"
```

**确认根因**: A6-RC-05
**证据**: 关键证据：1. `thread_pool_size`配置为64。2. 当前`active`状态的会话数恰好为64，与线程池大小完全一致。3. 所有活跃查询均为计算密集型（消耗CPU高），且执行时间长。4. 线程池等待队列积压严重。这证明线程池所有工作线程已被长耗时查询占满，新请求无法获得线程执行，只能在队列等待。而活跃线程都在全力进行CPU计算，导致CPU使用率饱和。

### 修复措施

临时缓解与长期优化。

**修复操作**:

- 【临时】通过`cm_ctl`将部分业务流量切换到其他CN节点，减轻该CN压力。
- 【分析】使用`gs_collector`收集性能数据，定位消耗CPU最高的SQL语句，与开发人员共同优化（如增加索引、调整查询逻辑）。
- 【调优】评估后，在业务低峰期通过`gs_guc set -N cn_001 -I all -c 'thread_pool_size=128'`并重启CN，增加线程池容量。同时，设置`statement_timeout`和`idle_in_transaction_session_timeout`，防止查询和事务长时间占用线程。
