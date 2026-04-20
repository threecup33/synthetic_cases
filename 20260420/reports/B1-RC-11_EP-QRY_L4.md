# 统计信息失真与内存配置不足共致关键查询性能骤降

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `B1-RC-11_EP-QRY_L4` |
| 生成模式 | direct |
| 根因 | B1-RC-11 — 统计信息采样偏差致数据分布判断失真 |
| 表象入口 | OB-004 — 查询响应时间异常升高 |
| 入口组 | EP-QRY |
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
  - `work_mem` = `8MB`
  - `shared_buffers` = `16GB`
  - `maintenance_work_mem` = `2GB`
  - `default_statistics_target` = `100`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| B1-RC-11 | RC | 统计信息采样偏差致数据分布判断失真 | root_cause |
| B1-RC-04 | RC | work_mem不足致磁盘排序 | root_cause |
| OB-006 | OB | 统计信息严重滞后 | intermediate |
| OB-003 | OB | 执行计划发生突变 | intermediate |
| OB-001 | OB | 全表扫描（Seq Scan） | intermediate |
| OB-002 | OB | 磁盘排序/Hash溢出（temp files生成） | intermediate |
| OB-028 | OB | 磁盘I/O等待率高（await持续高） | intermediate |
| OB-016 | OB | CPU使用率持续超过90% | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | surface |

### 因果边

- **B1-RC-11** → **OB-006**: 由于表`t_order`中`status`字段的数据分布高度偏斜（99%为`'COMPLETED'`，1%为`'PENDING'`），但默认的统计信息采样率（default_statistics_target）未能捕获这种极端分布，导致`pg_statistic`中关于`status`字段的MCV（Most Common Values）列表失真，优化器误判数据分布均匀。
- **OB-006** → **OB-003**: 基于失真的统计信息，优化器为查询`SELECT * FROM t_order WHERE status = 'PENDING' AND create_time > now() - interval '1 day'`错误地估计了返回行数（估计数千行，实际仅数行），从而选择了错误的执行计划，从高效的索引扫描（`idx_status_time`）突变为低效的全表扫描。
- **OB-003** → **OB-001**: 错误的执行计划导致优化器决定对拥有数千万行的大表`t_order`进行全表扫描，以定位满足`status = 'PENDING'`条件的少量记录。
- **B1-RC-04** → **OB-002**: 并发执行的多个会话同时运行复杂报表查询，每个查询都需要对中间结果集进行大内存排序。由于`work_mem`参数配置过低（仅8MB），无法在内存中完成排序，导致大量临时文件（temp files）被写入磁盘的临时目录。
- **OB-001** → **OB-028**: 全表扫描需要从磁盘读取大量数据页（`t_order`表约100GB），产生了巨大的顺序I/O负载，导致磁盘I/O等待队列变长，`iostat`显示`await`指标持续处于高位（>50ms）。
- **OB-002** → **OB-028**: 多个查询同时向临时目录写入和读取大量临时文件，产生了额外的随机I/O负载，与全表扫描的顺序I/O叠加，进一步加剧了磁盘I/O子系统的压力，推高了整体I/O等待时间。
- **OB-028** → **OB-016**: 高I/O等待导致大量数据库进程（backend）处于`I/O Wait`状态，操作系统调度器频繁切换上下文，试图让其他可运行的进程使用CPU。同时，全表扫描和排序本身也是CPU密集型操作。CPU在忙于处理进程调度和计算任务时，使用率被推高至90%以上。
- **OB-016** → **OB-004**: 高CPU使用率和磁盘I/O等待共同导致所有正在执行的查询（包括触发告警的`PENDING`订单查询和并发报表查询）处理速度变慢，单个查询的响应时间从正常的毫秒级飙升至数十秒，触发应用超时和用户投诉。

## 误导假设

### 假设 1: B1-RC-01 — 缺少必要索引

- 支持该假设的 OB: OB-001, OB-003
- 排除证据: DBA使用`\d+ t_order`命令检查表结构，确认存在复合索引`idx_status_time (status, create_time)`。通过`EXPLAIN (ANALYZE, BUFFERS) SELECT * FROM t_order WHERE status = 'PENDING' AND create_time > now() - interval '1 day';`强制使用该索引，查询在毫秒内完成，证明索引有效且设计合理，排除了缺少索引的假设。

### 假设 2: B1-RC-02 — autoanalyze被禁用或阈值过高致analyze长期未执行

- 支持该假设的 OB: OB-006
- 排除证据: DBA连接到数据库，使用`SHOW autovacuum;`确认`autovacuum`为`on`。查询`pg_stat_all_tables`视图：`SELECT schemaname, relname, last_autoanalyze, last_analyze FROM pg_stat_all_tables WHERE relname = 't_order';`，发现`last_autoanalyze`就在几小时前。进一步检查`postgresql.conf`，确认`autovacuum_analyze_threshold`和`autovacuum_analyze_scale_factor`为默认值，且表`t_order`的修改量已达到触发阈值，`autoanalyze`机制运行正常，排除了统计信息未更新的假设。

## 诊断过程

### 告警触发 [T+0m]

DBA收到应用监控告警和业务部门投诉，核心业务中查询‘待处理订单’的API响应时间从平均50ms飙升至超过30秒，大量请求超时。同时，数据库监控显示主库节点整体负载异常升高。

**观察到的现象**: OB-004

### 排查过程 [T+5m]

DBA首先登录主库，使用`gsql`连接数据库。通过`top`命令观察到数据库进程`gaussdb`的CPU使用率超过95%，`load average`达到24（机器为16核）。使用`iostat -x 1`查看磁盘，发现数据盘`await`持续在60ms以上，`%util`接近100%。初步判断存在严重的I/O和CPU资源争抢。

随后，DBA查询`dbe_perf.session_stat_activity`视图，发现大量活跃会话正在执行对`t_order`表的查询，状态多为`active`。其中既有业务投诉的特定查询（条件为`status='PENDING'`），也有多个并发执行的复杂报表查询。

DBA首先怀疑是缺少索引（B1-RC-01）导致全表扫描。检查表结构并强制使用索引后，查询飞快，排除了此假设。接着，DBA怀疑是统计信息过期（B1-RC-02）导致优化器选错计划。检查后发现`last_autoanalyze`时间很近，也排除了此假设。

DBA开始深入分析问题查询的执行计划。通过`EXPLAIN (ANALYZE, BUFFERS, VERBOSE) `执行问题SQL，发现优化器选择了对`t_order`的全表扫描（Seq Scan），估计返回行数为5000，但实际返回行数仅为3。计划中显示产生了大量的`shared hit`和`read`，说明扫描了海量数据块。同时，在`pg_stat_statements`中观察到该查询的`temp_blks_written`激增。检查`dbe_perf.statement`视图，发现多个报表查询的`sort_mem_used`和`sort_spill_count`指标很高。

**观察到的现象**: OB-016, OB-017, OB-028, OB-001, OB-002, OB-003, OB-006

**执行的命令**:

```sql
top
```

```sql
iostat -x 1
```

```sql
gsql -d postgres -p 5432 -c "SELECT query, state, wait_event_type, wait_event FROM dbe_perf.session_stat_activity WHERE application_name NOT LIKE '%gs_clean%' AND state='active' ORDER BY query_start;"
```

```sql
\d+ t_order
```

```sql
EXPLAIN (ANALYZE, BUFFERS) SELECT /*+ indexscan(t_order idx_status_time) */ * FROM t_order WHERE status = 'PENDING' AND create_time > now() - interval '1 day';
```

```sql
SHOW autovacuum;
```

```sql
SELECT schemaname, relname, last_autoanalyze, last_analyze FROM pg_stat_all_tables WHERE relname = 't_order';
```

```sql
EXPLAIN (ANALYZE, BUFFERS, VERBOSE) SELECT * FROM t_order WHERE status = 'PENDING' AND create_time > now() - interval '1 day';
```

```sql
SELECT query, calls, total_time, rows, shared_blks_hit, shared_blks_read, temp_blks_written FROM dbe_perf.statement WHERE query LIKE '%t_order%' ORDER BY total_time DESC LIMIT 10;
```

**关键发现**: 1. 系统CPU和磁盘I/O负载极高。2. 问题查询执行计划错误地选择了全表扫描，且估计行数与实际行数严重不符。3. 多个并发报表查询存在大量磁盘排序（temp files）。4. 表`t_order`存在有效索引且统计信息最近已更新。

**考虑的假设**: B1-RC-01, B1-RC-02
**排除的假设**: B1-RC-01 (通过检查索引存在且有效排除), B1-RC-02 (通过检查last_autoanalyze时间排除)

### 根因确认 [T+25m]

DBA聚焦于统计信息失真的可能性。首先，手动分析`t_order`表中`status`字段的真实数据分布。然后，检查系统统计信息中记录的数据分布。对比后发现巨大差异。同时，检查`work_mem`配置，发现其值过低，无法支撑当前并发查询的内存排序需求。

**确认根因**: B1-RC-11, B1-RC-04
**证据**: 1. 执行`SELECT status, count(*) FROM t_order GROUP BY status;`，结果显示`'COMPLETED'`状态有990万行，`'PENDING'`状态仅有100行，分布极不均匀。
2. 执行`SELECT most_common_vals, most_common_freqs FROM pg_stats WHERE tablename='t_order' AND attname='status';`，发现`most_common_vals`中并未包含`'PENDING'`，且频率数组显示分布较为均匀，与事实严重不符。这是由于默认的`default_statistics_target`（100）采样未能捕捉到这种极端偏斜分布。
3. 执行`SHOW work_mem;`，确认其值为`8MB`。结合之前观察到的多个查询`temp_blks_written`激增，证实并发排序操作因内存不足而大量落盘。
结论：根因一是统计信息采样偏差（B1-RC-11）导致优化器为特定查询选择了灾难性的全表扫描计划；根因二是`work_mem`配置不足（B1-RC-04）导致并发复杂查询产生大量磁盘I/O。两者叠加，耗尽了系统的I/O和CPU资源，导致所有查询（包括原本简单的问题查询）响应时间异常升高。

### 修复措施

采取短期缓解和长期根治相结合的措施。

**修复操作**:

- 1. 【短期】在业务低峰期，对`t_order`表使用增大采样率的`ANALYZE`命令，以获取准确的统计信息：`ANALYZE VERBOSE t_order;`。随后，对问题查询使用`EXPLAIN`验证执行计划已恢复为正确的索引扫描。
- 2. 【短期】临时调高`work_mem`参数以缓解并发排序压力：`gs_guc reload -D /gaussdb/data/db1 -c "work_mem=64MB"`。
- 3. 【长期】评估业务数据分布特征，对类似`status`这种具有高度偏斜值的列，考虑使用`ALTER TABLE t_order ALTER COLUMN status SET STATISTICS 1000;`来增加该列的统计信息采样目标，然后重新`ANALYZE`。
- 4. 【长期】根据业务查询模式和生产资源情况，重新评估并设定合理的`work_mem`、`maintenance_work_mem`等内存参数。
- 5. 【监控】将`pg_stats`中关键字段的`most_common_vals`与实际分布的偏差纳入监控，并建立对`temp_files`生成速率的告警。
