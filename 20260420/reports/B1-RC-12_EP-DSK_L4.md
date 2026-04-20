# Hint失效与表膨胀共同导致磁盘空间告警

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `B1-RC-12_EP-DSK_L4` |
| 生成模式 | direct |
| 根因 | B1-RC-12 — Hint或Plan guide失效 |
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
  - `work_mem` = `64MB`
  - `shared_buffers` = `16GB`
  - `maintenance_work_mem` = `2GB`
  - `autovacuum_vacuum_scale_factor` = `0.2`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| B1-RC-12 | RC | Hint或Plan guide失效 | root_cause |
| C3-RC-03 | RC | 表/索引膨胀致空间持续增长 | root_cause |
| OB-003 | OB | 执行计划发生突变 | intermediate |
| OB-001 | OB | 全表扫描（Seq Scan） | intermediate |
| OB-028 | OB | 磁盘I/O等待率高（await持续高） | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | intermediate |
| OB-007 | OB | 死元组比例超过阈值 | intermediate |
| OB-027 | OB | pg_database_size突增 | intermediate |
| OB-024 | OB | 磁盘使用率超过阈值 | surface |

### 因果边

- **B1-RC-12** → **OB-003**: 由于Hint失效，优化器选择了与预期不同的执行计划，导致计划突变。
- **OB-003** → **OB-001**: 突变的执行计划错误地选择了全表扫描，而不是使用高效的索引扫描。
- **OB-001** → **OB-028**: 全表扫描需要从磁盘读取大量数据页，导致磁盘I/O负载急剧增加，I/O等待时间（await）持续升高。
- **OB-028** → **OB-004**: 高I/O等待时间导致依赖这些I/O操作的查询响应时间显著变慢。
- **OB-004** → **OB-024**: 大量慢查询积压，导致数据库整体处理能力下降，但数据写入仍在继续，WAL日志和数据文件持续增长，最终耗尽磁盘空间。
- **C3-RC-03** → **OB-007**: 由于autovacuum配置不当，清理速度跟不上写入速度，导致表中死元组比例持续超过健康阈值。
- **OB-007** → **OB-027**: 死元组未被及时清理，导致表和索引物理文件持续膨胀，数据库总大小异常增长。
- **OB-027** → **OB-024**: 数据库文件（数据文件、索引文件）的异常增长直接导致磁盘使用率超过告警阈值。

## 误导假设

### 假设 1: B1-RC-01 — 缺少必要索引

- 支持该假设的 OB: OB-001, OB-004
- 排除证据: 使用 `\d+ sales_orders` 命令检查表结构，发现 `order_date` 和 `customer_id` 字段上均存在索引。通过 `EXPLAIN (ANALYZE, BUFFERS) SELECT * FROM sales_orders WHERE order_date > '2024-01-01' AND customer_id = 100;` 确认优化器在理论上可以使用索引，但实际执行计划却未使用。

### 假设 2: B1-RC-02 — autoanalyze被禁用或阈值过高致analyze长期未执行

- 支持该假设的 OB: OB-003, OB-001
- 排除证据: 查询 `SELECT name, setting FROM pg_settings WHERE name LIKE '%autovacuum%' OR name LIKE '%analyze%';` 确认 `autovacuum` 和 `autoanalyze` 均已开启。查询 `SELECT schemaname, relname, last_autoanalyze, last_analyze FROM pg_stat_all_tables WHERE relname = 'sales_orders';` 显示该表在最近1小时内刚执行过 `autoanalyze`，统计信息是最新的。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发磁盘使用率超过90%的告警，告警对象为主数据库节点（Primary）。

**观察到的现象**: OB-024

### 排查过程 [T+10m]

DBA登录主节点，首先检查数据库总体大小和表空间使用情况。

**观察到的现象**: OB-027

**执行的命令**:

```sql
df -h /gaussdb/data
```

```sql
gsql -d postgres -c "SELECT pg_database_size('myapp_db');"
```

```sql
gsql -d myapp_db -c "SELECT schemaname, tablename, pg_total_relation_size(schemaname||'.'||tablename) as size FROM pg_tables WHERE schemaname NOT IN ('pg_catalog', 'information_schema') ORDER BY size DESC LIMIT 5;"
```

**关键发现**: 数据目录 `/gaussdb/data` 使用率达92%。数据库 `myapp_db` 总大小在过去一周内增长了约300GB。最大的表是 `sales_orders`，占用了近200GB空间。

**考虑的假设**: C3-RC-03

### 排查过程 [T+30m]

DBA检查 `sales_orders` 表的膨胀情况和业务查询性能。发现业务方抱怨核心订单查询变慢。

**观察到的现象**: OB-007, OB-004

**执行的命令**:

```sql
gsql -d myapp_db -c "SELECT n_live_tup, n_dead_tup, (n_dead_tup::float/(n_live_tup+n_dead_tup)) as dead_ratio FROM pg_stat_all_tables WHERE relname = 'sales_orders';"
```

**关键发现**: `sales_orders` 表的死元组比例（dead_ratio）高达45%，远超健康阈值（通常<20%），确认存在严重表膨胀。同时，应用日志显示涉及 `sales_orders` 的查询响应时间从平均100ms升高到10s以上。

**考虑的假设**: B1-RC-01, B1-RC-02
**排除的假设**: B1-RC-01, B1-RC-02

### 排查过程 [T+60m]

DBA抓取一个典型慢查询的执行计划，并与历史正常计划对比。同时检查系统资源。

**观察到的现象**: OB-001, OB-028, OB-003

**执行的命令**:

```sql
gsql -d myapp_db -c "EXPLAIN (ANALYZE, BUFFERS) SELECT * FROM sales_orders WHERE order_date > '2024-01-01' AND customer_id = 100 ORDER BY order_date DESC LIMIT 100;"
```

```sql
iostat -x 1 5
```

```sql
top -b -n 1 | head -20
```

**关键发现**: 1. 当前执行计划显示对 `sales_orders` 进行了全表扫描（Seq Scan），而一周前的计划快照显示使用的是 `idx_order_date_customer` 索引扫描。2. 磁盘 `await` 指标持续在100ms以上，I/O等待严重。3. CPU使用率正常，但I/O是瓶颈。

**考虑的假设**: B1-RC-12

### 根因确认 [T+90m]

DBA审查应用代码和数据库中的Plan guide（GaussDB/openGauss中的Hint或plan hint table）。

**执行的命令**:

```sql
gsql -d myapp_db -c "SELECT * FROM pg_hint_plan_plan_queries WHERE query_string LIKE '%sales_orders%';"
```

```sql
gsql -d myapp_db -c "SELECT * FROM pg_hint_plan_hints WHERE query_string LIKE '%sales_orders%';"
```

**确认根因**: B1-RC-12, C3-RC-03
**证据**: 1. 在 `pg_hint_plan_hints` 表中找到了为该查询设置的 `IndexScan(idx_order_date_customer)` Hint。但通过 `EXPLAIN` 验证，该Hint未生效。进一步检查发现，由于最近一次数据库小版本升级（5.0.0 Patch3），`pg_hint_plan` 扩展的兼容性出现问题，导致存储的Hint格式解析错误，优化器忽略了该Hint。2. 结合之前发现的死元组比例45%，确认 `autovacuum_vacuum_scale_factor=0.2` 的阈值对于这个频繁更新的大表来说过高，导致autovacuum触发不及时，清理速度远低于死元组产生速度，造成持续的表膨胀。两个根因（Hint失效导致全表扫描增加I/O负载、表膨胀占用大量空间）共同作用，最终触发了磁盘空间告警。

### 修复措施

采取短期和长期措施解决磁盘空间和性能问题。

**修复操作**:

- 1. 紧急清理磁盘空间：在业务低峰期，对 `sales_orders` 表执行 `VACUUM FULL`（需锁表，已申请窗口）。
- 2. 修复Hint失效问题：联系研发团队，更新应用SQL，暂时移除失效的Hint，改用明确的查询重写。同时，向华为提交 `pg_hint_plan` 扩展的兼容性问题工单。
- 3. 优化autovacuum配置：针对 `sales_orders` 表，单独调低其autovacuum阈值：`ALTER TABLE sales_orders SET (autovacuum_vacuum_scale_factor = 0.05);`
- 4. 增加磁盘监控：对表膨胀率和关键查询计划增加监控项。
