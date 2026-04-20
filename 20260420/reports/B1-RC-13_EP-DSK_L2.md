# 绑定变量偏斜引发大量磁盘排序导致磁盘空间告警

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `B1-RC-13_EP-DSK_L2` |
| 生成模式 | direct |
| 根因 | B1-RC-13 — 绑定变量偏斜（bind peeking） |
| 表象入口 | OB-024 — 磁盘使用率超过阈值 |
| 入口组 | EP-DSK |
| 复杂度等级 | L2 (score=4) |
| 链路深度 | 3 |
| 涉及 OB 数 | 3 |
| 误导假设数 | 0 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 主备
- 节点数: 2
- 数据库版本: openGauss 5.0.0
- 关键配置:
  - `work_mem` = `4MB`
  - `enable_autoanalyze` = `on`
  - `autovacuum` = `on`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| B1-RC-13 | RC | 绑定变量偏斜（bind peeking） | root_cause |
| OB-002 | OB | 磁盘排序/Hash溢出（temp files生成） | intermediate |
| OB-026 | OB | temp_files目录占用过大 | intermediate |
| OB-024 | OB | 磁盘使用率超过阈值 | surface |

### 因果边

- **B1-RC-13** → **OB-002**: 绑定变量偏斜导致优化器基于首次传入的极低选择性参数（如status=0）生成了使用索引扫描的计划。当后续传入高选择性参数（如status=1，命中大量数据）时，仍沿用该计划，导致大量行被逐条回表，并在内存中排序，因work_mem不足而频繁生成临时文件到磁盘。
- **OB-002** → **OB-026**: 大量并发查询因绑定变量偏斜问题持续生成临时文件，导致数据库临时文件目录（如pg_tblspc下的临时表空间或默认的base/pgsql_tmp）占用的磁盘空间快速增长。
- **OB-026** → **OB-024**: 临时文件目录占用空间持续累积，最终导致数据库所在分区的整体磁盘使用率超过预设的告警阈值（如85%）。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发磁盘使用率告警，显示主库数据盘使用率达到87%，超过85%的阈值。告警信息显示主要增长点在数据库数据目录下。

**观察到的现象**: OB-024

### 排查过程 [T+10m]

登录主库，首先检查数据库总体大小和表空间使用情况，未发现单表或索引异常膨胀。随后检查WAL日志和归档目录，大小正常。接着排查临时文件目录。

**观察到的现象**: OB-026, OB-002, OB-005

**执行的命令**:

```sql
gsql -d postgres -c "SELECT pg_database_size('业务库名');"
```

```sql
gsql -d 业务库名 -c "SELECT schemaname, tablename, pg_total_relation_size('"'"'||schemaname||'"'"'.'"'"'||tablename||'"'"') as size FROM pg_tables WHERE schemaname NOT IN ('pg_catalog', 'information_schema') ORDER BY size DESC LIMIT 10;"
```

```sql
du -sh $GAUSSDATA/pg_xlog/
```

```sql
du -sh $GAUSSDATA/base/pgsql_tmp/
```

```sql
gsql -d 业务库名 -c "SELECT datname, temp_files, temp_bytes FROM dbe_perf.session_stat WHERE pid = pg_backend_pid();"
```

```sql
gsql -d 业务库名 -c "SELECT sum(temp_files) as total_temp_files, sum(temp_bytes) as total_temp_bytes FROM dbe_perf.session_stat;"
```

**关键发现**: 发现$GAUSSDATA/base/pgsql_tmp/目录占用超过30GB。通过系统视图查询，当前存在大量临时文件生成（temp_files计数高）。同时，pg_stat_activity显示大量活跃查询在执行同一个带有WHERE status=?条件的查询，且状态为‘active’，执行时间较长。

**考虑的假设**: B1-RC-04, B1-RC-02, B1-RC-13
**排除的假设**: B1-RC-04：检查了work_mem配置为4MB，虽然较小，但历史同期负载下并未触发如此大规模的临时文件。且单独增加work_mem测试，问题查询依然慢。, B1-RC-02：检查了pg_stat_user_tables，目标表的last_analyze时间很近，统计信息是最新的。autoanalyze运行正常。

### 根因确认 [T+45m]

对问题查询进行深入分析。该查询使用预处理语句（绑定变量）查询`SELECT * FROM orders WHERE status = ? ORDER BY create_time DESC LIMIT 20`。获取其当前执行计划，并尝试用不同参数值解释计划。

**执行的命令**:

```sql
gsql -d 业务库名 -c "EXPLAIN (ANALYZE, BUFFERS) SELECT * FROM orders WHERE status = 0 ORDER BY create_time DESC LIMIT 20;"
```

```sql
gsql -d 业务库名 -c "EXPLAIN (ANALYZE, BUFFERS) SELECT * FROM orders WHERE status = 1 ORDER BY create_time DESC LIMIT 20;"
```

```sql
gsql -d 业务库名 -c "SELECT histogram_bounds FROM pg_stats WHERE tablename='orders' AND attname='status';"
```

```sql
gsql -d 业务库名 -c "SELECT status, count(*) FROM orders GROUP BY status;"
```

**确认根因**: B1-RC-13
**证据**: 关键发现：1) 当status=0时（数据量极少，仅几百行），执行计划使用索引`idx_orders_status_time`进行索引扫描，然后排序，速度极快。2) 当status=1时（数据量极大，占表90%以上），执行计划**仍然**使用相同的索引扫描路径，导致需要回表访问数百万行，并在内存中排序，因work_mem不足而写入大量临时文件。3) 表`orders`的`status`字段数据分布极不均匀（0: 0.1%, 1: 99.9%）。这表明优化器在首次执行该预处理语句时（可能由某个status=0的查询触发），进行了绑定变量窥探（bind peeking），基于status=0的数据分布生成了索引扫描计划，并将该计划缓存。后续所有status=1的查询都错误地复用了这个不合适的计划，导致性能灾难和大量临时文件生成。

### 修复措施

解决绑定变量偏斜导致的计划选择错误问题。

**修复操作**:

- 短期：在应用侧对该查询进行拆分，对status=1的查询使用不同的SQL文本或强制使用Hint（如`/*+ indexscan(orders idx_orders_create_time) */`）引导优化器选择全表扫描或更合适的索引，避免使用错误的缓存计划。清理临时文件目录释放空间。
- 长期：评估并使用openGauss的`plan_cache_mode`参数（如设置为`force_custom_plan`）让该查询每次都生成自定义计划，避免绑定变量窥探的负面影响。或考虑使用`pg_hint_plan`扩展固定执行计划。
