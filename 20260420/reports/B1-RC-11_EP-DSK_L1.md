# 统计信息偏差导致批量更新产生海量临时文件并耗尽磁盘空间

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `B1-RC-11_EP-DSK_L1` |
| 生成模式 | direct |
| 根因 | B1-RC-11 — 统计信息采样偏差致数据分布判断失真 |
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
  - `maintenance_work_mem` = `1GB`
  - `default_statistics_target` = `100`
  - `autovacuum` = `on`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| B1-RC-11 | RC | 统计信息采样偏差致数据分布判断失真 | root_cause |
| OB-027 | OB | pg_database_size突增 | intermediate |
| OB-024 | OB | 磁盘使用率超过阈值 | surface |

### 因果边

- **B1-RC-11** → **OB-027**: 由于统计信息采样偏差，优化器严重低估了特定分区（如按日期分区的最新分区）的数据量，导致对该分区的批量更新查询选择了低效的嵌套循环连接计划，产生了远超预期的临时文件（temp files），这些临时文件被计入数据库大小，导致 pg_database_size 监控指标在短时间内急剧上升。
- **OB-027** → **OB-024**: 大量临时文件在数据库数据目录下的临时文件区域（如 pg_tblspc 或 base 目录下的子目录）持续生成和堆积，直接占用了大量磁盘空间，导致磁盘使用率监控告警被触发。

## 诊断过程

### 告警触发 [T+0m]

DBA 收到监控系统告警，显示数据库主节点（Primary）的 `/data` 分区磁盘使用率已达到 95%，超过 90% 的告警阈值。告警信息显示过去 2 小时内磁盘空间消耗速度异常加快。

**观察到的现象**: OB-024

### 排查过程 [T+15m]

DBA 首先登录主节点，检查数据库总体大小和表空间使用情况，发现数据库总大小（pg_database_size）在过去几小时内异常增长了数百GB，远超正常业务数据增量。进一步检查发现，数据目录下的 `base/pgsql_tmp` 子目录（临时文件存放处）占用了绝大部分新增空间。同时，通过 `gsql` 连接到数据库，查询 `dbe_perf.session_stat_activity` 视图，发现有几个长时间运行的批量更新会话，其状态为 `active`，且查询计划显示涉及大表的嵌套循环连接。

**观察到的现象**: OB-027, OB-005

**执行的命令**:

```sql
df -h /data
```

```sql
du -sh /data/gaussdb/data/base/* | sort -rh | head -10
```

```sql
gsql -d postgres -c "SELECT pg_database_size('my_biz_db');"
```

```sql
gsql -d my_biz_db -c "SELECT schemaname, relname, n_live_tup, n_dead_tup, last_autovacuum, last_autoanalyze FROM pg_stat_all_tables WHERE relname LIKE 'order_%' ORDER BY n_dead_tup DESC LIMIT 5;"
```

```sql
gsql -d my_biz_db -c "SELECT pid, usename, application_name, state, query FROM dbe_perf.session_stat_activity WHERE state = 'active' AND query LIKE '%UPDATE%' ORDER BY query_start;"
```

```sql
ls -lh /data/gaussdb/data/base/pgsql_tmp/ | head -20
```

**关键发现**: 1. `/data` 分区剩余空间不足 5%。2. `pg_database_size('my_biz_db')` 显示数据库大小在过去 3 小时增长了约 500GB。3. `/data/gaussdb/data/base/pgsql_tmp/` 目录下存在大量以 `pgsql_tmp` 开头的临时文件，总大小约 480GB。4. `dbe_perf.session_stat_activity` 显示有 2 个活跃会话正在执行一个涉及 `orders_202411`（分区表）和 `order_items` 的 UPDATE 语句，已运行超过 2 小时。5. 相关表的 `last_autoanalyze` 时间在几小时前，看似正常。

**考虑的假设**: B1-RC-04, B1-RC-02, B1-RC-11
**排除的假设**: B1-RC-04: 虽然 work_mem 配置为 64MB，但临时文件总量巨大，远超单个查询 work_mem 不足所能解释的范围，且查询计划显示是连接方式问题，而非单纯的排序/哈希内存不足。, B1-RC-02: `last_autoanalyze` 时间显示统计信息在几小时前刚更新过，autoanalyze 并未被禁用或长期未执行。

### 根因确认 [T+45m]

DBA 决定分析问题查询的执行计划。通过 `EXPLAIN (ANALYZE, BUFFERS)` 对正在运行的 UPDATE 语句的查询部分进行分析（在测试环境或临时会话中执行相同查询条件）。发现优化器严重低估了分区表 `orders_202411` 的扫描行数（估算几百行，实际数千万行），导致选择了对 `order_items` 进行索引扫描并嵌套循环连接的灾难性计划。进一步检查 `orders_202411` 分区的统计信息，发现 `pg_stat_all_tables` 中的 `n_live_tup` 与实际 `SELECT COUNT(*)` 结果严重不符。深入调查发现，该分区是在凌晨业务低谷期通过数据导入快速生成的，随后 autoanalyze 在数据量还很小时（例如只有几万行样本）触发并采集了统计信息。白天业务高峰持续写入该分区，使其数据量暴增，但统计信息未及时更新（因为 autoanalyze 阈值基于表大小变化比例，而初始采样基数太小，导致变化比例触发阈值不敏感），且初始采样未能代表数据在关联键上的真实分布（例如，新导入数据的 `customer_id` 集中在某几个值），最终导致优化器基于失真的统计信息做出了完全错误的计划选择，产生了海量临时文件。

**确认根因**: B1-RC-11
**证据**: 1. `EXPLAIN` 输出显示对 `orders_202411` 的行数估算（rows=532）与实际行数（`SELECT COUNT(*)` 结果 > 30,000,000）存在数个数量级的差异。2. 查询 `pg_stat_all_tables` 中该分区的 `n_live_tup` 值仅为数万，与实际情况严重不符。3. 手动执行 `ANALYZE VERBOSE orders_202411;` 后，统计信息更新，再次 `EXPLAIN` 显示优化器选择了正确的哈希连接计划，且估算行数接近实际值。这证实了性能问题和磁盘空间消耗的根本原因是统计信息失真。

### 修复措施

1. **紧急处理**：终止产生海量临时文件的异常查询会话（使用 `SELECT pg_terminate_backend(pid);`）。手动清理临时文件目录（`/data/gaussdb/data/base/pgsql_tmp/`）。2. **根本解决**：对问题分区 `orders_202411` 执行手动 `ANALYZE`，以获取准确的统计信息。调整该分区表的 `autovacuum_analyze_scale_factor` 和 `autovacuum_analyze_threshold`，降低自动分析触发阈值，确保在数据量快速变化时能及时更新统计信息。3. **预防措施**：审查数据导入流程，确保在批量数据加载后立即手动执行 `ANALYZE`。考虑对关键的大表或分区表设置更激进的统计信息收集策略。将磁盘空间监控与临时文件目录大小监控纳入常规巡检。

**修复操作**:

- SELECT pg_terminate_backend(pid) FROM dbe_perf.session_stat_activity WHERE query LIKE '%UPDATE orders_202411%' AND state = 'active';
- rm -f /data/gaussdb/data/base/pgsql_tmp/pgsql_tmp*
- gsql -d my_biz_db -c "ANALYZE VERBOSE orders_202411;"
- gsql -d my_biz_db -c "ALTER TABLE orders_202411 SET (autovacuum_analyze_scale_factor = 0.01, autovacuum_analyze_threshold = 1000);"
