# 数据库升级后高频报表查询计划突变致磁盘空间告警

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `B1-RC-14_EP-DSK_L1` |
| 生成模式 | direct |
| 根因 | B1-RC-14 — 优化器跨版本行为变更 |
| 表象入口 | OB-024 — 磁盘使用率超过阈值 |
| 入口组 | EP-DSK |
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
  - `work_mem` = `64MB`
  - `temp_buffers` = `8MB`
  - `maintenance_work_mem` = `1GB`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| B1-RC-14 | RC | 优化器跨版本行为变更 | root_cause |
| OB-027 | OB | pg_database_size突增 | intermediate |
| OB-024 | OB | 磁盘使用率超过阈值 | surface |

### 因果边

- **B1-RC-14** → **OB-027**: 数据库从 openGauss 3.0 升级到 5.0 后，优化器对包含多个 OR 条件的查询，其代价估算模型发生变更，错误地选择了对一张大表进行全表扫描并生成大量中间结果，而非使用高效的索引合并扫描。这导致一个高频运行的报表查询执行计划突变，每次执行都产生远超预期的数据量写入临时表，使得数据库总大小在短时间内急剧膨胀。
- **OB-027** → **OB-024**: 由于高频查询持续产生大量中间数据并写入临时表，数据库文件（包括数据文件和临时文件）占用的磁盘空间快速增长，最终触发了磁盘使用率超过 90% 的告警阈值。

## 诊断过程

### 告警触发 [T+0m]

DBA 收到监控系统告警，显示数据库主节点（Primary）的 `/data` 分区磁盘使用率已达到 92%，超过 90% 的告警阈值。告警信息显示过去 4 小时内磁盘空间消耗速度异常加快。

**观察到的现象**: OB-024

### 排查过程 [T+15m]

DBA 首先登录主节点，检查数据库文件大小和增长情况，以定位空间消耗的主体。

**观察到的现象**: OB-027

**执行的命令**:

```sql
df -h /data
```

```sql
gsql -d postgres -c "SELECT datname, pg_database_size(oid) FROM pg_database ORDER BY 2 DESC;"
```

```sql
gsql -d postgres -c "SELECT schemaname, tablename, pg_relation_size('"' || schemaname || '"."' || tablename || '"') as size FROM pg_tables WHERE schemaname NOT IN ('pg_catalog', 'information_schema') ORDER BY size DESC LIMIT 10;"
```

```sql
find /data/gaussdb/data/base -type f -name "*" -exec ls -lh {} \; | sort -k5 -hr | head -20
```

**关键发现**: 发现业务数据库 `report_db` 的大小在过去 4 小时内增长了约 200GB，远超正常日增长量。进一步检查发现，增长主要来自一个名为 `tmp_report_result_*` 的临时表（由应用会话创建），其关联的基础数据表 `t_order_detail` 本身大小稳定。

**考虑的假设**: C3-RC-03, B1-RC-06
**排除的假设**: C3-RC-03（表/索引膨胀致空间持续增长）：检查 `t_order_detail` 表的死元组比例（`n_dead_tup`）和膨胀率，发现数值正常，且 autovacuum 工作日志显示近期有成功清理，排除此原因。, B1-RC-06（autovacuum清理速率追不上写入产生死元组速率）：同上，autovacuum 工作正常，且空间增长来自临时表而非死元组堆积，排除此原因。

### 根因确认 [T+45m]

DBA 怀疑是某个查询逻辑变化导致临时数据量暴增。通过查询 `dbe_perf.statement` 视图，定位到近期执行时间变长且执行次数频繁的 SQL。并对比升级前后的执行计划。

**执行的命令**:

```sql
gsql -d report_db -c "SELECT query, calls, total_time, rows FROM dbe_perf.statement WHERE dbname='report_db' AND query LIKE '%t_order_detail%' ORDER BY total_time DESC LIMIT 5;"
```

```sql
gsql -d report_db -c "EXPLAIN (ANALYZE, BUFFERS) SELECT ... FROM t_order_detail WHERE (status='A' AND region='north') OR (status='B' AND amount>1000) OR ... ;"
```

```sql
gsql -d report_db -c "SET enable_bitmapscan=off; EXPLAIN SELECT ... ;"
```

```sql
gsql -d report_db -c "SET enable_seqscan=off; EXPLAIN SELECT ... ;"
```

```sql
检查应用日志和变更记录，确认一周前数据库从 openGauss 3.0.0 升级至 5.0.0。
```

**确认根因**: B1-RC-14
**证据**: 1. 定位到关键报表 SQL，其包含多个由 OR 连接的复杂条件组合。2. 在现网环境（5.0.0）中，其执行计划显示对 `t_order_detail` 进行了全表扫描（Seq Scan），然后进行大量的行过滤，最终生成巨大的中间结果集写入临时表。3. 通过调整 `enable_bitmapscan` 等参数，可以强制优化器选择使用多个单列索引进行 BitmapOr 扫描，该计划在测试中效率极高且临时数据量小。4. 查阅 openGauss 5.0.0 的 release notes 和已知问题，发现其对多条件 OR 的代价估算进行了调整，在特定数据分布下可能低估索引合并扫描的成本，从而错误选择全表扫描。5. 对比升级前（3.0.0）备份环境中的历史执行计划（如有留存）或通过逻辑还原在 3.0.0 环境中执行，确认当时优化器选择了正确的 BitmapOr 索引扫描计划。

### 修复措施

采取临时和长期两种措施解决空间问题并修复性能。

**修复操作**:

- 【临时】清理当前会话创建的巨型临时表：`gsql -d report_db -c 'DROP TABLE IF EXISTS tmp_report_result_xxx;'`。
- 【临时】为问题 SQL 添加优化器 Hint，强制使用索引扫描：在 SQL 中添加 `/*+ indexscan(t_order_detail idx_status idx_region idx_amount) */`。
- 【长期】评估并应用 openGauss 官方针对该优化器问题的补丁或等待后续版本修复。
- 【长期】优化查询逻辑，考虑将复杂的 OR 条件改写为 UNION ALL 子查询，为优化器提供更清晰的路径。
- 【长期】加强升级前的测试流程，包括核心业务 SQL 的执行计划比对。
