# GaussDB 6.0升级后关键报表查询性能骤降

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `B1-RC-14_EP-QRY_L3` |
| 生成模式 | direct |
| 根因 | B1-RC-14 — 优化器跨版本行为变更 |
| 表象入口 | OB-004 — 查询响应时间异常升高 |
| 入口组 | EP-QRY |
| 复杂度等级 | L2 (score=7) |
| 链路深度 | 4 |
| 涉及 OB 数 | 5 |
| 误导假设数 | 1 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 主备
- 节点数: 2
- 数据库版本: GaussDB 6.0
- 关键配置:
  - `work_mem` = `64MB`
  - `shared_buffers` = `32GB`
  - `maintenance_work_mem` = `2GB`
  - `enable_autoanalyze` = `on`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| B1-RC-14 | RC | 优化器跨版本行为变更 | root_cause |
| OB-003 | OB | 执行计划发生突变 | intermediate |
| OB-001 | OB | 全表扫描（Seq Scan） | intermediate |
| OB-028 | OB | 磁盘I/O等待率高（await持续高） | intermediate |
| OB-016 | OB | CPU使用率持续超过90% | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | surface |

### 因果边

- **B1-RC-14** → **OB-003**: 数据库从5.x版本升级到6.x后，优化器对多表关联（特别是包含复杂子查询和OR条件）的成本估算模型发生变更，导致对特定查询选择了不同的执行计划。
- **OB-003** → **OB-001**: 新的执行计划错误地放弃了原有的高效索引扫描（Index Scan），转而选择了对一张大表进行全表扫描（Seq Scan），因为优化器在新的成本模型下低估了全表扫描的代价。
- **OB-001** → **OB-028**: 对大表进行全表扫描需要从磁盘读取大量数据页，导致磁盘I/O请求急剧增加，超过了存储子系统的处理能力，引发I/O排队和等待时间（await）飙升。
- **OB-001** → **OB-016**: 全表扫描需要对读取的每一行数据进行过滤和条件判断，这是一个CPU密集型操作。当大量并发查询都执行全表扫描时，CPU资源被迅速耗尽，使用率持续超过90%。
- **OB-028** → **OB-004**: 高磁盘I/O等待导致每个查询在读取数据阶段花费的时间大幅增加，直接拉长了查询的整体响应时间。
- **OB-016** → **OB-004**: CPU使用率饱和导致查询处理线程需要排队等待CPU时间片，查询的运算和过滤阶段被严重拖慢，进一步加剧了响应时间的升高。

## 误导假设

### 假设 1: B1-RC-01 — 缺少必要索引

- 支持该假设的 OB: OB-001, OB-004
- 排除证据: DBA使用 `\d+` 命令检查了相关表结构，确认查询涉及的关联字段上已存在复合索引。通过 `EXPLAIN (ANALYZE, BUFFERS)` 分析历史正常执行计划，发现该查询在升级前一直使用该索引进行高效的索引扫描，排除了索引缺失的可能性。

## 诊断过程

### 告警触发 [T+0m]

业务部门投诉，每日定时运行的经营分析报表系统在凌晨任务启动后严重超时，页面长时间无响应。监控系统显示数据库主节点响应时间（P95）从平时的200ms飙升至15秒以上。

**观察到的现象**: OB-004

### 排查过程 [T+15m]

DBA登录主库，首先检查当前活跃会话和资源使用情况。

**观察到的现象**: OB-005, OB-016, OB-028

**执行的命令**:

```sql
gsql -d postgres -c "SELECT pid, query_start, state, query FROM dbe_perf.session WHERE state='active' AND query LIKE '%report_daily%' ORDER BY query_start;"
```

```sql
top -b -n 1 | head -20
```

```sql
iostat -x 1 5
```

**关键发现**: 发现大量 `report_daily` 相关查询处于 `active` 状态，已运行数分钟未完成。操作系统层面显示数据库进程CPU使用率接近100%，`iostat` 显示数据盘 `await` 指标持续在100ms以上（正常<10ms）。

**考虑的假设**: B1-RC-01, B1-RC-02, B1-RC-14
**排除的假设**: B1-RC-01 (通过检查索引存在性排除), B1-RC-02 (通过检查 `pg_stat_user_tables` 的 `last_analyze` 时间，确认相关表在近期有analyze记录，统计信息并非陈旧)

### 根因确认 [T+45m]

DBA抓取一个正在运行的慢查询，获取其执行计划，并与一周前（升级前）的备份执行计划进行对比。

**执行的命令**:

```sql
gsql -d biz_db -c "EXPLAIN (ANALYZE, BUFFERS, VERBOSE) \<抓取到的慢查询SQL>"
```

```sql
gsql -d biz_db -c "SELECT queryid, query, plans FROM dbe_perf.statement_history WHERE queryid = '上次正常执行的queryid' AND dbname='biz_db';"
```

**确认根因**: B1-RC-14
**证据**: 对比发现，同一SQL语句的执行计划发生了根本性变化。升级前（5.0版本）的计划对 `sales_fact` 表使用 `Index Scan using idx_fact_date_cust on sales_fact`，然后 `Nested Loop` 关联 `dim_customer`。升级后（6.0版本）的计划改为对 `sales_fact` 表进行 `Seq Scan`，然后 `Hash Join`。优化器日志（通过设置 `debug_print_plan` 并查看 `pg_log`）显示，新版本优化器对 `OR` 条件和非等值关联的成本估算公式调整，导致它认为全表扫描+Hash Join的总成本低于索引扫描+Nested Loop，从而选择了性能更差的计划。

### 修复措施

临时使用计划绑定（Plan Guide）强制指定原有高效执行计划，长期方案则联系研发评估查询改写或等待官方补丁。

**修复操作**:

- 使用 `CREATE PLAN GUIDE` 为受影响的查询语句绑定升级前的执行计划，强制使用索引扫描路径。
- 在测试环境使用 `ALTER SYSTEM SET` 调整 `enable_hashjoin` 或 `enable_seqscan` 等优化器开关进行验证，但生产环境未采用，以免影响其他查询。
- 向华为技术支持提交案例，反馈优化器跨版本行为变更导致的具体查询性能回归问题。
