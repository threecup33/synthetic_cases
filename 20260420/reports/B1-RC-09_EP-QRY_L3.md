# 并行度配置过高引发CPU争抢与I/O等待，导致关键报表查询超时

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `B1-RC-09_EP-QRY_L3` |
| 生成模式 | direct |
| 根因 | B1-RC-09 — 并行查询配置不当 |
| 表象入口 | OB-004 — 查询响应时间异常升高 |
| 入口组 | EP-QRY |
| 复杂度等级 | L2 (score=7) |
| 链路深度 | 4 |
| 涉及 OB 数 | 5 |
| 误导假设数 | 1 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 主备
- 节点数: 2
- 数据库版本: openGauss 5.0.0
- 关键配置:
  - `max_parallel_workers_per_gather` = `8`
  - `max_worker_processes` = `128`
  - `cpu_cores` = `16`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| B1-RC-09 | RC | 并行查询配置不当 | root_cause |
| OB-016 | OB | CPU使用率持续超过90% | intermediate |
| OB-017 | OB | load average超过CPU核数 | intermediate |
| OB-028 | OB | 磁盘I/O等待率高（await持续高） | intermediate |
| OB-002 | OB | 磁盘排序/Hash溢出（temp files生成） | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | surface |

### 因果边

- **B1-RC-09** → **OB-016**: max_parallel_workers_per_gather 被错误设置为 8，而系统总CPU核数为16。当多个复杂查询同时触发并行执行时，会创建大量并行工作进程，导致CPU资源被瞬间耗尽，使用率持续超过90%。
- **B1-RC-09** → **OB-017**: 大量并行工作进程争抢CPU资源，导致大量进程处于可运行状态但无法立即获得CPU时间片，系统负载队列长度激增，load average远超CPU核数。
- **OB-016** → **OB-028**: CPU资源被并行查询进程完全占用，导致处理I/O中断和调度I/O请求的系统进程（如ksoftirqd）无法获得足够CPU时间，磁盘I/O请求排队等待处理时间变长，表现为iostat中await指标持续升高。
- **OB-028** → **OB-002**: 高I/O等待延迟导致原本可以在内存中完成的排序和Hash操作，因等待数据页读取或临时文件写入而超时，被迫将中间结果写入磁盘临时文件（temp files），引发大量磁盘I/O。
- **OB-002** → **OB-004**: 查询执行过程中产生大量临时文件并进行磁盘I/O，严重拖慢了查询处理速度，导致单个查询的响应时间从毫秒级增长到数十秒甚至分钟级，整体查询性能显著退化。

## 误导假设

### 假设 1: B1-RC-01 — 缺少必要索引

- 支持该假设的 OB: OB-004
- 排除证据: DBA使用 `gsql -d postgres -c "EXPLAIN (ANALYZE, BUFFERS) SELECT * FROM large_table WHERE create_date > '2024-01-01';"` 检查慢查询执行计划。计划显示查询使用了在 `create_date` 字段上的索引进行索引扫描（Index Scan），而非全表扫描（Seq Scan）。同时，查询 `pg_stat_all_indexes` 确认该索引的 `idx_scan` 计数在增长，证明索引被有效使用，排除了缺少索引导致全表扫描的假设。

## 诊断过程

### 告警触发 [T+0m]

DBA收到应用告警，核心业务报表系统的几个关键聚合查询响应时间从平时的2-3秒激增至超过60秒，触发应用侧超时，用户无法查看报表。通过监控系统查看数据库概览，发现Primary节点查询平均响应时间曲线出现尖峰。

**观察到的现象**: OB-004

### 排查过程 [T+5m]

DBA首先登录Primary节点，检查当前活动会话和资源使用情况。初步怀疑是索引失效或统计信息过时。

**观察到的现象**: OB-005, OB-016, OB-017, OB-028

**执行的命令**:

```sql
gsql -d postgres -c "SELECT pid, query_start, state, query FROM pg_stat_activity WHERE state = 'active' AND query NOT LIKE '%pg_stat_activity%' ORDER BY query_start;"
```

```sql
gsql -d postgres -c "EXPLAIN (ANALYZE, BUFFERS) SELECT * FROM large_table WHERE create_date > '2024-01-01';"
```

```sql
gsql -d postgres -c "SELECT schemaname, relname, indexrelname, idx_scan FROM pg_stat_all_indexes WHERE relname = 'large_table';"
```

```sql
top -b -n 1 | head -20
```

```sql
iostat -x 1 5
```

**关键发现**: 1. `pg_stat_activity` 显示有多个相同的报表查询处于 'active' 状态，已运行较长时间。2. 对慢查询进行 `EXPLAIN` 分析，执行计划显示使用了索引扫描，并非全表扫描，且计划中出现了 `Gather` 和多个 `Parallel Seq Scan` 节点，并行工作进程数为8。3. `top` 命令显示 `gaussdb` 进程的CPU使用率接近800%（16核系统），`load average` 高达25。4. `iostat` 显示数据盘 (`/dev/vdb`) 的 `await` 指标持续在100ms以上，远高于正常的5-10ms。

**考虑的假设**: B1-RC-01
**排除的假设**: B1-RC-01。执行计划确认查询使用了索引，`pg_stat_all_indexes` 也显示索引被使用，因此排除缺少索引的假设。

### 根因确认 [T+20m]

排除索引问题后，DBA将注意力转向异常的CPU使用率、高负载和高I/O等待。检查数据库参数配置，并分析临时文件生成情况。

**确认根因**: B1-RC-09
**证据**: 1. 执行 `gsql -d postgres -c 'SHOW max_parallel_workers_per_gather;'`，结果显示为 `8`。2. 检查系统CPU核数：`lscpu | grep '^CPU(s):'` 显示为16。这意味着单个查询最多可启动8个并行进程。当多个此类查询并发时，并行进程数可能超过物理核数，引发严重争抢。3. 查询 `dbe_perf.session_stat_activity` 和 `pg_stat_database` 确认并发报表查询数量约为4-5个。4. 检查临时文件：`gsql -d postgres -c "SELECT datname, temp_files, temp_bytes FROM pg_stat_database WHERE datname = 'report_db';"` 发现 `temp_bytes` 在故障期间急剧增长。结合 `iostat` 高 `await`，表明CPU争抢导致I/O处理延迟，进而引发更多的磁盘排序（临时文件）。所有现象链最终指向 `max_parallel_workers_per_gather` 设置过高。

### 修复措施

临时降低并行度以快速恢复业务，后续根据硬件资源和负载模式进行优化。

**修复操作**:

- 在业务低峰期，使用 gsql 连接数据库，执行：`ALTER SYSTEM SET max_parallel_workers_per_gather TO 2;`
- 执行 `SELECT pg_reload_conf();` 使配置生效（无需重启）。
- 监控查询响应时间、CPU使用率和负载，确认已恢复正常水平。
- 制定长期优化方案：根据测试，将 `max_parallel_workers_per_gather` 设置为4（约为CPU核数的1/4），并考虑对特定非常庞大的表使用 `ALTER TABLE ... SET (parallel_workers = N)` 进行表级控制。
