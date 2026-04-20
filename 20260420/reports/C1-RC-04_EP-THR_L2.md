# 高并行度查询配置导致CPU过载与线程池队列积压

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `C1-RC-04_EP-THR_L2` |
| 生成模式 | direct |
| 根因 | C1-RC-04 — 不合理并行查询配置 |
| 表象入口 | OB-014 — 线程池队列积压 |
| 入口组 | EP-THR |
| 复杂度等级 | L2 (score=4) |
| 链路深度 | 3 |
| 涉及 OB 数 | 3 |
| 误导假设数 | 0 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 主备
- 节点数: 3
- 数据库版本: openGauss 5.0.0
- 关键配置:
  - `max_connections` = `1000`
  - `thread_pool_attr` = `'16,2,64'`
  - `max_parallel_workers` = `32`
  - `max_parallel_workers_per_gather` = `16`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| C1-RC-04 | RC | 不合理并行查询配置 | root_cause |
| OB-016 | OB | CPU使用率持续超过90% | intermediate |
| OB-015 | OB | 活跃线程数达到配置上限 | intermediate |
| OB-014 | OB | 线程池队列积压 | surface |

### 因果边

- **C1-RC-04** → **OB-016**: 由于 `max_parallel_workers` 和 `max_parallel_workers_per_gather` 配置过高，导致单个复杂查询会启动大量并行工作进程，这些进程同时执行计算密集型操作（如并行扫描、聚合），瞬间消耗大量CPU资源。
- **OB-016** → **OB-015**: CPU资源被大量并行工作进程耗尽，导致处理每个查询的物理时间（wall time）变长。线程池中的活跃线程（处理客户端连接的会话线程）因等待CPU而无法快速完成，长时间处于 `active` 状态，使得活跃线程数迅速达到 `thread_pool_attr` 配置的上限。
- **OB-015** → **OB-014**: 当活跃线程数达到配置上限后，线程池无法再分配新的线程来处理新到达的连接请求。新请求被迫进入等待队列，形成积压，表现为连接排队或连接被拒绝。

## 诊断过程

### 告警触发 [T+0m]

监控系统告警显示应用连接数据库出现大量超时。通过gsql连接主库时，偶现连接缓慢。检查数据库监控，发现线程池队列等待连接数（thread_pool_waiting_thread_count）持续处于高位。

**观察到的现象**: OB-014

### 排查过程 [T+5m]

登录主库，首先检查当前连接和线程状态。

**观察到的现象**: OB-015, OB-018

**执行的命令**:

```sql
gsql -d postgres -c "SELECT count(*), state FROM dbe_perf.session group by state;"
```

```sql
gsql -d postgres -c "SELECT * FROM dbe_perf.thread_wait_status WHERE thread_name LIKE '%Pooler%' OR wait_status = 'wait cmd';"
```

```sql
gsql -d postgres -c "SELECT pid, query_start, state, query FROM pg_stat_activity WHERE state = 'active' ORDER BY query_start LIMIT 10;"
```

**关键发现**: 1. 大量会话状态为 `active`。2. 线程池等待队列中有连接排队。3. 活跃的查询多为涉及大表的分析型查询，且执行计划显示使用了并行扫描（`Gather` 节点）。

**考虑的假设**: B4-RC-01, B4-RC-02, C1-RC-01
**排除的假设**: B4-RC-01 (线程池大小配置不足)：检查 `thread_pool_attr` 配置为 '16,2,64'，理论上可支持64个活跃线程，配置本身不低。, B4-RC-02 (大量慢查询长期占用线程)：虽然有慢查询，但需要探究其变慢的根本原因。, C1-RC-01 (大量并发全表扫描)：确实有全表扫描，但观察到的扫描是并行的，且CPU异常高，需进一步分析CPU消耗。

### 根因确认 [T+15m]

深入分析系统资源使用情况和查询执行细节。

**确认根因**: C1-RC-04
**证据**: 1. 使用 `top` 命令观察到 `gaussdb` 进程CPU使用率持续在95%以上（OB-016）。2. 查询 `pg_stat_activity` 发现多个活跃查询的执行计划（通过 `EXPLAIN (VERBOSE)` 获取）都包含 `Workers Planned: 16`，意味着每个查询试图启动16个并行工作进程。3. 检查数据库参数：`gsql -d postgres -c "SHOW max_parallel_workers; SHOW max_parallel_workers_per_gather;"` 结果显示分别为32和16。结合系统总CPU核数为16，此配置意味着少量并发并行查询即可耗尽所有CPU资源，并产生远超物理CPU核数的负载。4. 计算得出，两个并发的大查询就可能申请 2 * (16+1) ≈ 34 个CPU密集型线程，远超16个物理核，导致严重的CPU资源争抢和调度开销，使得每个查询执行时间变长，线程无法释放。

### 修复措施

临时降低并行度以快速恢复，长期优化查询与配置。

**修复操作**:

- 在会话级别为当前关键业务查询添加 `SET max_parallel_workers_per_gather = 4;`，快速缓解CPU压力。
- 在数据库级别动态调整参数：`gsql -d postgres -c "ALTER SYSTEM SET max_parallel_workers_per_gather TO 4;"` 并执行 `gs_ctl reload` 使配置生效。
- 评估业务查询，对部分查询通过 `SET` 禁用并行或优化其过滤条件以减少扫描量。
- 制定长期策略：根据实际硬件CPU核数和业务负载特征，将 `max_parallel_workers_per_gather` 设置为一个合理值（如CPU核数/2），并考虑设置 `parallel_tuple_cost` 和 `parallel_setup_cost` 以让优化器更谨慎地选择并行计划。
