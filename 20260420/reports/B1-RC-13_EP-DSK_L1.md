# 绑定变量偏斜引发海量临时文件致磁盘空间告警

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `B1-RC-13_EP-DSK_L1` |
| 生成模式 | direct |
| 根因 | B1-RC-13 — 绑定变量偏斜（bind peeking） |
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
  - `work_mem` = `4MB`
  - `shared_buffers` = `8GB`
  - `max_connections` = `1000`
  - `temp_file_limit` = `-1`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| B1-RC-13 | RC | 绑定变量偏斜（bind peeking） | root_cause |
| OB-002 | OB | 磁盘排序/Hash溢出（temp files生成） | intermediate |
| OB-024 | OB | 磁盘使用率超过阈值 | surface |

### 因果边

- **B1-RC-13** → **OB-002**: 应用使用绑定变量查询，首次执行时参数为高选择性值（如 status='active'），优化器基于此生成使用索引的计划并缓存。后续查询传入低选择性值（如 status='inactive'），但计划未重编译，仍使用索引扫描，导致大量随机I/O和内存消耗，work_mem不足时产生大量临时文件到磁盘。
- **OB-002** → **OB-024**: 大量并发查询因绑定变量偏斜产生海量临时文件，堆积在 pg_tblspc 或临时表空间目录下，快速消耗磁盘空间，触发磁盘使用率告警。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发主库磁盘使用率超过90%的告警，告警显示数据盘（/data/gaussdb）使用率在2小时内从70%快速上升至92%。

**观察到的现象**: OB-024

### 排查过程 [T+10m]

DBA登录主库，首先检查数据库对象大小和表空间使用情况，未发现异常增长。随后检查操作系统层面，发现 /data/gaussdb/pg_tblspc 目录下的临时文件目录占用空间巨大。

**观察到的现象**: OB-002, OB-004

**执行的命令**:

```sql
gsql -d postgres -c "SELECT pg_size_pretty(pg_database_size('业务库'));"
```

```sql
gsql -d 业务库 -c "SELECT schemaname, tablename, pg_size_pretty(pg_total_relation_size(schemaname||'.'||tablename)) FROM pg_tables WHERE schemaname NOT IN ('pg_catalog', 'information_schema') ORDER BY pg_total_relation_size(schemaname||'.'||tablename) DESC LIMIT 10;"
```

```sql
df -h /data/gaussdb
```

```sql
du -sh /data/gaussdb/pg_tblspc/*
```

```sql
ls -lh /data/gaussdb/pg_tblspc/xxx/PG_xxx_xxx/temp/ | head -20
```

**关键发现**: 数据库总大小稳定，但 /data/gaussdb/pg_tblspc/xxx/PG_xxx_xxx/temp/ 目录下存在大量以 'pgsql_tmp' 开头的临时文件，总大小超过100GB。通过 pg_stat_activity 和 dbe_perf.statement 视图发现大量运行缓慢的查询，其执行计划显示为索引扫描，但扫描行数巨大。

**考虑的假设**: B1-RC-04, C3-RC-02
**排除的假设**: B1-RC-04 (work_mem不足致磁盘排序)：检查发现 work_mem 配置为4MB，但单个查询产生的临时文件可达数GB，远超 work_mem 不足的预期规模，且查询计划本身异常。, C3-RC-02 (大量临时文件未清理)：临时文件是当前活跃查询产生的，非残留文件。问题根源在于为何会产生如此多临时文件。

### 根因确认 [T+45m]

深入分析慢查询语句，发现是同一SQL模板（使用绑定变量）被高频执行。通过查询 dbe_perf.statement_history 和 pg_stat_statements，对比不同参数值下的执行计划（planid）和执行时间。发现对于参数值 'inactive'（占比95%），查询使用了为 'active'（占比5%）生成的索引扫描计划，导致性能极差并产生临时文件。

**确认根因**: B1-RC-13
**证据**: 1. 执行 `gsql -d 业务库 -c "SELECT query, plans, calls, total_time, rows FROM dbe_perf.statement_history WHERE query LIKE '%WHERE status = %' ORDER BY total_time DESC LIMIT 5;"` 显示同一SQL模板有两种截然不同的执行时间分布。
2. 通过 `EXPLAIN (ANALYZE, BUFFERS) SELECT * FROM orders WHERE status = $1;` 分别绑定 'active' 和 'inactive' 值，发现两者使用了相同的计划（Plan Hash Value），但 'inactive' 的执行计划显示为低效的索引扫描并伴随大量 Buffers: temp read=xxx written=xxx。
3. 检查 pg_plan_cache 相关视图，确认该计划在首次执行（参数为'active'）后被缓存，后续所有查询均复用此计划。

### 修复措施

临时清理磁盘空间并解决计划缓存问题。

**修复操作**:

- 紧急清理部分历史临时文件释放空间：`find /data/gaussdb/pg_tblspc/xxx/PG_xxx_xxx/temp/ -name "pgsql_tmp*" -mtime +1 -delete`
- 对受影响的业务表执行 `ANALYZE` 更新统计信息。
- 在应用侧，对于已知存在数据分布倾斜的列，对高频查询的SQL模板在应用启动时或定期使用 `DEALLOCATE` 或 `DISCARD PLANS` 命令清除缓存的执行计划，迫使优化器重新生成。
- 长期方案：评估并测试使用 `plan_cache_mode` 参数（如设置为 'force_custom_plan'）或对特定查询禁用计划缓存的可能性。
