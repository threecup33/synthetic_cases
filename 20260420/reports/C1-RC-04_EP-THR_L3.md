# 高并行度查询配置不当引发线程池队列积压

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `C1-RC-04_EP-THR_L3` |
| 生成模式 | direct |
| 根因 | C1-RC-04 — 不合理并行查询配置 |
| 表象入口 | OB-014 — 线程池队列积压 |
| 入口组 | EP-THR |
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
  - `max_connections` = `1000`
  - `thread_pool_attr` = `'16,128,(nobind)'`
  - `max_parallel_workers` = `64`
  - `max_parallel_workers_per_gather` = `16`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| C1-RC-04 | RC | 不合理并行查询配置 | root_cause |
| OB-016 | OB | CPU使用率持续超过90% | intermediate |
| OB-017 | OB | load average超过CPU核数 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | intermediate |
| OB-005 | OB | 语句长时间running无进展 | intermediate |
| OB-014 | OB | 线程池队列积压 | surface |

### 因果边

- **C1-RC-04** → **OB-016**: 多个查询被配置为高并行度（max_parallel_workers_per_gather），每个查询启动大量并行工作进程，这些进程同时竞争CPU资源，导致系统整体CPU使用率持续处于高位。
- **OB-016** → **OB-017**: 高CPU使用率导致大量进程处于可运行状态（R状态），操作系统调度队列变长，系统负载平均值（load average）因此持续超过物理CPU核心数。
- **OB-017** → **OB-004**: 高系统负载导致CPU资源严重争抢，每个查询（包括其并行工作进程）获得的时间片减少，执行速度变慢，整体查询响应时间显著升高。
- **OB-004** → **OB-005**: 查询响应时间变慢，导致单个查询在数据库会话中保持“active”状态的时间延长，从外部观察表现为语句长时间处于running状态且无进展。
- **OB-005** → **OB-014**: 大量长时间运行的查询占用了线程池中几乎所有的工作线程，导致新到达的查询请求无法立即分配到工作线程，只能在队列中等待，形成线程池队列积压。

## 误导假设

### 假设 1: C1-RC-01 — 大量并发全表扫描

- 支持该假设的 OB: OB-016, OB-017, OB-004
- 排除证据: 通过查询 `dbe_perf.statement` 视图，发现高CPU消耗的SQL语句执行计划中并非全是Seq Scan，且 `pg_stat_user_tables` 显示相关表的 `seq_scan` 计数在告警期间并未出现异常突增。同时，检查 `pg_stat_activity` 中活跃会话的 `wait_event_type` 和 `wait_event`，并未发现大量'I/O'等待，排除了大量全表扫描导致I/O瓶颈进而引发CPU空闲等待的假设。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发告警，显示应用连接数据库时出现大量连接超时。通过gsql连接CN节点，查询 `pg_stat_activity` 发现大量会话状态为‘active’，但新连接请求在排队。检查线程池状态，发现工作线程全忙，队列中有大量等待请求。

**观察到的现象**: OB-014

### 排查过程 [T+5m]

首先检查系统资源。使用top命令发现数据库节点CPU使用率持续在95%以上，load average达到48（服务器为16核）。初步怀疑是大量计算密集型操作。检查 `pg_stat_activity`，发现大量长时间运行的复杂分析型查询。

**观察到的现象**: OB-016, OB-017, OB-018

**执行的命令**:

```sql
top -H -p `head -1 /proc/`pidof gaussdb`/task/ | cut -d' ' -f2`
```

```sql
gsql -p 25308 -d postgres -c "SELECT count(*), state FROM pg_stat_activity WHERE pid != pg_backend_pid() GROUP BY state;"
```

**关键发现**: CPU使用率极高，load average远超核数。数据库活动会话数接近配置上限，且大部分为active状态。

**考虑的假设**: C1-RC-01, C1-RC-04
**排除的假设**: C1-RC-01：通过检查执行计划和I/O等待事件，未发现全表扫描异常激增的证据。

### 根因确认 [T+20m]

深入分析高CPU消耗的SQL。通过 `dbe_perf.statement` 视图找到消耗资源最多的TOP SQL。发现这些SQL都涉及大表关联和聚合，且执行计划显示使用了高并行度（Gather Motion下有大量Workers）。检查数据库参数，发现 `max_parallel_workers_per_gather` 被全局设置为16，而 `max_parallel_workers` 为64。当多个此类查询并发执行时，瞬间创建的并行工作进程数（16 * 并发数）可能超过 `max_parallel_workers`，导致部分查询的并行度被动态降低，但已启动的大量进程仍持续消耗CPU。同时，高并发下，这些并行进程争抢CPU，导致每个查询的完成时间都变长，进而占满线程池。

**确认根因**: C1-RC-04
**证据**: 1. `EXPLAIN (VERBOSE, COSTS OFF) ` 显示问题SQL的执行计划中 `Workers Planned: 16`。2. 查询 `SELECT name, setting FROM pg_settings WHERE name LIKE '%parallel%';` 确认 `max_parallel_workers_per_gather=16`, `max_parallel_workers=64`。3. 在问题时段，通过 `SELECT count(*) FROM pg_stat_activity WHERE backend_type LIKE 'Parallel Worker';` 观察到并行工作进程数经常接近64的上限。4. 临时将 `max_parallel_workers_per_gather` 降为4后，CPU使用率和线程池队列积压现象迅速缓解。

### 修复措施

根本原因是全局并行度参数设置过高，未考虑业务查询并发场景下的总工作进程数限制和CPU资源容量。

**修复操作**:

- 1. 在业务低峰期，通过gsql连接，使用 `ALTER SYSTEM SET max_parallel_workers_per_gather = 4;` 全局调低并行度。
- 2. 对于特定的、确实需要高并行度的大查询，在应用层使用 `SET max_parallel_workers_per_gather = N;` 在会话级进行临时设置。
- 3. 评估服务器CPU资源，并考虑将 `max_parallel_workers` 参数与 `thread_pool_attr` 中的工作线程数进行协同规划。
- 4. 建议对核心分析SQL进行性能优化，考虑使用物化视图或优化查询写法，减少对高并行度的依赖。
