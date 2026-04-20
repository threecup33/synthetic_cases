# 并行度参数误配引发全表扫描与资源争用，导致关键报表查询大面积超时

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `B1-RC-09_EP-QRY_L4` |
| 生成模式 | direct |
| 根因 | B1-RC-09 — 并行查询配置不当 |
| 表象入口 | OB-004 — 查询响应时间异常升高 |
| 入口组 | EP-QRY |
| 复杂度等级 | L3 (score=11) |
| 链路深度 | 5 |
| 涉及 OB 数 | 7 |
| 误导假设数 | 2 |
| 根因汇聚数 | 2 |

## 环境信息

- 集群类型: 分布式
- 节点数: 6
- 数据库版本: GaussDB 6.0
- 关键配置:
  - `max_connections` = `1000`
  - `shared_buffers` = `32GB`
  - `work_mem` = `64MB`
  - `maintenance_work_mem` = `2GB`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| B1-RC-09 | RC | 并行查询配置不当 | root_cause |
| C1-RC-04 | RC | 不合理并行查询配置 | root_cause |
| OB-003 | OB | 执行计划发生突变 | intermediate |
| OB-016 | OB | CPU使用率持续超过90% | intermediate |
| OB-017 | OB | load average超过CPU核数 | intermediate |
| OB-028 | OB | 磁盘I/O等待率高（await持续高） | intermediate |
| OB-005 | OB | 语句长时间running无进展 | intermediate |
| OB-018 | OB | pg_stat_activity显示大量active查询 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | surface |

### 因果边

- **B1-RC-09** → **OB-003**: 全局并行度参数 `max_parallel_workers_per_gather` 被错误地从0调整为8，导致原本使用索引扫描的查询计划变为并行全表扫描计划。
- **C1-RC-04** → **OB-016**: 大量并发查询都启用了高并行度，导致每个查询启动多个工作进程，CPU核心被大量并行工作进程争抢，整体CPU使用率飙升。
- **OB-003** → **OB-028**: 执行计划从高效的索引扫描变为并行全表扫描，产生了大量随机I/O读取数据页，远超磁盘处理能力，导致磁盘I/O等待队列增长，await指标持续升高。
- **OB-016** → **OB-017**: 大量处于可运行状态的并行工作进程（R状态）在CPU队列中排队等待调度，导致系统负载平均值（load average）持续超过物理CPU核心数。
- **OB-028** → **OB-005**: 查询执行过程中的I/O操作因磁盘高等待而严重阻塞，导致SQL语句长时间处于‘active’状态但无法取得进展，用户感知为查询Hang住。
- **OB-017** → **OB-018**: 高系统负载导致进程上下文切换频繁，每个查询的整体执行时间被拉长，使得 `pg_stat_activity` 视图中积累了大量长时间运行的‘active’查询。
- **OB-005** → **OB-004**: 大量关键业务查询因I/O等待和CPU调度延迟而执行缓慢，平均响应时间从毫秒级骤升至数十秒，触发应用超时告警和用户投诉。
- **OB-018** → **OB-004**: 系统中积压的大量活跃查询相互竞争CPU和I/O资源，形成了资源争用的恶性循环，进一步推高了所有查询的端到端响应时间。

## 误导假设

### 假设 1: B1-RC-01 — 缺少必要索引

- 支持该假设的 OB: OB-003, OB-028
- 排除证据: DBA使用 `\d+ report.report_table` 命令检查表结构，确认查询条件列 `report_date` 和 `user_id` 上存在复合索引 `idx_report_date_user`。通过 `EXPLAIN (ANALYZE, BUFFERS) SELECT ...` 对慢SQL进行测试，强制禁用并行（`SET max_parallel_workers_per_gather = 0;`）后，执行计划立即变回高效的索引扫描，且响应时间恢复正常。这证明索引存在且有效，问题在于优化器在启用并行后未选择索引。

### 假设 2: B1-RC-02 — autoanalyze被禁用或阈值过高致analyze长期未执行

- 支持该假设的 OB: OB-003
- 排除证据: DBA查询 `pg_catalog.pg_stat_user_tables` 视图，确认目标表 `report.report_table` 的 `last_analyze` 和 `last_autoanalyze` 时间均为最近24小时内。同时检查 `pg_catalog.pg_settings` 中 `autovacuum` 和 `autovacuum_analyze_threshold` 相关参数，确认自动分析功能开启且阈值配置合理（例如 `autovacuum_analyze_threshold = 50`）。统计信息是最新的，排除了因统计信息滞后导致计划选择错误的可能。

## 诊断过程

### 告警触发 [T+0m]

DBA收到监控告警，显示核心报表系统的多个查询接口平均响应时间（P99）从平日的200ms内飙升至30秒以上，大量请求超时。应用日志显示超时错误集中发生在针对 `report.report_table` 表的日期范围查询上。

**观察到的现象**: OB-004

### 排查过程 [T+5m]

DBA首先登录问题CN节点，使用gsql连接数据库，检查当前活跃会话和资源使用情况。

**观察到的现象**: OB-005, OB-016, OB-017, OB-018, OB-028

**执行的命令**:

```sql
gsql -d postgres -p 25308 -c "SELECT datname, usename, application_name, state, query, now()-query_start as duration FROM dbe_perf.session WHERE state='active' AND query LIKE '%report_table%' ORDER BY duration DESC LIMIT 10;"
```

```sql
top -n 1 -b | head -20
```

```sql
iostat -x 1 3
```

**关键发现**: 发现大量活跃查询执行时间已超过60秒，语句均为 `SELECT ... FROM report.report_table WHERE report_date BETWEEN ... AND ...`。操作系统层面，CPU使用率高达95%，load average为48（机器为16核）。磁盘 `await` 指标持续在150ms以上，远高于正常的5ms。

**考虑的假设**: B1-RC-01, B1-RC-02
**排除的假设**: B1-RC-01 (通过检查索引和强制禁用并行测试排除), B1-RC-02 (通过检查统计信息更新时间排除)

### 根因确认 [T+25m]

在排除索引和统计信息问题后，DBA开始分析查询执行计划。发现这些慢查询的执行计划都使用了并行扫描。进一步检查数据库参数，并与历史配置备份对比。

**确认根因**: B1-RC-09, C1-RC-04
**证据**: 1. 执行 `SHOW max_parallel_workers_per_gather;` 显示值为 `8`。对比变更记录，发现一天前的一次“性能调优”操作中，该参数被从 `0` 修改为 `8`。
2. 对慢SQL执行 `EXPLAIN (ANALYZE, COSTS OFF, TIMING OFF) SELECT ...`，计划显示为 `Parallel Seq Scan on report_table`，并行工作进程数为8。而该表数据量达数十亿，并行全表扫描产生了海量随机I/O。
3. 同时，`max_parallel_workers` 参数设置较大，导致系统允许的并行工作进程总数很高，大量并发查询都试图启动并行进程，瞬间耗尽了CPU资源，并与I/O等待相互叠加恶化。这证实了并行查询配置不当(B1-RC-09)及不合理并行查询配置(C1-RC-04)是共同根因。

### 修复措施

立即在业务低峰期，分两步调整参数，并优化特定查询。

**修复操作**:

- 1. 在CN节点上执行 `gs_guc reload -Z coordinator -N all -I all -c 'max_parallel_workers_per_gather=2'`，将全局并行度大幅降低。
- 2. 对于特定的报表查询，在应用SQL中增加 `/*+ no_parallel(report_table) */` 的HINT，强制其不使用并行计划。
- 3. 建立配置变更评审流程，禁止在未进行充分测试的情况下修改生产库关键优化器参数。
