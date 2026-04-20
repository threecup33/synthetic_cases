# 线程池配置不足导致业务高峰期查询队列积压

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `B4-RC-01_EP-THR_L2` |
| 生成模式 | direct |
| 根因 | B4-RC-01 — 线程池大小配置不足 |
| 表象入口 | OB-014 — 线程池队列积压 |
| 入口组 | EP-THR |
| 复杂度等级 | L1 (score=4) |
| 链路深度 | 3 |
| 涉及 OB 数 | 3 |
| 误导假设数 | 0 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 分布式
- 节点数: 3
- 数据库版本: GaussDB 6.0
- 关键配置:
  - `thread_pool_size` = `16`
  - `max_connections` = `200`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| B4-RC-01 | RC | 线程池大小配置不足 | root_cause |
| OB-015 | OB | 活跃线程数达到配置上限 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | intermediate |
| OB-014 | OB | 线程池池队列积压 | surface |

### 因果边

- **B4-RC-01** → **OB-015**: 线程池最大线程数（thread_pool_size）配置过低，当并发连接请求超过此上限时，所有可用线程立即被占用，导致活跃线程数达到配置上限。
- **OB-015** → **OB-004**: 所有工作线程被占用后，新到达的查询请求无法立即获得执行线程，必须在队列中等待，导致查询的整体响应时间（包含等待时间）显著升高。
- **OB-004** → **OB-014**: 由于查询响应时间变长，每个线程处理单个请求的耗时增加，单位时间内能处理的请求数下降。新请求持续到达，但处理速度跟不上到达速度，导致等待队列中的请求不断积压。

## 诊断过程

### 告警触发 [T+0m]

业务高峰期，监控系统告警显示应用连接数据库超时，部分查询响应时间超过10秒。DBA登录CN节点，发现gsql连接缓慢，且通过gsql执行简单查询也出现明显延迟。

**观察到的现象**: OB-014

### 排查过程 [T+5m]

首先检查数据库整体状态和资源使用情况。

**观察到的现象**: OB-015, OB-004

**执行的命令**:

```sql
gsql -d postgres -c "SELECT version();"
```

```sql
gsql -d postgres -c "SELECT * FROM dbe_perf.global_threadpool_status;"
```

```sql
gsql -d postgres -c "SELECT count(*), state FROM pg_stat_activity WHERE pid <> pg_backend_pid() GROUP BY state;"
```

```sql
top -n 1 -b | grep -E '(Cpu|Mem)'
```

**关键发现**: 1. 数据库版本为GaussDB 6.0。2. `dbe_perf.global_threadpool_status` 视图显示，`waiting_task_cnt`（等待任务数）高达45，`total_thread_num`（总线程数）为16，`idle_thread_num`（空闲线程数）为0。3. `pg_stat_activity` 显示有大量状态为 `active` 的会话。4. 系统CPU使用率约为70%，未达到瓶颈。

**考虑的假设**: C1-RC-02, B4-RC-02
**排除的假设**: C1-RC-02: CPU使用率未持续超过90%，且`dbe_perf.statement`中未发现大量短查询特征，排除高并发短查询CPU争抢。, B4-RC-02: 检查`dbe_perf.statement`中执行时间最长的语句，发现其单次执行时间在正常范围内（<1s），并非大量慢查询长期占用线程。

### 根因确认 [T+15m]

聚焦于线程池配置与当前负载的匹配度。

**确认根因**: B4-RC-01
**证据**: 执行命令 `gsql -d postgres -c "SHOW thread_pool_size;"` 和 `gsql -d postgres -c "SHOW max_connections;"`。结果显示 `thread_pool_size = 16`，`max_connections = 200`。结合 `dbe_perf.global_threadpool_status` 中 `total_thread_num=16` 和 `idle_thread_num=0`，确认所有工作线程已饱和。业务侧反馈此时并发用户约80人，远超线程池容量。根本原因是线程池静态配置（16）远小于业务实际并发需求，导致线程资源成为瓶颈。

### 修复措施

动态调整线程池大小以缓解当前压力，并评估长期配置。

**修复操作**:

- 1. 使用gsql连接数据库，执行 `SET thread_pool_size = 64;` 进行动态调整（需在CN节点执行）。
- 2. 观察 `dbe_perf.global_threadpool_status`，确认 `waiting_task_cnt` 逐渐下降，`idle_thread_num` 开始出现。
- 3. 应用连接超时告警消失，查询响应时间恢复正常。
- 4. 根据业务峰谷值评估，将 `thread_pool_size` 的长期配置值修改为64，并更新 `postgresql.conf` 配置文件，计划在下次维护窗口重启生效。
