# 统计信息采样偏差导致全表扫描风暴引发CPU饱和

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `B1-RC-11_EP-CPU_L4` |
| 生成模式 | direct |
| 根因 | B1-RC-11 — 统计信息采样偏差致数据分布判断失真 |
| 表象入口 | OB-016 — CPU使用率持续超过90% |
| 入口组 | EP-CPU |
| 复杂度等级 | L3 (score=11) |
| 链路深度 | 5 |
| 涉及 OB 数 | 7 |
| 误导假设数 | 2 |
| 根因汇聚数 | 2 |

## 环境信息

- 集群类型: 分布式
- 节点数: 6
- 数据库版本: GaussDB 6.0
- 关键配置:
  - `autovacuum` = `on`
  - `default_statistics_target` = `100`
  - `work_mem` = `64MB`
  - `shared_buffers` = `32GB`
  - `max_connections` = `1000`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| B1-RC-11 | RC | 统计信息采样偏差致数据分布判断失真 | root_cause |
| C1-RC-01 | RC | 大量并发全表扫描 | root_cause |
| OB-006 | OB | 统计信息严重滞后 | intermediate |
| OB-003 | OB | 执行计划发生突变 | intermediate |
| OB-001 | OB | 全表扫描（Seq Scan） | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | intermediate |
| OB-018 | OB | pg_stat_activity显示大量active查询 | intermediate |
| OB-017 | OB | load average超过CPU核数 | intermediate |
| OB-016 | OB | CPU使用率持续超过90% | surface |

### 因果边

- **B1-RC-11** → **OB-006**: 由于表`t_order`中`status`字段的数据分布极不均匀（99.9%为`'COMPLETED'`，0.1%为`'PENDING'`），但默认的统计信息采样未能捕捉到这种极端偏斜，导致`pg_statistic`中`status`列的`most_common_vals`和`histogram_bounds`信息失真，优化器误判数据分布均匀。
- **OB-006** → **OB-003**: 基于失真的统计信息，优化器对`WHERE status = 'PENDING'`的查询，错误地估计返回行数为总行数的1/2（假设均匀分布），而非实际极少的行数，导致其选择了全表扫描而非索引扫描。
- **OB-003** → **OB-001**: 执行计划从高效的索引扫描（Index Scan using idx_order_status）突变为低效的全表扫描（Seq Scan on t_order）。
- **OB-001** → **OB-004**: 全表扫描需要顺序读取`t_order`表的全部数据页（约100GB），导致单条查询的I/O和CPU消耗急剧增加，响应时间从毫秒级飙升至分钟级。
- **OB-004** → **OB-018**: 由于单条查询执行时间变长，大量并发查询积压在系统中，`pg_stat_activity`视图显示大量`active`状态的查询，且`state_change`时间久远。
- **C1-RC-01** → **OB-001**: 业务高峰期，应用并发发起大量针对`t_order`表的查询，这些查询因统计信息问题均触发了全表扫描。
- **OB-018** → **OB-017**: 大量长时间运行的活跃查询（全表扫描）持续消耗CPU资源，导致系统负载队列（load average）不断增长，超过CPU物理核心数（32核），达到40+。
- **OB-017** → **OB-016**: 高负载队列意味着大量进程在等待CPU时间片，CPU调度器繁忙，`us`和`sy`使用率之和持续超过90%，系统整体响应迟缓。

## 误导假设

### 假设 1: B1-RC-01 — 缺少必要索引

- 支持该假设的 OB: OB-001, OB-004
- 排除证据: 通过`gsql -d postgres -c "\d+ t_order"`检查表结构，确认存在`CREATE INDEX idx_order_status ON t_order(status)`。通过`gsql -d postgres -c "SET enable_seqscan=off; EXPLAIN ANALYZE SELECT * FROM t_order WHERE status = 'PENDING';"`测试，强制禁用全表扫描后，查询能正确使用`idx_order_status`索引且性能极快，证明索引有效且未被损坏。

### 假设 2: B1-RC-02 — autoanalyze被禁用或阈值过高致analyze长期未执行

- 支持该假设的 OB: OB-006
- 排除证据: 检查`postgresql.conf`，确认`autovacuum = on`且`autovacuum_analyze_threshold`和`autovacuum_analyze_scale_factor`为默认值。查询`pg_stat_all_tables`：`SELECT schemaname, relname, last_autoanalyze, last_analyze FROM pg_stat_all_tables WHERE relname = 't_order';`，结果显示`last_autoanalyze`就在几小时前，`autovacuum`工作正常。问题在于`autovacuum`的默认采样率（`default_statistics_target`）不足以捕获极端数据偏斜。

## 诊断过程

### 告警触发 [T+0m]

监控平台触发CPU使用率告警，显示某业务数据库集群（3CN+3DN）的多个DN节点CPU使用率持续超过95%，load average超过40（CPU核数为32）。应用侧反馈核心订单查询接口响应时间从平均50ms飙升到超过2分钟，大量请求超时。

**观察到的现象**: OB-016, OB-017, OB-004

### 排查过程 [T+5m]

登录到CPU使用率最高的DN节点，使用gsql连接数据库进行初步排查。首先查看当前活动会话，识别慢查询。

**观察到的现象**: OB-018, OB-005

**执行的命令**:

```sql
gsql -d postgres -p 40000 -c "SELECT pid, usename, application_name, client_addr, state, query_start, now()-query_start as duration, query FROM dbe_perf.session WHERE state='active' AND duration > interval '10 seconds' ORDER BY duration DESC LIMIT 20;"
```

**关键发现**: 发现大量长时间运行的会话（duration > 1分钟），执行的SQL均为`SELECT * FROM t_order WHERE status = 'PENDING' AND create_time > ...`的变体。执行计划显示为`Seq Scan on t_order`。

**考虑的假设**: B1-RC-01, B1-RC-02
**排除的假设**: B1-RC-01 (通过检查索引存在且有效排除), B1-RC-02 (通过检查last_autoanalyze时间排除)

### 根因确认 [T+25m]

排除索引和analyze频率问题后，深入分析执行计划选择错误的原因。检查表的统计信息和实际数据分布。

**执行的命令**:

```sql
gsql -d postgres -p 40000 -c "EXPLAIN (ANALYZE, BUFFERS) SELECT * FROM t_order WHERE status = 'PENDING' LIMIT 10;"
```

```sql
gsql -d postgres -p 40000 -c "SELECT schemaname, relname, n_live_tup, last_analyze FROM pg_stat_all_tables WHERE relname = 't_order';"
```

```sql
gsql -d postgres -p 40000 -c "SELECT tablename, attname, n_distinct, most_common_vals, histogram_bounds FROM pg_stats WHERE tablename = 't_order' AND attname = 'status';"
```

```sql
gsql -d postgres -p 40000 -c "SELECT status, count(*) FROM t_order GROUP BY status;"
```

**确认根因**: B1-RC-11
**证据**: 关键证据：1. `EXPLAIN`显示优化器估计`status='PENDING'`的行数为5千万（总行数10亿的一半），但实际`SELECT count(*)`结果仅为10万行，估计严重偏差。2. `pg_stats`中`status`列的`most_common_vals`为`{COMPLETED}`，但`n_distinct`估计值失真，未能准确反映`PENDING`值的稀有性。3. 实际数据分布查询证实，`COMPLETED`状态占比99.9%，`PENDING`仅占0.1%，是典型的极端偏斜分布。根本原因是默认的`default_statistics_target`（100）采样率不足，未能让`ANALYZE`采集到足够多的`PENDING`值样本来修正其频率估计，导致优化器误判。同时，业务高峰并发（C1-RC-01）放大了全表扫描的负面影响。

### 修复措施

针对统计信息失真问题，对关键表的关键列采用更高的统计信息采样精度，并立即更新统计信息。同时，优化查询模式。

**修复操作**:

- 1. 紧急对`t_order`表的`status`列设置更高的统计目标：`ALTER TABLE t_order ALTER COLUMN status SET STATISTICS 1000;`
- 2. 立即手动收集该表的详细统计信息：`ANALYZE VERBOSE t_order;`（在业务低峰期执行，或对单列采样：`ANALYZE t_order(status);`）
- 3. 观察执行计划是否恢复为索引扫描：`EXPLAIN SELECT * FROM t_order WHERE status = 'PENDING';`
- 4. 长期方案：评估对类似极端偏斜字段使用`CREATE STATISTICS`扩展统计或考虑业务上拆分热点数据。
- 5. 针对并发全表扫描（C1-RC-01），与开发团队沟通，优化查询，避免在高峰期集中触发此类条件查询，或考虑使用查询重写（CTE）、临时表等方案。
