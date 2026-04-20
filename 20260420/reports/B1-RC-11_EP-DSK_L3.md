# 统计信息采样偏差引发全表扫描与临时文件激增导致磁盘空间告警

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `B1-RC-11_EP-DSK_L3` |
| 生成模式 | direct |
| 根因 | B1-RC-11 — 统计信息采样偏差致数据分布判断失真 |
| 表象入口 | OB-024 — 磁盘使用率超过阈值 |
| 入口组 | EP-DSK |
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
  - `work_mem` = `4MB`
  - `maintenance_work_mem` = `64MB`
  - `autovacuum` = `on`
  - `default_statistics_target` = `100`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| B1-RC-11 | RC | 统计信息采样偏差致数据分布判断失真 | root_cause |
| OB-001 | OB | 全表扫描（Seq Scan） | intermediate |
| OB-002 | OB | 磁盘排序/Hash溢出（temp files生成） | intermediate |
| OB-026 | OB | temp_files目录占用过大 | intermediate |
| OB-027 | OB | pg_database_size突增 | intermediate |
| OB-024 | OB | 磁盘使用率超过阈值 | surface |

### 因果边

- **B1-RC-11** → **OB-001**: 优化器基于失真的统计信息（错误地认为某列数据分布均匀，选择性高），为实际返回大量数据的查询错误地选择了全表扫描而非索引扫描。
- **OB-001** → **OB-002**: 全表扫描产生大量中间结果，在排序或Hash聚合阶段，由于work_mem配置有限，无法在内存中完成，导致大量临时文件写入磁盘。
- **OB-002** → **OB-026**: 大量并发查询同时生成临时文件，导致数据库临时文件目录（如 pg_tblspc 下的临时空间）占用空间急剧增长。
- **OB-026** → **OB-027**: 临时文件计入数据库目录大小，导致通过 pg_database_size 函数查询到的数据库总大小出现异常突增。
- **OB-027** → **OB-024**: 数据库文件（包括临时文件）的异常增长，最终导致数据库所在分区的磁盘使用率超过告警阈值（如85%）。

## 误导假设

### 假设 1: B1-RC-01 — 缺少必要索引

- 支持该假设的 OB: OB-001
- 排除证据: DBA通过 gsql 连接到数据库，使用 `\d+` 命令检查了相关表，发现查询涉及的字段上已存在B-tree索引。进一步使用 `EXPLAIN (ANALYZE, BUFFERS)` 分析慢查询，发现执行计划中确实显示了索引扫描的选项，但优化器估算的行数（rows=100）与实际执行返回的行数（actual rows=500000）相差巨大，说明索引存在但未被正确选择，排除了‘缺少索引’的假设。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发磁盘使用率告警，显示主库（Primary）数据盘使用率在2小时内从70%快速上升至92%。告警信息包含磁盘挂载点和数据库实例名。

**观察到的现象**: OB-024

### 排查过程 [T+15m]

DBA登录主库节点，首先确认磁盘空间使用情况，并定位增长最快的目录。随后检查数据库大小和活跃会话。

**观察到的现象**: OB-027, OB-026, OB-005

**执行的命令**:

```sql
df -h /data/gaussdb
```

```sql
du -sh /data/gaussdb/base/* | sort -rh | head -5
```

```sql
gsql -p 26000 -d postgres -c "SELECT datname, pg_database_size(oid) FROM pg_database ORDER BY 2 DESC;"
```

```sql
gsql -p 26000 -d postgres -c "SELECT query, state, wait_event FROM dbe_perf.session_statistics WHERE state='active';"
```

**关键发现**: 1. `/data/gaussdb` 分区使用率92%。2. `pg_database_size` 显示业务库大小异常增长了约30GB。3. `dbe_perf.session_statistics` 显示有多个活跃会话在执行同一个复杂的报表查询，状态为‘active’，等待事件为‘DataFileRead’。4. 通过 `du` 命令发现 `base/pgsql_tmp` 目录大小异常，占用了近25GB空间。

**考虑的假设**: B1-RC-01, B1-RC-04, B1-RC-11
**排除的假设**: B1-RC-01 (排除原因见 red_herrings), B1-RC-04 (检查发现work_mem为4MB，虽小，但临时文件总量远超work_mem能解释的范围，且查询计划显示问题始于扫描阶段，而非排序阶段)

### 根因确认 [T+45m]

DBA深入分析慢查询的执行计划，并检查相关表的统计信息。

**执行的命令**:

```sql
gsql -p 26000 -d mydb -c "EXPLAIN (ANALYZE, BUFFERS, VERBOSE) SELECT user_id, SUM(amount) FROM transaction_log WHERE create_date >= '2023-12-01' AND region_code = 'R001' GROUP BY user_id ORDER BY SUM(amount) DESC LIMIT 100;"
```

```sql
gsql -p 26000 -d mydb -c "SELECT tablename, attname, n_distinct, correlation, most_common_vals FROM pg_stats WHERE tablename = 'transaction_log' AND attname IN ('region_code', 'create_date');"
```

```sql
gsql -p 26000 -d mydb -c "SELECT region_code, COUNT(*) FROM transaction_log WHERE create_date >= '2023-12-01' GROUP BY region_code ORDER BY 2 DESC LIMIT 5;"
```

**确认根因**: B1-RC-11
**证据**: 1. 执行计划显示，优化器对条件 `region_code = 'R001'` 的选择性估算为0.1%（rows=1000），因此选择了全表扫描（Seq Scan）。但实际执行返回了50万行（actual rows=500000），选择性为10%，估算严重偏差。2. 查询 `pg_stats` 发现，`region_code` 列的 `most_common_vals` 中不包含 'R001'，且 `n_distinct` 值很高，导致优化器认为 'R001' 是罕见值。3. 实际查询表数据发现，由于近期业务调整，'R001' 区域的数据在 `create_date >= '2023-12-01'` 后激增，占比达到10%，但最近一次的 `ANALYZE` 采样未能捕捉到这一剧烈变化。统计信息的滞后和采样偏差，导致优化器生成了错误的执行计划。

### 修复措施

手动更新统计信息以纠正优化器的判断，并考虑调整统计信息收集策略。

**修复操作**:

- 1. 在业务低峰期，对 `transaction_log` 表执行手动分析：`gsql -p 26000 -d mydb -c \"ANALYZE VERBOSE transaction_log;\"`。
- 2. 验证修复：重新执行问题查询的 `EXPLAIN`，确认优化器正确选择了索引扫描，且行数估算接近实际值。
- 3. 观察临时文件目录 `pgsql_tmp` 空间逐渐释放，磁盘使用率下降。
- 4. 评估后，将 `transaction_log` 表的 `STATISTICS` 目标值提高：`ALTER TABLE transaction_log ALTER COLUMN region_code SET STATISTICS 500;`，以便收集更详细的统计信息。
