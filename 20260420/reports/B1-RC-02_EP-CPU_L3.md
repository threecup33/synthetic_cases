# 因autoanalyze阈值过高导致统计信息滞后，引发全表扫描和CPU饱和

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `B1-RC-02_EP-CPU_L3` |
| 生成模式 | direct |
| 根因 | B1-RC-02 — autoanalyze被禁用或阈值过高致analyze长期未执行 |
| 表象入口 | OB-016 — CPU使用率持续超过90% |
| 入口组 | EP-CPU |
| 复杂度等级 | L2 (score=7) |
| 链路深度 | 4 |
| 涉及 OB 数 | 5 |
| 误导假设数 | 1 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 主备
- 节点数: 3
- 数据库版本: openGauss 5.0.0
- 关键配置:
  - `autovacuum` = `on`
  - `autovacuum_analyze_threshold` = `10000`
  - `autovacuum_analyze_scale_factor` = `0.2`
  - `shared_buffers` = `32GB`
  - `work_mem` = `64MB`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| B1-RC-02 | RC | autoanalyze被禁用或阈值过高致analyze长期未执行 | root_cause |
| OB-006 | OB | 统计信息严重滞后 | intermediate |
| OB-003 | OB | 执行计划发生突变 | intermediate |
| OB-001 | OB | 全表扫描（Seq Scan） | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | intermediate |
| OB-016 | OB | CPU使用率持续超过90% | surface |

### 因果边

- **B1-RC-02** → **OB-006**: autoanalyze被禁用或触发阈值（autovacuum_analyze_threshold）设置过高，导致表数据发生大量变更后，系统未能自动触发ANALYZE操作，表的统计信息无法更新，严重滞后于真实数据分布。
- **OB-006** → **OB-003**: 优化器在生成执行计划时，依赖过时且不准确的统计信息（如行数、数据分布直方图），导致其错误地低估了某些查询条件的过滤性，从而选择了错误的执行计划。
- **OB-003** → **OB-001**: 错误的执行计划导致原本应使用高效索引扫描的查询，变成了对全表数据的顺序扫描（Seq Scan），以读取远多于实际需要的数据行。
- **OB-001** → **OB-004**: 全表扫描需要从磁盘读取大量数据页到内存并进行处理，I/O和CPU开销巨大，导致单个查询的响应时间显著增加。
- **OB-004** → **OB-016**: 大量并发执行的查询都因统计信息滞后而选择了低效的全表扫描计划，这些查询长时间占用CPU进行数据过滤和计算，导致数据库进程整体CPU使用率持续超过90%。

## 误导假设

### 假设 1: B1-RC-01 — 缺少必要索引

- 支持该假设的 OB: OB-001, OB-004
- 排除证据: DBA通过gsql连接到数据库，使用`\d+`命令检查了响应慢的核心业务表，确认表上存在与WHERE条件匹配的B-tree索引。进一步使用`EXPLAIN (ANALYZE, BUFFERS)`分析慢查询，发现执行计划中确实显示了索引的存在，但优化器估算的索引扫描成本远高于全表扫描，因此未选择索引。这表明问题不在于索引缺失，而在于优化器的成本估算失真。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发CPU使用率告警，显示数据库主节点CPU使用率持续超过95%，Load Average达到16（8核机器），业务方反馈多个关键查询响应缓慢。

**观察到的现象**: OB-016, OB-017

### 排查过程 [T+10m]

DBA登录主节点，首先使用top命令确认是gaussdb进程占用高CPU。随后通过gsql连接数据库，查询当前活跃会话。

**观察到的现象**: OB-018

**执行的命令**:

```sql
gsql -d postgres -p 26000 -c "SELECT pid, query_start, state, query FROM pg_stat_activity WHERE state='active' ORDER BY query_start;"
```

```sql
gsql -d postgres -p 26000 -c "SELECT datname, pid, usename, application_name, client_addr, state, query FROM dbe_perf.session WHERE state='active';"
```

**关键发现**: 发现大量活跃会话执行时间较长，执行的SQL语句涉及几张核心业务表，状态为‘active’。

**考虑的假设**: B1-RC-01
**排除的假设**: B1-RC-01 (通过检查表索引和执行计划排除)

### 排查过程 [T+25m]

针对一个典型的慢查询，获取其执行计划进行分析，并检查相关表的统计信息状态。

**观察到的现象**: OB-001, OB-003, OB-004, OB-006

**执行的命令**:

```sql
gsql -d mydb -p 26000 -c "EXPLAIN (ANALYZE, BUFFERS) SELECT * FROM order_tbl WHERE create_date > '2024-01-01' AND status = 'PENDING';"
```

```sql
gsql -d mydb -p 26000 -c "SELECT schemaname, tablename, last_analyze, last_autoanalyze, n_mod_since_analyze FROM pg_stat_all_tables WHERE tablename = 'order_tbl';"
```

```sql
gsql -d mydb -p 26000 -c "SELECT relname, reltuples, relpages FROM pg_class WHERE relname = 'order_tbl';"
```

```sql
gsql -d mydb -p 26000 -c "SHOW autovacuum_analyze_threshold; SHOW autovacuum_analyze_scale_factor;"
```

**关键发现**: 1. 执行计划显示对`order_tbl`进行了全表扫描（Seq Scan），尽管存在`(create_date, status)`复合索引。优化器估算返回约5000行，实际返回超过50万行，估算严重偏差。2. `pg_stat_all_tables`显示`last_autoanalyze`是3周前，`n_mod_since_analyze`高达1,200,000。3. `autovacuum_analyze_threshold`为10000，`autovacuum_analyze_scale_factor`为0.2。触发analyze的阈值计算为 10000 + 0.2 * reltuples。由于表很大（reltuples约5000万），阈值高达1000万，而`n_mod_since_analyze`仅为120万，未达到触发条件。

**考虑的假设**: B1-RC-02, B1-RC-11

### 根因确认 [T+40m]

综合排查信息，确认根因。

**确认根因**: B1-RC-02
**证据**: 关键证据：1. `last_autoanalyze`时间久远，`n_mod_since_analyze`累积巨大但未达到基于`autovacuum_analyze_threshold`和`autovacuum_analyze_scale_factor`计算的触发阈值。2. 过时的统计信息直接导致优化器成本估算错误（OB-006 -> OB-003），选择了全表扫描而非索引扫描（OB-001）。3. 大量并发全表扫描查询消耗了所有CPU资源（OB-004 -> OB-016）。排除了索引缺失（B1-RC-01）和单纯的统计信息采样偏差（B1-RC-11，因为问题根本是长期未采样）。

### 修复措施

立即手动更新统计信息以缓解问题，并调整自动分析配置防止复发。

**修复操作**:

- 在业务低峰期，对关键表执行手动ANALYZE：`gsql -d mydb -p 26000 -c "ANALYZE VERBOSE order_tbl, item_tbl, user_tbl;"`
- 动态调整自动分析阈值，降低触发门槛：`gsql -d postgres -p 26000 -c "ALTER SYSTEM SET autovacuum_analyze_threshold TO 5000;"` 和 `gsql -d postgres -p 26000 -c "ALTER SYSTEM SET autovacuum_analyze_scale_factor TO 0.05;"`
- 重载配置使动态参数生效：`gsql -d postgres -p 26000 -c "SELECT pg_reload_conf();"`
- 将参数修改写入`postgresql.conf`文件以确保重启后生效。
