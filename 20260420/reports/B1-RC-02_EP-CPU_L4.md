# 核心交易表统计信息滞后与高并发共同导致CPU持续饱和

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `B1-RC-02_EP-CPU_L4` |
| 生成模式 | direct |
| 根因 | B1-RC-02 — autoanalyze被禁用或阈值过高致analyze长期未执行 |
| 表象入口 | OB-016 — CPU使用率持续超过90% |
| 入口组 | EP-CPU |
| 复杂度等级 | L3 (score=11) |
| 链路深度 | 5 |
| 涉及 OB 数 | 7 |
| 误导假设数 | 2 |
| 根因汇聚数 | 2 |

## 环境信息

- 集群类型: 主备
- 节点数: 2
- 数据库版本: openGauss 5.0.0
- 关键配置:
  - `max_connections` = `500`
  - `autovacuum_analyze_threshold` = `1000000`
  - `autovacuum_analyze_scale_factor` = `0.1`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| B1-RC-02 | RC | autoanalyze被禁用或阈值过高致analyze长期未执行 | root_cause |
| B1-RC-10 | RC | 连接数过高致资源争抢 | root_cause |
| OB-006 | OB | 统计信息严重滞后 | intermediate |
| OB-003 | OB | 执行计划发生突变 | intermediate |
| OB-001 | OB | 全表扫描（Seq Scan） | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | intermediate |
| OB-018 | OB | pg_stat_activity显示大量active查询 | intermediate |
| OB-017 | OB | load average超过CPU核数 | intermediate |
| OB-016 | OB | CPU使用率持续超过90% | surface |

### 因果边

- **B1-RC-02** → **OB-006**: autoanalyze被禁用，且手动analyze阈值设置过高（autovacuum_analyze_threshold=1000000），导致表数据变化量未达到触发阈值，统计信息长期未更新。
- **OB-006** → **OB-003**: 优化器基于过时、不准确的统计信息（如行数、数据分布）生成执行计划，导致计划选择错误，原本应走索引的查询选择了全表扫描。
- **OB-003** → **OB-001**: 错误的执行计划导致大量本该使用索引的查询转为对核心业务表进行全表扫描，消耗大量CPU和I/O资源。
- **B1-RC-10** → **OB-018**: 应用连接池配置过大（max_connections=500），业务高峰时段并发连接数激增，pg_stat_activity中显示大量活跃查询。
- **OB-018** → **OB-017**: 大量并发查询（包括全表扫描）在操作系统层面创建了远超CPU核心数的可运行进程/线程，导致系统负载平均值(load average)持续高于CPU核数。
- **OB-001** → **OB-004**: 全表扫描需要顺序读取大量数据页，处理时间远高于索引扫描，导致单个查询响应时间显著升高。
- **OB-004** → **OB-017**: 大量慢查询（响应时间升高）长时间占用CPU资源，导致系统进程队列持续积压，进一步推高load average。
- **OB-017** → **OB-016**: 高负载意味着大量进程在CPU就绪队列中等待调度，CPU需要频繁进行上下文切换和处理计算密集型任务（如全表扫描的数据处理），导致用户态CPU使用率持续超过90%。

## 误导假设

### 假设 1: B1-RC-01 — 缺少必要索引

- 支持该假设的 OB: OB-001, OB-004
- 排除证据: 通过 gsql 连接数据库，使用 `\d+ core_order_table` 命令检查核心业务表结构，确认表上已存在针对查询条件列（`order_date`, `customer_id`）的复合索引。进一步使用 `EXPLAIN (ANALYZE, BUFFERS) SELECT ...` 对慢SQL进行模拟，发现优化器在计划中评估了索引成本但最终未选择索引，指向统计信息问题而非索引缺失。

### 假设 2: B1-RC-03 — autovacuum被禁用或配置不当

- 支持该假设的 OB: OB-006
- 排除证据: 检查 `postgresql.conf` 配置文件，确认 `autovacuum=on`。查询 `pg_stat_all_tables` 视图，发现 `n_dead_tup` 值正常，`last_vacuum` 和 `last_autovacuum` 时间较近，说明autovacuum进程在正常运行并清理死元组。问题聚焦于 `last_analyze` 和 `last_autoanalyze` 时间戳，发现它们已是数天前，与表数据频繁更新不匹配，从而将怀疑目标从autovacuum清理功能转向autoanalyze分析功能。

## 诊断过程

### 告警触发 [T+0m]

监控平台触发CPU使用率持续超过95%的告警，持续时间超过15分钟。同时伴随业务侧反馈交易查询接口响应缓慢。

**观察到的现象**: OB-016

### 排查过程 [T+5m]

登录主库节点，首先使用操作系统命令 top 和 iostat 确认CPU和I/O状态。随后使用 gsql 连接数据库，检查当前活动会话和慢查询。

**观察到的现象**: OB-017, OB-018, OB-004

**执行的命令**:

```sql
top -c -b -n 1 | head -20
```

```sql
iostat -x 1 3
```

```sql
gsql -d postgres -c "SELECT pid, query_start, state, query FROM pg_stat_activity WHERE state='active' ORDER BY query_start;"
```

```sql
gsql -d postgres -c "SELECT query, calls, total_time, rows FROM dbe_perf.statement_history WHERE dbname='biz_db' ORDER BY total_time DESC LIMIT 10;"
```

**关键发现**: 1. OS层面 load average 达到 48（机器为32核）。2. `pg_stat_activity` 显示大量活跃查询，状态为‘active’，查询内容多为对 `core_order_table` 的查询。3. `dbe_perf.statement_history` 显示多条相同模式的查询总耗时和平均耗时较历史基线飙升数倍。

**考虑的假设**: B1-RC-01, B1-RC-03, B1-RC-10
**排除的假设**: B1-RC-01 (通过检查表索引结构排除), B1-RC-03 (通过检查autovacuum运行状态和配置排除)

### 根因确认 [T+25m]

聚焦于为何优化器放弃索引选择全表扫描。检查问题表的统计信息更新情况以及数据库相关配置参数。

**确认根因**: B1-RC-02, B1-RC-10
**证据**: 1. 执行 `SELECT schemaname, tablename, last_analyze, last_autoanalyze, n_mod_since_analyze FROM pg_stat_all_tables WHERE tablename = 'core_order_table';` 发现 `last_autoanalyze` 为3天前，而 `n_mod_since_analyze` 已超过120万行。2. 检查参数 `SHOW autovacuum_analyze_threshold;` 显示为 1000000。由于该表单日增量约50万行，`n_mod_since_analyze` 需累积超过100万才触发autoanalyze，导致统计信息更新严重滞后。3. 同时，`SHOW max_connections;` 为500，结合业务监控确认当时活跃连接数超300，加剧了资源争抢。两个根因共同作用：陈旧的统计信息导致大量低效全表扫描，高并发则放大了这些低效查询对CPU资源的消耗。

### 修复措施

立即手动更新统计信息以快速恢复，随后调整自动分析策略，并评估连接池配置。

**修复操作**:

- 1. 在业务低峰期，对 `core_order_table` 执行 `ANALYZE VERBOSE core_order_table;`。
- 2. 动态调整参数：`gs_guc reload -D /gaussdb/data/dn1 -c 'autovacuum_analyze_threshold=50000'` 并修改 `postgresql.conf` 永久生效。
- 3. 建议应用团队评估并优化连接池配置，降低 `max_connections` 至合理水平（如200）。
- 4. 将核心业务表加入监控，定期检查 `n_mod_since_analyze` 与统计信息新鲜度。
