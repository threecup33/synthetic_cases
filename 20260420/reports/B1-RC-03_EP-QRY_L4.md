# 因autovacuum配置不当与写入压力共同导致死元组膨胀，引发查询全表扫描与锁等待的复合性能故障

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `B1-RC-03_EP-QRY_L4` |
| 生成模式 | direct |
| 根因 | B1-RC-03 — autovacuum被禁用或配置不当 |
| 表象入口 | OB-004 — 查询响应时间异常升高 |
| 入口组 | EP-QRY |
| 复杂度等级 | L3 (score=11) |
| 链路深度 | 5 |
| 涉及 OB 数 | 7 |
| 误导假设数 | 2 |
| 根因汇聚数 | 2 |

## 环境信息

- 集群类型: 主备
- 节点数: 3
- 数据库版本: openGauss 5.0.0
- 关键配置:
  - `autovacuum_max_workers` = `1`
  - `autovacuum_vacuum_cost_limit` = `100`
  - `maintenance_work_mem` = `64MB`
  - `lock_timeout` = `30s`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| B1-RC-03 | RC | autovacuum被禁用或配置不当 | root_cause |
| B1-RC-06 | RC | autovacuum清理速率追不上写入产生死元组速率 | root_cause |
| OB-007 | OB | 死元组比例超过阈值 | intermediate |
| OB-009 | OB | autovacuum进程等待锁 | intermediate |
| OB-010 | OB | 锁等待出现 | intermediate |
| OB-012 | OB | 锁等待时间超过lock_timeout | intermediate |
| OB-005 | OB | 语句长时间running无进展 | intermediate |
| OB-001 | OB | 全表扫描（Seq Scan） | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | surface |

### 因果边

- **B1-RC-03** → **OB-007**: autovacuum被禁用或配置不当（如autovacuum_max_workers=0），导致死元组无法被自动清理，在表中持续累积，死元组比例迅速超过阈值。
- **B1-RC-06** → **OB-007**: 业务写入量巨大，即使autovacuum开启，其配置的清理速率（如autovacuum_vacuum_cost_limit过低）也远低于死元组的产生速率，导致死元组比例持续增长超过阈值。
- **OB-007** → **OB-001**: 表中死元组比例过高，导致优化器估算的行数严重失真，原本应走索引的查询误判为全表扫描代价更低，从而选择了低效的全表扫描执行计划。
- **OB-001** → **OB-005**: 全表扫描需要读取大量数据页（包括大量无用的死元组），导致查询执行时间极长，在pg_stat_activity中表现为语句长时间处于running状态，无进展。
- **OB-005** → **OB-004**: 大量查询长时间running，阻塞了后续请求的处理，导致应用端感知到的查询响应时间（P99/P999）异常升高，触发应用超时告警。
- **OB-007** → **OB-009**: 当死元组比例超过阈值后，autovacuum进程被触发尝试清理，但在清理过程中需要获取AccessExclusiveLock或ShareUpdateExclusiveLock，可能与业务DML操作产生锁冲突，导致autovacuum进程进入等待状态。
- **OB-009** → **OB-010**: autovacuum进程等待锁，意味着存在锁持有者（通常是业务长事务或DDL），这会在pg_locks和pg_stat_activity中表现为锁等待链。
- **OB-010** → **OB-012**: 锁等待链中的阻塞事务长时间未提交，导致被阻塞的查询等待锁的时间超过了数据库配置的lock_timeout参数，最终查询被取消并报错。

## 误导假设

### 假设 1: B1-RC-01 — 缺少必要索引

- 支持该假设的 OB: OB-001, OB-004
- 排除证据: DBA通过gsql连接数据库，使用`\d+`命令检查了响应慢的核心业务表，确认相关查询字段上已存在B-tree索引。进一步使用`EXPLAIN (ANALYZE, BUFFERS)`分析慢查询，发现执行计划中确实显示了索引扫描（Index Scan）选项，但优化器因估算行数错误（n_live_tup与n_dead_tup比例失衡）而选择了全表扫描，排除了索引缺失的可能性。

### 假设 2: B1-RC-02 — autoanalyze被禁用或阈值过高致analyze长期未执行

- 支持该假设的 OB: OB-001, OB-003
- 排除证据: DBA查询`pg_catalog.pg_settings`视图，确认`autovacuum`和`autoanalyze`参数均为`on`。检查`dbe_perf.statement`视图，发现近期有`ANALYZE`操作的记录。进一步查询`pg_catalog.pg_stat_all_tables`，确认核心业务表的`last_analyze`和`last_autoanalyze`时间均在最近几小时内，统计信息是新鲜的。因此，统计信息滞后不是根本原因。

## 诊断过程

### 告警触发 [T+0m]

DBA收到应用监控告警，显示核心交易查询的P99响应时间从平时的50ms飙升至5秒以上，大量请求超时。通过gsql连接主库，在`dbe_perf.session_history`中观察到大量`active`状态的查询执行时间异常长。

**观察到的现象**: OB-004

### 排查过程 [T+15m]

DBA首先怀疑是索引或统计信息问题。检查了表结构和索引，确认索引存在。检查统计信息更新时间，发现是新鲜的，排除了B1-RC-01和B1-RC-02。接着分析具体慢查询的执行计划，发现大量查询由索引扫描突变为全表扫描（Seq Scan）。同时，在`pg_catalog.pg_stat_activity`中观察到有`autovacuum`进程处于`waiting`状态，且存在锁等待链，部分业务查询因等待锁超时（lock_timeout）而失败。

**观察到的现象**: OB-001, OB-003, OB-009, OB-010, OB-012

**执行的命令**:

```sql
gsql -d postgres -c "\d+ core_transaction_table"
```

```sql
gsql -d postgres -c "EXPLAIN (ANALYZE, BUFFERS) SELECT * FROM core_transaction_table WHERE tx_date > '2023-12-01';"
```

```sql
gsql -d postgres -c "SELECT schemaname, relname, last_analyze, last_autoanalyze FROM pg_catalog.pg_stat_all_tables WHERE relname = 'core_transaction_table';"
```

```sql
gsql -d postgres -c "SELECT pid, usename, query, wait_event_type, wait_event, state FROM dbe_perf.session WHERE wait_event_type = 'Lock';"
```

```sql
gsql -d postgres -c "SELECT * FROM pg_catalog.pg_locks WHERE granted = false;"
```

**关键发现**: 1. 核心表存在索引，统计信息新鲜。2. 慢查询执行计划显示全表扫描（OB-001）。3. 存在autovacuum进程等待锁（OB-009）和业务查询锁等待超时（OB-012）。

**考虑的假设**: B1-RC-01, B1-RC-02, B1-RC-03, B3-RC-01
**排除的假设**: B1-RC-01 (索引存在且有效), B1-RC-02 (统计信息更新时间正常)

### 根因确认 [T+45m]

DBA深入调查表膨胀和autovacuum状态。查询核心表的死元组比例，发现高达70%。检查autovacuum相关配置参数，发现`autovacuum_max_workers`被误设为1，`autovacuum_vacuum_cost_limit`仅为100（默认值200）。同时，监控显示该表近期有爆发式数据写入。这两个因素共同导致死元组清理速度严重落后于产生速度。

**确认根因**: B1-RC-03, B1-RC-06
**证据**: 1. `gsql -d postgres -c "SELECT schemaname, relname, n_live_tup, n_dead_tup, round(n_dead_tup::numeric/(n_live_tup+n_dead_tup),2) as dead_ratio FROM pg_catalog.pg_stat_all_tables WHERE relname = 'core_transaction_table';"` 结果显示dead_ratio=0.70。2. `gsql -d postgres -c "SHOW autovacuum_max_workers; SHOW autovacuum_vacuum_cost_limit;"` 结果显示分别为1和100。3. 业务日志确认在故障前有批量数据导入作业。

### 修复措施

临时措施：在业务低峰期，对核心业务表执行手动VACUUM ANALYZE，并kill阻塞autovacuum的长事务。根本解决：调整autovacuum配置参数，增加worker数量和提高清理成本限制，并优化批量导入作业，分批提交。

**修复操作**:

- gsql -d postgres -c "VACUUM (VERBOSE, ANALYZE) core_transaction_table;"
- gsql -d postgres -c "SELECT pg_terminate_backend(pid) FROM pg_catalog.pg_stat_activity WHERE state = 'idle in transaction' AND xact_start < now() - interval '1 hour';"
- 修改postgresql.conf: autovacuum_max_workers=3, autovacuum_vacuum_cost_limit=1000，并执行`gs_ctl reload`
