# 并行查询配置过高导致CPU饱和与线程池积压

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `C1-RC-04_EP-THR_L1` |
| 生成模式 | direct |
| 根因 | C1-RC-04 — 不合理并行查询配置 |
| 表象入口 | OB-014 — 线程池队列积压 |
| 入口组 | EP-THR |
| 复杂度等级 | L2 (score=3) |
| 链路深度 | 2 |
| 涉及 OB 数 | 2 |
| 误导假设数 | 0 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 主备
- 节点数: 2
- 数据库版本: openGauss 5.0.0
- 关键配置:
  - `max_connections` = `1000`
  - `thread_pool_size` = `64`
  - `max_parallel_workers` = `32`
  - `max_parallel_workers_per_gather` = `8`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| C1-RC-04 | RC | 不合理并行查询配置 | root_cause |
| OB-016 | OB | CPU使用率持续超过90% | intermediate |
| OB-014 | OB | 线程池队列积压 | surface |

### 因果边

- **C1-RC-04** → **OB-016**: 系统全局参数 `max_parallel_workers` 和 `max_parallel_workers_per_gather` 被设置得过高（例如，超过物理CPU核心数），导致大量并发查询都启用了高并行度。每个并行查询会启动多个工作进程（worker），这些进程同时进行全表扫描或哈希连接等CPU密集型操作，导致系统整体CPU使用率被迅速推高至饱和状态。
- **OB-016** → **OB-014**: 由于CPU资源被大量并行工作进程耗尽，导致每个查询（包括其所有并行工作进程）的执行时间显著延长。线程池中的活跃线程（对应正在执行的会话）被这些慢查询长时间占用，无法及时释放。新的连接请求到达时，因没有空闲线程可用，只能进入队列等待，从而形成线程池队列积压。

## 诊断过程

### 告警触发 [T+0m]

DBA收到监控告警，显示应用端出现大量数据库连接超时。登录数据库主节点后，使用 `gsql` 连接时也感觉响应缓慢。通过 `cm_ctl query` 确认集群状态正常，主备复制无延迟。初步检查 `pg_log` 未发现错误日志。

**观察到的现象**: OB-014

### 排查过程 [T+5m]

首先检查当前数据库连接和线程状态。发现活跃会话数并未达到 `max_connections` 上限，但大量会话状态为 'active'。进一步查看线程池状态，发现活跃线程数已达到配置上限，且有大量请求在队列中等待。同时，操作系统监控显示该节点CPU使用率持续在95%以上。

**观察到的现象**: OB-014, OB-015, OB-016

**执行的命令**:

```sql
gsql -d postgres -c "SELECT count(*), state FROM pg_stat_activity WHERE pid <> pg_backend_pid() GROUP BY state;"
```

```sql
gsql -d postgres -c "SELECT * FROM dbe_perf.thread_wait_status WHERE node_name = 'dn_6001' AND status = 'pending';"
```

```sql
top -H -p `head -1 /xxx/gaussdb/data/postmaster.pid`
```

```sql
gsql -d postgres -c "SHOW thread_pool_size;"
```

**关键发现**: 1. `pg_stat_activity` 显示有约50个会话状态为 'active'。2. `dbe_perf.thread_wait_status` 显示有超过30个会话状态为 'pending'，表明线程池队列已满。3. `top` 命令显示大量名为 `gaussdb: parallel worker` 的进程消耗了极高的CPU。4. `thread_pool_size` 配置为64。

**考虑的假设**: B4-RC-01, B4-RC-02, C1-RC-01, C1-RC-04
**排除的假设**: B4-RC-01 (线程池大小配置不足)：配置为64，对于当前50个活跃会话的理论需求是足够的，排除配置绝对值过小的问题。, B4-RC-02 (大量慢查询长期占用线程)：这是一个现象，但需要找到慢查询的根本原因。, C1-RC-01 (大量并发全表扫描)：检查 `pg_stat_statements` 发现确实有全表扫描，但执行计划显示这些查询都使用了并行扫描，且并行度很高，问题可能源于并行配置。

### 根因确认 [T+15m]

深入分析具体查询和系统配置。检查正在执行的慢查询的执行计划，并核对系统的并行相关参数。

**确认根因**: C1-RC-04
**证据**: 1. 执行 `gsql -d postgres -c 'EXPLAIN (analyze, verbose) SELECT * FROM large_table WHERE ...;'` 在一个典型慢查询上，发现其执行计划使用了 `Gather` 节点，并行度为8。2. 执行 `gsql -d postgres -c 'SHOW max_parallel_workers; SHOW max_parallel_workers_per_gather;'` 发现参数分别设置为32和8。3. 该服务器物理CPU核心数为16。计算潜在并行工作进程数：假设有10个此类查询并发，每个用8个worker，就需要80个并行worker，远超系统可用的32个上限和物理核心数，导致严重的CPU资源超卖和争抢，每个查询都变慢，进而拖垮线程池。

### 修复措施

临时降低并行度以快速恢复业务，长期优化需根据业务负载和硬件资源调整并行策略。

**修复操作**:

- 在业务低峰期，使用 `gsql` 连接数据库，执行 `ALTER SYSTEM SET max_parallel_workers_per_gather = 2;` 和 `ALTER SYSTEM SET max_parallel_workers = 16;` （设置为略低于物理核心数）。
- 执行 `SELECT pg_reload_conf();` 使配置生效（动态参数）。
- 观察监控，确认CPU使用率下降至合理范围（~60%），线程池队列积压消失，应用连接超时告警解除。
- 后续建议：对特定表使用 `ALTER TABLE ... SET (parallel_workers = N);` 进行更精细的控制，并考虑对OLTP和OLAP负载进行实例隔离。
