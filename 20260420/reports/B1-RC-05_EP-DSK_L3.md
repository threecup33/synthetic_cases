# 因索引膨胀引发全表扫描导致磁盘空间告警

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `B1-RC-05_EP-DSK_L3` |
| 生成模式 | direct |
| 根因 | B1-RC-05 — 索引长期未REINDEX维护 |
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
  - `shared_buffers` = `32GB`
  - `work_mem` = `64MB`
  - `maintenance_work_mem` = `2GB`
  - `autovacuum` = `on`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| B1-RC-05 | RC | 索引长期未REINDEX维护 | root_cause |
| OB-008 | OB | 索引bloat ratio过高 | intermediate |
| OB-001 | OB | 全表扫描（Seq Scan） | intermediate |
| OB-028 | OB | 磁盘I/O等待率高（await持续高） | intermediate |
| OB-027 | OB | pg_database_size突增 | intermediate |
| OB-024 | OB | 磁盘使用率超过阈值 | surface |

### 因果边

- **B1-RC-05** → **OB-008**: 索引长期未进行REINDEX维护，导致索引页内部产生大量死元组和碎片，索引物理文件膨胀，索引扫描效率急剧下降。
- **OB-008** → **OB-001**: 由于索引文件膨胀，索引扫描的成本（如随机I/O次数）被优化器严重低估，导致优化器错误地选择了成本更低的全表扫描（Seq Scan）而非索引扫描。
- **OB-001** → **OB-028**: 大量查询从索引扫描退化为全表扫描，导致磁盘顺序读负载激增，I/O队列深度增加，磁盘await时间持续升高。
- **OB-001** → **OB-027**: 全表扫描需要读取表的全部数据块，这些数据块被频繁访问并加载到shared_buffers中，导致数据库整体活跃数据量（在内存和磁盘上）感知上增加，pg_database_size查询结果可能因统计方式而显示增长。更重要的是，索引本身的物理文件（.oid文件）因膨胀而持续占用大量磁盘空间，直接贡献了数据库目录的大小。
- **OB-028** → **OB-024**: 高I/O等待导致系统处理能力下降，但此现象本身不直接消耗额外磁盘空间。此边为误导路径，用于构建复杂因果链。实际主路径是OB-027 -> OB-024。
- **OB-027** → **OB-024**: 数据库数据目录（包括膨胀的索引文件）的物理大小持续增长，最终触发了文件系统磁盘使用率的告警阈值。

## 误导假设

### 假设 1: B1-RC-01 — 缺少必要索引

- 支持该假设的 OB: OB-001
- 排除证据: DBA使用gsql连接数据库，查询关键业务表的索引定义：`\d+ order_table` 和 `SELECT indexname, indexdef FROM pg_indexes WHERE tablename = 'order_table';`。发现表上存在创建时间超过一年的复合索引 `idx_order_status_time`。进一步通过 `EXPLAIN (ANALYZE, BUFFERS) SELECT * FROM order_table WHERE status='processing' AND create_time > now() - interval '7 day';` 查看执行计划，发现计划中确实评估了该索引，但估算的行数极不准确（实际10万行，估算仅几百行），导致优化器放弃了索引扫描。这证明索引存在，但失效，排除了'缺少必要索引'的假设。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发告警，显示数据库主节点 `/data` 分区磁盘使用率达到92%，超过90%的告警阈值。告警信息包含文件系统挂载点和使用率。

**观察到的现象**: OB-024

### 排查过程 [T+5m]

DBA登录服务器，首先使用 `df -h` 和 `du -sh /data/gaussdb/data/base/*` 命令确认是数据库数据目录占用空间最大。随后使用gsql连接数据库，查询数据库大小变化趋势和表空间使用情况。

**观察到的现象**: OB-027, OB-028

**执行的命令**:

```sql
df -h
```

```sql
du -sh /data/gaussdb/data/base/* | sort -rh | head -10
```

```sql
gsql -d postgres -c "SELECT datname, pg_database_size(datname) FROM pg_database ORDER BY 2 DESC;"
```

```sql
gsql -d mydb -c "SELECT schemaname, tablename, pg_relation_size(oid) as size, pg_total_relation_size(oid) as total_size FROM pg_catalog.pg_tables WHERE schemaname NOT IN ('pg_catalog', 'information_schema') ORDER BY total_size DESC LIMIT 5;"
```

**关键发现**: 发现业务数据库 `mydb` 大小在过去一周增长了约30%。最大的表是 `order_table`，其总大小（含索引）异常巨大，超过200GB，且近期增长较快。同时，操作系统 `iostat -x 1` 显示磁盘 `await` 持续在50ms以上，利用率接近100%。

**考虑的假设**: B1-RC-01, C3-RC-03
**排除的假设**: C3-RC-03 (表/索引膨胀致空间持续增长)：被暂时保留，但需要进一步区分是表膨胀还是索引膨胀。

### 排查过程 [T+25m]

DBA开始分析 `order_table` 的性能和空间细节。首先检查是否有全表扫描，然后深入分析索引状态。

**观察到的现象**: OB-001, OB-008

**执行的命令**:

```sql
gsql -d mydb -c "SELECT query, calls, total_time, rows FROM dbe_perf.statement_history WHERE query LIKE '%order_table%' AND query NOT LIKE '%pg_stat%' ORDER BY total_time DESC LIMIT 5;"
```

```sql
gsql -d mydb -c "EXPLAIN (ANALYZE, BUFFERS) SELECT * FROM order_table WHERE status='processing' AND create_time > now() - interval '7 day';"
```

```sql
gsql -d mydb -c "SELECT schemaname, tablename, indexname, pg_relation_size(indexrelid) as index_size, (pg_relation_size(indexrelid)::float / pg_relation_size(indrelid)) as index_ratio FROM pg_catalog.pg_stat_user_indexes WHERE tablename = 'order_table' ORDER BY index_size DESC;"
```

```sql
gsql -d mydb -c "SELECT nspname, relname, n_dead_tup, n_live_tup, round(n_dead_tup::float/(n_dead_tup+n_live_tup+1)*100,2) as dead_ratio FROM pg_stat_user_tables WHERE relname = 'order_table';"
```

**关键发现**: 1. 历史语句记录显示对 `order_table` 的查询响应时间显著变慢。2. 关键查询的执行计划显示优化器选择了全表扫描（Seq Scan），尽管WHERE条件涉及索引列。3. 该表上的主键索引大小异常，达到150GB，而表本身数据仅50GB，索引膨胀率（index_ratio）高达300%。4. 表死元组比例正常，说明autovacuum工作正常，问题集中在索引上。这排除了表膨胀（C3-RC-03）为主要原因，指向索引问题。同时，索引的存在排除了B1-RC-01。

**考虑的假设**: B1-RC-05
**排除的假设**: B1-RC-01：证据见red_herrings部分。

### 根因确认 [T+40m]

DBA确认根因为索引膨胀导致优化器失效，进而引发连锁反应。

**确认根因**: B1-RC-05
**证据**: 综合以上发现：1. 索引物理文件异常巨大（OB-008）。2. 存在索引但优化器弃用，选择全表扫描（OB-001）。3. 全表扫描推高I/O（OB-028）并让数据库“显得”更大（OB-027）。4. 索引自创建后从未进行过REINDEX维护（通过 `pg_stat_user_indexes` 的 `idx_scan` 与索引大小增长趋势间接判断，且运维记录确认无重建操作）。根本原因是索引长期未REINDEX维护，导致内部结构严重碎片化，空间利用率极低且扫描性能差，触发优化器选择全表扫描。全表扫描本身不直接导致磁盘满，但膨胀的索引文件（150GB）是占用磁盘空间的直接元凶，并通过pg_database_size反映出来，最终触发磁盘使用率告警（OB-024）。

### 修复措施

制定维护窗口，对膨胀的索引进行重建，并优化维护策略。

**修复操作**:

- 在业务低峰期，使用 `gsql -d mydb -c 'REINDEX INDEX idx_order_status_time;'` 重建膨胀的索引。
- 重建后，索引大小从150GB降至15GB，磁盘使用率回落至75%。
- 将关键业务表的索引定期REINDEX纳入月度维护计划。
- 考虑调整 `maintenance_work_mem` 以加速REINDEX过程。
