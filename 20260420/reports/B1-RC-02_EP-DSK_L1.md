# 因autoanalyze禁用导致统计信息滞后，引发全表扫描与磁盘I/O告警

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `B1-RC-02_EP-DSK_L1` |
| 生成模式 | direct |
| 根因 | B1-RC-02 — autoanalyze被禁用或阈值过高致analyze长期未执行 |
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
  - `autovacuum` = `on`
  - `autovacuum_analyze_threshold` = `50`
  - `autovacuum_analyze_scale_factor` = `0.1`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| B1-RC-02 | RC | autoanalyze被禁用或阈值过高致analyze长期未执行 | root_cause |
| OB-003 | OB | 执行计划发生突变 | intermediate |
| OB-024 | OB | 磁盘使用率超过阈值 | surface |

### 因果边

- **B1-RC-02** → **OB-003**: 由于autoanalyze被禁用，核心业务表在经历大规模数据导入后，统计信息严重滞后。优化器基于过时的统计信息（如行数、数据分布）生成了错误的执行计划，导致原本使用索引的查询变为全表扫描。
- **OB-003** → **OB-024**: 执行计划突变为全表扫描后，大量并发查询对同一张大表进行顺序读，产生了远超预期的磁盘I/O负载。持续的高I/O压力导致数据库进程（如backend、bgwriter）写入WAL日志和脏数据页的速度变慢，大量脏页积压在内存中，最终在checkpoint时集中刷盘，瞬时I/O压力剧增，系统监控显示磁盘使用率（IOPS/吞吐）持续超过告警阈值。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发告警，显示数据库主节点所在服务器的磁盘I/O使用率持续超过95%阈值，告警持续15分钟未恢复。同时，业务侧反馈多个关键查询响应变慢。

**观察到的现象**: OB-024

### 排查过程 [T+10m]

DBA登录主节点，首先排除系统级问题。使用iostat确认磁盘await和%util指标异常高。随后连接数据库，检查当前活跃会话和慢查询。

**观察到的现象**: OB-018, OB-028

**执行的命令**:

```sql
iostat -x 1 5
```

```sql
gsql -d postgres -c "SELECT pid, query, state, wait_event_type, wait_event FROM dbe_perf.session WHERE state='active';"
```

```sql
gsql -d postgres -c "SELECT query, total_time, calls FROM dbe_perf.statement ORDER BY total_time DESC LIMIT 10;"
```

**关键发现**: iostat显示磁盘await高达数百毫秒。数据库会话中发现大量状态为‘active’的查询，其wait_event_type多为‘IO’，且执行的SQL语句都涉及同一张核心订单表（orders）。慢查询视图显示这些查询的总耗时和调用次数在近期急剧上升。

**考虑的假设**: C4-RC-01, C4-RC-02, B1-RC-01
**排除的假设**: C4-RC-01 (随机读负载突增)：检查发现当前并无新的随机读密集型业务上线。C4-RC-02 (checkpoint)：检查pg_stat_bgwriter，近期checkpoint并未异常频繁。B1-RC-01 (缺少索引)：确认orders表在查询条件字段上已存在索引。

### 根因确认 [T+25m]

针对orders表的慢查询，获取其执行计划，并与历史正常计划对比。同时检查该表的统计信息情况。

**确认根因**: B1-RC-02
**证据**: 1. 执行 `gsql -d postgres -c "EXPLAIN (ANALYZE, BUFFERS) SELECT * FROM orders WHERE create_date > '2024-01-01';"`，发现执行计划从‘Index Scan’突变为‘Seq Scan’。
2. 执行 `gsql -d postgres -c "SELECT schemaname, tablename, last_analyze, last_autoanalyze, n_mod_since_analyze FROM pg_stat_all_tables WHERE tablename = 'orders';"`，发现last_autoanalyze时间为两周前，而n_mod_since_analyze（自上次analyze后的修改行数）高达200万行。
3. 检查autoanalyze配置：`gsql -d postgres -c "SHOW autovacuum; SHOW autovacuum_analyze_threshold; SHOW autovacuum_analyze_scale_factor;"`，发现autovacuum为on，但autovacuum_analyze_threshold被误设置为5000（默认50），autovacuum_analyze_scale_factor为0.5（默认0.1）。这意味着表数据变化需要超过 (5000 + 0.5 * 表大小) 行才会触发autoanalyze，阈值过高，导致近期的大批量数据导入后未及时更新统计信息。

### 修复措施

立即手动更新统计信息以快速恢复，并修正错误的autoanalyze配置以防止复发。

**修复操作**:

- 1. 在业务低峰期，对orders表执行手动analyze：`gsql -d postgres -c "ANALYZE VERBOSE orders;"`。
- 2. 将autovacuum_analyze_threshold和autovacuum_analyze_scale_factor参数恢复为推荐值或默认值：`gsql -d postgres -c "ALTER SYSTEM SET autovacuum_analyze_threshold TO 50; ALTER SYSTEM SET autovacuum_analyze_scale_factor TO 0.1;"`，并重启数据库使配置生效。
- 3. 观察磁盘I/O使用率在手动analyze后迅速回落至正常水平，业务查询恢复使用索引扫描，响应时间恢复正常。
