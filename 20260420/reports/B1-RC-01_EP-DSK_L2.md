# 因缺少索引导致全表扫描并发生成大量临时文件，最终触发磁盘空间告警

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `B1-RC-01_EP-DSK_L2` |
| 生成模式 | direct |
| 根因 | B1-RC-01 — 缺少必要索引 |
| 表象入口 | OB-024 — 磁盘使用率超过阈值 |
| 入口组 | EP-DSK |
| 复杂度等级 | L1 (score=4) |
| 链路深度 | 3 |
| 涉及 OB 数 | 3 |
| 误导假设数 | 0 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 主备
- 节点数: 2
- 数据库版本: openGauss 5.0.0
- 关键配置:
  - `work_mem` = `64MB`
  - `temp_file_limit` = `-1`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| B1-RC-01 | RC | 缺少必要索引 | root_cause |
| OB-001 | OB | 全表扫描（Seq Scan） | intermediate |
| OB-002 | OB | 磁盘排序/Hash溢出（temp files生成） | intermediate |
| OB-024 | OB | 磁盘使用率超过阈值 | surface |

### 因果边

- **B1-RC-01** → **OB-001**: 由于缺少必要的索引，优化器无法选择索引扫描路径，只能对目标表进行全表扫描以定位数据。
- **OB-001** → **OB-002**: 全表扫描产生了大量中间结果，这些结果需要在内存中进行排序或哈希连接。由于并发执行且work_mem配置有限，内存不足以容纳所有中间数据，导致大量临时文件（temp files）被写入磁盘。
- **OB-002** → **OB-024**: 大量并发查询持续生成临时文件，这些文件累积在数据库的临时文件目录（如pg_tblspc下的临时空间）中，导致该目录所在磁盘分区的使用率快速上升并超过告警阈值。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发告警，显示数据库主节点（Primary）的 `/data/pg_tblspc` 挂载点磁盘使用率达到95%，超过设定的90%阈值。告警信息提示空间即将耗尽。

**观察到的现象**: OB-024

### 排查过程 [T+5m]

DBA登录主节点，首先检查数据库整体大小和表空间使用情况，未发现异常增长。随后检查数据库临时文件目录，发现大量以`pgsql_tmp`开头的文件，且文件大小和数量正在快速增长。使用系统命令`df -h`和`du -sh /data/pg_tblspc/*`确认临时文件目录占用空间巨大。

**观察到的现象**: OB-002, OB-024

**执行的命令**:

```sql
gsql -d postgres -c "SELECT pg_database_size('myapp_db');"
```

```sql
gsql -d myapp_db -c "SELECT spcname, pg_tablespace_size(oid) FROM pg_tablespace;"
```

```sql
df -h /data/pg_tblspc
```

```sql
du -sh /data/pg_tblspc/* | sort -rh | head -10
```

```sql
ls -lh /data/pg_tblspc/16384/GaussDB_5.0.0_*/pgsql_tmp/ | wc -l
```

**关键发现**: 数据库总大小和常规表空间大小稳定。`/data/pg_tblspc/16384/GaussDB_5.0.0_*/pgsql_tmp/`目录下存在超过10万个临时文件，总大小超过200GB，是磁盘空间占用的主要来源。

**考虑的假设**: C3-RC-02, C1-RC-04
**排除的假设**: C3-RC-02 (大量临时文件未清理)：临时文件是当前活跃查询产生的，并非历史残留。C1-RC-04 (不合理并行查询配置)：检查`max_parallel_workers`等参数配置正常，且临时文件生成与并行度无直接关联。

### 根因确认 [T+25m]

DBA连接到数据库，查询当前活跃会话和正在执行的SQL。发现大量会话在执行同一个报表查询，且执行计划显示为全表扫描（Seq Scan）。进一步分析该查询语句，发现其WHERE条件中的`user_id`和`create_time`字段上没有联合索引。由于缺少索引，优化器只能选择全表扫描，产生了海量中间数据。并发执行时，这些中间数据在内存中排序/哈希时超出了`work_mem`限制，从而持续向磁盘写入临时文件，最终导致磁盘空间告警。

**确认根因**: B1-RC-01
**证据**: 1. 通过`SELECT * FROM dbe_perf.session_stat_activity WHERE query LIKE '%report_generation%';`找到问题SQL。2. 使用`EXPLAIN (VERBOSE, ANALYZE, BUFFERS) <problem_sql>`查看执行计划，确认关键表`t_order_report`在`user_id`和`create_time`条件上使用了`Seq Scan`。3. 查询`pg_indexes`确认该表在`(user_id, create_time)`上确实没有索引。4. 临时文件生成速率与并发执行该SQL的会话数量高度正相关。

### 修复措施

为问题SQL的查询条件创建复合索引，并清理临时文件以释放空间。

**修复操作**:

- 在业务低峰期，于主库执行：`CREATE INDEX CONCURRENTLY idx_order_report_user_time ON t_order_report(user_id, create_time);`
- 重启数据库实例以安全清理所有临时文件（或确认无活跃查询后手动删除`pgsql_tmp*`文件）。
- 建议业务方优化报表查询，考虑增加过滤条件或分页查询。
