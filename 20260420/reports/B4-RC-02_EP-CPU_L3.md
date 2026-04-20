# 报表查询性能退化致线程池耗尽引发CPU告警

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `B4-RC-02_EP-CPU_L3` |
| 生成模式 | direct |
| 根因 | B4-RC-02 — 大量慢查询长期占用线程 |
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
  - `thread_pool_size` = `64`
  - `max_connections` = `1000`
  - `work_mem` = `64MB`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| B4-RC-02 | RC | 大量慢查询长期占用线程 | root_cause |
| OB-005 | OB | 语句长时间running无进展 | intermediate |
| OB-015 | OB | 活跃线程数达到配置上限 | intermediate |
| OB-014 | OB | 线程池队列积压 | intermediate |
| OB-017 | OB | load average超过CPU核数 | intermediate |
| OB-016 | OB | CPU使用率持续超过90% | surface |

### 因果边

- **B4-RC-02** → **OB-005**: 多个复杂报表查询因缺少索引和统计信息滞后，执行计划不佳，导致查询执行时间极长，长时间处于running状态。
- **OB-005** → **OB-015**: 这些长时间运行的慢查询持续占用数据库服务线程，导致活跃线程数长时间维持在配置的最大值，新连接无法立即获得服务线程。
- **OB-015** → **OB-014**: 由于活跃线程数已达上限，新到达的客户端连接请求无法立即分配到服务线程，只能在操作系统层面的连接队列和数据库线程池队列中积压等待。
- **OB-014** → **OB-017**: 大量积压的连接请求和等待调度的任务导致操作系统进程队列长度（load average）持续上升，超过了服务器的CPU核心数，表明系统资源严重过载。
- **OB-017** → **OB-016**: 高负载的进程队列导致CPU调度器频繁进行上下文切换，同时那些正在执行的慢查询本身也在持续消耗CPU进行全表扫描和排序计算，最终使得整体CPU使用率持续超过90%。

## 误导假设

### 假设 1: B4-RC-01 — 线程池大小配置不足

- 支持该假设的 OB: OB-015, OB-014
- 排除证据: 通过查询系统视图 `dbe_perf.global_threadpool_status` 和配置文件，确认 `thread_pool_size` 配置为64，与当前业务高峰期的预期并发量（约50个活跃会话）匹配，且历史运行正常。问题出现时活跃线程数达到上限是结果而非原因，根本原因是线程被慢查询长期占用无法释放。

## 诊断过程

### 告警触发 [T+0m]

监控平台触发CPU使用率持续超过95%的告警，告警持续15分钟未恢复。通过操作系统 `top` 命令确认，`gaussdb` 进程的CPU占用率极高。

**观察到的现象**: OB-016

### 排查过程 [T+5m]

登录到告警的CN节点，首先检查系统负载和数据库连接状态。

**观察到的现象**: OB-017, OB-018

**执行的命令**:

```sql
uptime
```

```sql
gsql -d postgres -c "SELECT count(*), state FROM dbe_perf.session_statistics GROUP BY state;"
```

**关键发现**: 系统 load average 达到 48（机器为32核）。数据库中有超过40个会话处于 `active` 状态。

**考虑的假设**: B4-RC-01, C1-RC-01
**排除的假设**: C1-RC-01：虽然CPU高，但 `pg_stat_activity` 显示并非大量简单查询，而是少量复杂查询。

### 排查过程 [T+15m]

深入检查线程池状态和具体运行的SQL。怀疑线程池配置不足或存在慢查询。

**观察到的现象**: OB-015, OB-014, OB-005

**执行的命令**:

```sql
gsql -d postgres -c "SELECT * FROM dbe_perf.global_threadpool_status;"
```

```sql
gsql -d postgres -c "SELECT pid, query_start, state, query, application_name FROM dbe_perf.session_statistics WHERE state = 'active' ORDER BY query_start LIMIT 10;"
```

```sql
gsql -d postgres -c "SELECT wait_status, count(*) FROM dbe_perf.wait_events GROUP BY wait_status;"
```

**关键发现**: `global_threadpool_status` 显示 `active_thread_count` 为64（等于 `thread_pool_size`），`waiting_task_count` 积压了20+。活跃的SQL均为来自BI系统的多表关联报表查询，已运行超过10分钟。等待事件主要为 `CPU` 和 `DataFileRead`，无明显锁等待。

**考虑的假设**: B4-RC-01, B4-RC-02, B1-RC-01
**排除的假设**: B4-RC-01：配置检查后排除，见 red_herrings。

### 根因确认 [T+30m]

分析慢查询的执行计划，确认性能退化根源。

**执行的命令**:

```sql
gsql -d postgres -c "EXPLAIN (ANALYZE, BUFFERS) \"其中一个运行中的慢SQL\";"
```

```sql
gsql -d postgres -c "SELECT schemaname, tablename, last_analyze, n_mod_since_analyze FROM pg_stat_all_tables WHERE schemaname NOT LIKE 'pg_%' AND n_mod_since_analyze > 1000000;"
```

**确认根因**: B4-RC-02
**证据**: 执行计划显示关键大表发生了全表扫描（Seq Scan），且 `dbe_perf.statement` 中该SQL历史平均执行时间为2分钟，现在超过15分钟仍未完成。检查 `pg_stat_all_tables` 发现相关表自上次 `analyze` 后修改了大量数据（`n_mod_since_analyze` 数值巨大），导致优化器使用的统计信息严重过时，选择了错误的执行计划。大量此类慢查询并发执行，每个都长时间占用一个服务线程，导致线程池被耗尽，进而引发队列积压、负载飙升和CPU饱和。

### 修复措施

采取紧急措施缓解并根治问题。

**修复操作**:

- 1. 紧急终止部分最耗资源的慢查询会话：`SELECT pg_terminate_backend(pid) FROM ...`。
- 2. 对关键业务表立即执行手动分析更新统计信息：`ANALYZE VERBOSE schema_name.table_name;`。
- 3. 优化 `autovacuum` 和 `autoanalyze` 相关参数（`autovacuum_analyze_threshold`, `autovacuum_analyze_scale_factor`），针对大表设置更激进的阈值。
- 4. 与开发团队 review 报表SQL，对缺少索引的列创建合适索引。
- 5. 考虑为BI查询设置资源组（Resource Group）进行隔离和限制。
