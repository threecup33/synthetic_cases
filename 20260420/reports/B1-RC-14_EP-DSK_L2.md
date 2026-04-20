# 数据库升级后优化器行为变更引发全表扫描与临时文件激增导致磁盘空间告警

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `B1-RC-14_EP-DSK_L2` |
| 生成模式 | direct |
| 根因 | B1-RC-14 — 优化器跨版本行为变更 |
| 表象入口 | OB-024 — 磁盘使用率超过阈值 |
| 入口组 | EP-DSK |
| 复杂度等级 | L2 (score=5) |
| 链路深度 | 3 |
| 涉及 OB 数 | 3 |
| 误导假设数 | 0 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 主备
- 节点数: 2
- 数据库版本: GaussDB 6.0
- 关键配置:
  - `work_mem` = `64MB`
  - `temp_file_limit` = `-1`
  - `maintenance_work_mem` = `1GB`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| B1-RC-14 | RC | 优化器跨版本行为变更 | root_cause |
| OB-001 | OB | 全表扫描（Seq Scan） | intermediate |
| OB-002 | OB | 磁盘排序/Hash溢出（temp files生成） | intermediate |
| OB-024 | OB | 磁盘使用率超过阈值 | surface |

### 因果边

- **B1-RC-14** → **OB-001**: 数据库从5.x版本升级到6.x后，优化器对特定复杂查询（如多表JOIN且包含子查询）的成本估算模型发生变更，错误地低估了索引扫描的成本，导致原本使用索引的查询计划变为全表扫描。
- **OB-001** → **OB-002**: 全表扫描产生大量中间结果，这些结果需要在内存中进行排序或Hash连接。由于并发执行此类查询，单个查询的work_mem配置不足以容纳中间结果，导致大量临时文件（temp files）被写入磁盘的临时表空间。
- **OB-002** → **OB-024**: 大量并发查询持续生成临时文件，且临时文件未被及时清理（例如，长事务持有临时文件句柄），导致存放临时文件的磁盘分区（通常是`pg_tblspc`下的临时表空间或默认`base/pgsql_tmp`目录）使用率快速攀升并超过告警阈值（如90%）。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发磁盘使用率告警，显示主库（Primary）的 `/data/pg_tblspc/temp_tbs` 分区使用率已达到95%，该分区用于存放数据库临时文件。告警前业务方反馈部分报表查询响应变慢。

**观察到的现象**: OB-024

### 排查过程 [T+15m]

登录主库，首先检查磁盘空间占用详情，并排查临时文件激增的原因。

**观察到的现象**: OB-002, OB-001

**执行的命令**:

```sql
df -h /data/pg_tblspc/temp_tbs
```

```sql
find /data/pg_tblspc/temp_tbs -type f -name "pgsql_tmp*" | wc -l
```

```sql
gsql -d postgres -c "SELECT pid, query_start, state, query FROM dbe_perf.session WHERE query LIKE '%temp%' OR state='active' ORDER BY query_start DESC LIMIT 10;"
```

```sql
gsql -d postgres -c "SELECT datname, temp_files, temp_bytes FROM dbe_perf.stat_database WHERE datname NOT LIKE 'template%';"
```

```sql
gsql -d postgres -c "SELECT schemaname, relname, seq_scan, seq_tup_read, idx_scan FROM dbe_perf.stat_all_tables WHERE schemaname NOT IN ('pg_catalog', 'dbe_perf') ORDER BY seq_tup_read DESC LIMIT 5;"
```

**关键发现**: 1. `/data/pg_tblspc/temp_tbs` 目录下存在数万个临时文件。2. `dbe_perf.stat_database` 显示业务数据库的 `temp_files` 和 `temp_bytes` 在过去几小时内急剧增长。3. `dbe_perf.stat_all_tables` 显示几张核心业务表的 `seq_scan` 和 `seq_tup_read` 计数异常高，而 `idx_scan` 增长缓慢。4. 活动会话中有多个长时间运行的复杂报表查询，状态为 `active`。

**考虑的假设**: B1-RC-04, B1-RC-01
**排除的假设**: B1-RC-04 (work_mem不足致磁盘排序)：检查了相关会话的查询计划，发现即使增大work_mem，查询仍选择全表扫描，临时文件生成的根本原因是数据读取量过大，而非单纯的内存不足。, B1-RC-01 (缺少必要索引)：检查了相关表，发现存在与查询条件匹配的复合索引。使用`EXPLAIN`分析慢查询，发现优化器并未选择现有索引。

### 根因确认 [T+45m]

怀疑是查询计划选择问题。进一步分析具体慢查询的执行计划，并与历史版本（升级前）的已知良好计划进行对比。

**确认根因**: B1-RC-14
**证据**: 1. 使用 `gsql -d mydb -c "EXPLAIN (ANALYZE, BUFFERS) <问题SQL>;"` 获取当前执行计划，显示为对一张大表（千万级）的全表扫描，然后进行嵌套循环连接和磁盘排序。2. 查阅变更记录，发现一周前数据库从 GaussDB 5.1 升级到了 6.0。3. 在测试环境（仍为5.1版本）中执行相同SQL，其执行计划使用了高效的索引扫描和Hash连接，无磁盘排序。4. 对比两个版本的 `pg_hint_plan` 兼容性文档和优化器发布说明，确认6.0版本对包含特定类型相关子查询的JOIN优化逻辑进行了调整，可能导致成本估算偏差。这证实了根因是优化器跨版本行为变更。

### 修复措施

临时解决磁盘空间问题，并为受影响的查询应用优化器提示（Hints）以强制使用正确的计划，长期方案是收集更细粒度的统计信息或调整优化器成本参数。

**修复操作**:

- 清理临时文件：重启数据库实例（在业务低峰期）以释放被占用的临时文件句柄。
- 为紧急报表查询添加优化器提示：修改应用SQL，在关键表扫描处添加 `/*+ IndexScan(table_name index_name) */` 或 `/*+ HashJoin(table1 table2) */` 提示，强制使用索引和高效的连接方式。
- 对相关表执行 `ANALYZE VERBOSE table_name;` 以更新更准确的统计信息。
- 评估并调整 `random_page_cost` 等优化器成本参数，使其更符合当前存储（SSD）的特性，引导优化器倾向于索引扫描。
