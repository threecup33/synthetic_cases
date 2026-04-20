# 并行查询配置不当与表膨胀共同导致磁盘空间告警

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `B1-RC-09_EP-DSK_L4` |
| 生成模式 | direct |
| 根因 | B1-RC-09 — 并行查询配置不当 |
| 表象入口 | OB-024 — 磁盘使用率超过阈值 |
| 入口组 | EP-DSK |
| 复杂度等级 | L3 (score=11) |
| 链路深度 | 5 |
| 涉及 OB 数 | 7 |
| 误导假设数 | 2 |
| 根因汇聚数 | 2 |

## 环境信息

- 集群类型: 主备
- 节点数: 2
- 数据库版本: openGauss 5.0.0
- 关键配置:
  - `max_parallel_workers_per_gather` = `16`
  - `shared_buffers` = `32GB`
  - `work_mem` = `64MB`
  - `maintenance_work_mem` = `2GB`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| B1-RC-09 | RC | 并行查询配置不当 | root_cause |
| C3-RC-03 | RC | 表/索引膨胀致空间持续增长 | root_cause |
| OB-004 | OB | 查询响应时间异常升高 | intermediate |
| OB-005 | OB | 语句长时间running无进展 | intermediate |
| OB-016 | OB | CPU使用率持续超过90% | intermediate |
| OB-028 | OB | 磁盘I/O等待率高（await持续高） | intermediate |
| OB-002 | OB | 磁盘排序/Hash溢出（temp files生成） | intermediate |
| OB-027 | OB | pg_database_size突增 | intermediate |
| OB-024 | OB | 磁盘使用率超过阈值 | surface |

### 因果边

- **B1-RC-09** → **OB-004**: 并行度设置过高（max_parallel_workers_per_gather=16），导致大量并行工作进程同时扫描大表，虽然单进程负载降低，但整体协调和聚合开销巨大，查询响应时间反而变慢。
- **OB-004** → **OB-005**: 响应时间异常升高的查询在系统中堆积，由于资源争抢，部分查询长时间处于running状态，无法完成执行。
- **OB-005** → **OB-016**: 大量长时间运行的并行查询持续消耗CPU资源，导致数据库节点CPU使用率持续超过90%。
- **OB-016** → **OB-028**: CPU资源饱和导致I/O请求处理延迟，同时高并发的并行查询产生大量随机I/O，共同推高了磁盘I/O等待时间（await）。
- **OB-028** → **OB-024**: 磁盘I/O等待率高，导致autovacuum等后台维护进程（如清理死元组）执行缓慢，无法及时回收磁盘空间，数据文件持续占用空间，最终触发磁盘使用率告警。
- **C3-RC-03** → **OB-027**: 由于业务表频繁进行UPDATE和DELETE操作，且autovacuum因I/O延迟而清理缓慢，导致死元组堆积，表和索引物理文件持续膨胀，使得pg_database_size监控指标快速增长。
- **OB-027** → **OB-024**: 数据库数据文件（pg_database_size）的异常增长直接占用了大量磁盘空间，是导致磁盘使用率超过阈值的主要原因之一。
- **B1-RC-09** → **OB-002**: 过高的并行度导致每个并行工作进程分配到的work_mem相对不足，在进行排序或Hash操作时，大量进程同时将中间结果溢出到磁盘临时文件（temp files）。
- **OB-002** → **OB-028**: 大量并行进程同时写入临时文件，产生了突发且高并发的磁盘I/O写负载，进一步加剧了磁盘I/O等待率（await）。

## 误导假设

### 假设 1: B1-RC-01 — 缺少必要索引

- 支持该假设的 OB: OB-004, OB-005
- 排除证据: 使用gsql连接数据库，对慢查询语句执行EXPLAIN (ANALYZE, BUFFERS)。执行计划显示关键查询路径已使用了索引扫描（Index Scan），且索引选择性良好。同时查询`dbe_perf.statement`视图，确认这些慢SQL的`plans`字段显示有计划，且计划类型非全表扫描。因此排除缺少索引的问题。

### 假设 2: B1-RC-02 — autoanalyze被禁用或阈值过高致analyze长期未执行

- 支持该假设的 OB: OB-004, OB-003
- 排除证据: 检查`postgresql.conf`，确认`autovacuum`和`autoanalyze`均为开启状态。查询`pg_stat_all_tables`，关键业务表的`last_analyze`和`last_autoanalyze`时间均在最近几小时内，`n_mod_since_analyze`数值不高。使用`SELECT * FROM pg_stats WHERE tablename = '关键表名'`查看统计信息，数据分布信息较为准确。因此排除统计信息滞后的原因。

## 诊断过程

### 告警触发 [T+0m]

监控平台触发告警，显示数据库主节点`/data`目录磁盘使用率达到95%，超过90%的阈值。告警信息显示过去24小时磁盘空间使用率呈线性增长趋势。

**观察到的现象**: OB-024

### 排查过程 [T+15m]

DBA登录主节点，首先使用`df -h`和`du -sh /data/gaussdb/data/pg_tblspc/*`命令确认是数据库数据目录占用空间异常。随后使用gsql连接数据库，查询数据库总体大小和表空间使用情况。

**观察到的现象**: OB-027, OB-016, OB-028

**执行的命令**:

```sql
df -h /data
```

```sql
du -sh /data/gaussdb/data/base/* | sort -rh | head -20
```

```sql
gsql -d postgres -c "SELECT datname, pg_database_size(datname)/1024/1024/1024 as size_gb FROM pg_database ORDER BY size_gb DESC;"
```

**关键发现**: 发现业务数据库大小在过去一周内增长了约300GB，远超日常增长量。同时，操作系统监控显示该节点CPU使用率持续在95%以上，磁盘await指标持续在50ms以上。

**考虑的假设**: B1-RC-01, B1-RC-02
**排除的假设**: B1-RC-01 (通过执行计划分析排除), B1-RC-02 (通过检查统计信息收集状态和时效性排除)

### 排查过程 [T+45m]

进一步分析当前数据库负载。查询活跃会话和慢SQL，发现大量会话状态为‘active’，且执行时间很长。检查这些慢SQL的执行计划。同时检查临时文件生成情况。

**观察到的现象**: OB-005, OB-004, OB-002

**执行的命令**:

```sql
gsql -d postgres -c "SELECT pid, query_start, state, query FROM pg_stat_activity WHERE state='active' AND pid <> pg_backend_pid() ORDER BY query_start LIMIT 10;"
```

```sql
gsql -d postgres -c "EXPLAIN (ANALYZE, BUFFERS) <某慢查询SQL>"
```

```sql
gsql -d postgres -c "SELECT datname, temp_files, temp_bytes FROM pg_stat_database WHERE datname='业务库名';"
```

**关键发现**: 1. 多个活跃查询的执行计划显示使用了‘Gather’和多个‘Parallel Seq Scan’工作进程，并行度高达16。2. `pg_stat_database`显示临时文件数量和大小激增。3. `dbe_perf.session_iostat`视图显示大量I/O等待。4. 查询`pg_stat_all_tables`发现几个核心业务表的`n_dead_tup`数值极高，且`last_autovacuum`时间较久远。

**考虑的假设**: B1-RC-09, C3-RC-03

### 根因确认 [T+75m]

综合所有证据，确认根本原因有两个，且相互影响。

**确认根因**: B1-RC-09, C3-RC-03
**证据**: 1. 根因一（B1-RC-09）：`show max_parallel_workers_per_gather;`返回值为16，在当前的硬件（CPU核数32）和并发负载下过高。这导致：a) 大量并行worker协调开销大，查询变慢（OB-004, OB-005）；b) 每个worker分到的work_mem不足，大量写临时文件（OB-002）；c) 高并发并行扫描推高CPU和I/O（OB-016, OB-028）。2. 根因二（C3-RC-03）：高I/O等待（OB-028）导致autovacuum进程效率低下，无法及时清理上述慢查询和日常更新产生的死元组，导致表和索引物理文件持续膨胀（OB-027）。两个根因共同作用，最终导致磁盘空间耗尽（OB-024）。

### 修复措施

采取分步优化措施。

**修复操作**:

- 1. 在线调整并行度参数：`gsql -c 'SET max_parallel_workers_per_gather=4;'`，并对应用连接池进行类似设置。观察临时文件生成和CPU使用率下降。
- 2. 在业务低峰期，针对死元组比例超过50%的表，手动执行`VACUUM FULL`或`REINDEX`以快速回收空间。
- 3. 优化autovacuum配置：适当增加`maintenance_work_mem`和`autovacuum_vacuum_cost_delay`，提升清理效率。
- 4. 将`max_parallel_workers_per_gather`的长期优化值（如4）写入`postgresql.conf`配置文件，并计划重启生效。
- 5. 建立磁盘空间和表膨胀率的定期监控预警。
