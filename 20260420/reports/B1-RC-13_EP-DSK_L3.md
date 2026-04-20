# 绑定变量窥视致计划缓存不当引发全表扫描与临时文件暴涨

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `B1-RC-13_EP-DSK_L3` |
| 生成模式 | direct |
| 根因 | B1-RC-13 — 绑定变量偏斜（bind peeking） |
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
  - `shared_buffers` = `8GB`
  - `max_connections` = `500`
  - `temp_file_limit` = `-1`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| B1-RC-13 | RC | 绑定变量偏斜（bind peeking） | root_cause |
| OB-003 | OB | 执行计划发生突变 | intermediate |
| OB-001 | OB | 全表扫描（Seq Scan） | intermediate |
| OB-002 | OB | 磁盘排序/Hash溢出（temp files生成） | intermediate |
| OB-026 | OB | temp_files目录占用过大 | intermediate |
| OB-024 | OB | 磁盘使用率超过阈值 | surface |

### 因果边

- **B1-RC-13** → **OB-003**: 应用使用绑定变量查询，首次执行时传入的参数值（如status=‘active’）选择性高，优化器基于此生成使用索引的计划并缓存。后续传入选择性极低的参数值（如status=‘inactive’）时，仍沿用缓存的计划，导致计划不匹配实际数据分布。
- **OB-003** → **OB-001**: 对于选择性极低的参数值（如‘inactive’），缓存的索引计划效率低下，优化器本应选择全表扫描，但因绑定变量窥视的缓存计划而错误地使用了索引，导致大量回表操作，最终在内存不足时退化为全表扫描。
- **OB-001** → **OB-002**: 全表扫描产生大量中间结果，并发执行时，每个会话的work_mem被快速耗尽，导致排序和哈希操作无法在内存中完成，必须将临时数据写入磁盘，生成大量临时文件（temp files）。
- **OB-002** → **OB-026**: 大量并发查询持续生成临时文件，且部分慢查询长时间运行不释放临时文件，导致数据库临时文件目录（如pg_tblspc下的临时空间）占用空间持续快速增长。
- **OB-026** → **OB-024**: 临时文件目录所在的磁盘分区空间被快速占满，触发操作系统磁盘使用率告警，数据库也可能因无法写入更多临时文件而报错。

## 误导假设

### 假设 1: B1-RC-01 — 缺少必要索引

- 支持该假设的 OB: OB-001, OB-004
- 排除证据: DBA通过gsql检查表结构，确认查询条件字段`status`上已存在索引`idx_order_status`。使用`EXPLAIN (ANALYZE, BUFFERS) SELECT * FROM orders WHERE status = ?`绑定变量分别代入‘active’和‘inactive’值，发现‘active’时走索引扫描且速度快，‘inactive’时执行计划显示仍‘走’同一个索引，但实际执行时间极长且返回行数巨大，说明索引存在但未被有效利用，问题在于计划选择而非索引缺失。进一步查询`pg_stat_all_indexes`确认该索引有被扫描。

## 诊断过程

### 告警触发 [T+0m]

监控平台触发告警，显示数据库主节点`/data`分区磁盘使用率超过95%阈值。告警信息显示主要是`/data/gaussdb/data/base/pg_tblspc`下的空间快速增长。同时，业务反馈部分订单查询接口响应时间（OB-004）显著变慢。

**观察到的现象**: OB-024, OB-004

### 排查过程 [T+15m]

DBA登录主节点，首先检查磁盘空间详情，定位到临时文件目录占用异常。随后检查数据库当前活动会话和慢查询。

**观察到的现象**: OB-026, OB-005, OB-001, OB-002, OB-003

**执行的命令**:

```sql
df -h /data
```

```sql
du -sh /data/gaussdb/data/base/pg_tblspc/*
```

```sql
gsql -d postgres -c "SELECT pid, query_start, state, query FROM pg_stat_activity WHERE state='active' AND query NOT LIKE '%pg_stat_activity%' ORDER BY query_start LIMIT 10;"
```

```sql
gsql -d postgres -c "SELECT datname, temp_files, temp_bytes FROM pg_stat_database WHERE datname='order_db';"
```

```sql
gsql -d order_db -c "SELECT schemaname, relname, indexrelname FROM pg_stat_all_indexes WHERE schemaname='public' AND relname='orders';"
```

```sql
gsql -d order_db -c "EXPLAIN (ANALYZE, BUFFERS) SELECT * FROM orders WHERE status = 'inactive';"
```

```sql
gsql -d order_db -c "EXPLAIN (ANALYZE, BUFFERS) SELECT * FROM orders WHERE status = 'active';"
```

**关键发现**: 1. `/data`分区使用率96%，其中临时文件目录占用了约200GB。2. `pg_stat_database`显示`order_db`的`temp_files`和`temp_bytes`在过去一小时内激增。3. `pg_stat_activity`中有大量状态为‘active’的查询，模式均为`SELECT * FROM orders WHERE status = $1`，且运行时间超过5分钟。4. 检查`orders`表，`status`字段上存在索引`idx_order_status`。5. 分别对`status='inactive'`和`status='active'`执行EXPLAIN ANALYZE，发现两者执行计划显示都使用了索引`idx_order_status`，但`inactive`查询的实际执行时间极长（超过300秒），返回了数百万行（表的大部分数据），而`active`查询仅返回几十行且速度很快。

**考虑的假设**: B1-RC-01, B1-RC-04, B1-RC-13
**排除的假设**: B1-RC-01：如上所述，索引已存在且计划显示被使用，但效率天差地别，排除索引缺失。, B1-RC-04：检查发现慢查询的排序步骤确实有写磁盘，但这是结果，非初始原因。

### 根因确认 [T+45m]

DBA怀疑是绑定变量窥视（Bind Peeking）导致的问题。进一步检查计划缓存和实际数据分布。

**确认根因**: B1-RC-13
**证据**: 1. 查询`dbe_perf.statement`视图，找到该绑定变量SQL的缓存计划。2. 执行`SELECT histogram_bounds FROM pg_stats WHERE tablename='orders' AND attname='status';` 查看列分布，发现`status`值‘active’占比约1%，‘inactive’占比约99%，数据分布极度倾斜。3. 模拟应用行为：在gsql中使用预备语句，首次用`status='active'`执行，然后使用`status='inactive'`执行，观察后者是否复用前者的计划。确认后者复用了为‘active’生成的、预期返回少量行的索引扫描计划，导致对‘inactive’查询产生灾难性的性能退化，引发全表扫描效应和大量临时文件。

### 修复措施

临时解决：清理磁盘空间，对问题查询使用`EXECUTE DIRECT`绕过计划缓存，或对特定参数值使用Hint强制全表扫描。长期解决：1. 应用层改造，对`status='inactive'`的查询使用不同的SQL文本或Hint。2. 考虑使用`plan_cache_mode`参数调整为`force_custom_plan`，强制对绑定变量查询每次都生成定制计划，但会增加优化器开销。3. 定期对表进行`ANALYZE`更新统计信息，但对此类极端偏斜数据，优化器仍可能因首次窥视值而缓存不良计划。

**修复操作**:

- 清理`/data/gaussdb/data/base/pg_tblspc`下过期的临时文件。
- 在应用配置中，为`status='inactive'`的查询添加`/*+ SeqScan(orders) */` Hint，强制全表扫描。
- 调整数据库参数`plan_cache_mode`为`force_custom_plan`，并观察性能影响。
- 安排对`orders`表更频繁的`ANALYZE`。
