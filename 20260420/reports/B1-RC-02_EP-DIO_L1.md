# 因autoanalyze禁用导致统计信息滞后，引发全表扫描风暴与磁盘I/O饱和

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `B1-RC-02_EP-DIO_L1` |
| 生成模式 | direct |
| 根因 | B1-RC-02 — autoanalyze被禁用或阈值过高致analyze长期未执行 |
| 表象入口 | OB-028 — 磁盘I/O等待率高（await持续高） |
| 入口组 | EP-DIO |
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
  - `autovacuum_max_workers` = `3`
  - `autovacuum_naptime` = `1min`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| B1-RC-02 | RC | autoanalyze被禁用或阈值过高致analyze长期未执行 | root_cause |
| OB-001 | OB | 全表扫描（Seq Scan） | intermediate |
| OB-028 | OB | 磁盘I/O等待率高（await持续高） | surface |

### 因果边

- **B1-RC-02** → **OB-001**: 由于autoanalyze被禁用，核心业务表在经历大规模数据导入和更新后，统计信息严重滞后。优化器无法获得准确的数据分布和行数估算，导致大量本应走索引的查询错误地选择了全表扫描的执行计划。
- **OB-001** → **OB-028**: 大量并发查询执行全表扫描，需要从磁盘读取大量数据页（heap pages），导致存储设备的I/O请求队列深度激增，磁盘I/O等待时间（await）持续处于高位，表现为磁盘I/O饱和。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发磁盘I/O等待率（await）持续超过50ms的告警，持续时间超过15分钟。主库所在服务器的iostat显示sdb磁盘的await指标持续在80-120ms高位徘徊，util接近100%。

**观察到的现象**: OB-028

### 排查过程 [T+10m]

登录主库，首先检查当前活跃会话，发现大量查询处于active状态，且执行时间远超平时。通过dbe_perf.session_history和dbe_perf.statement_history视图分析慢SQL。

**观察到的现象**: OB-004, OB-005

**执行的命令**:

```sql
gsql -d postgres -c "SELECT pid, query_start, state, query FROM pg_stat_activity WHERE state = 'active' AND backend_type = 'client backend' ORDER BY query_start;"
```

```sql
gsql -d postgres -c "SELECT schemaname, query, total_time, calls FROM dbe_perf.statement_history WHERE dbname = 'prod_db' AND total_time > 10000 ORDER BY total_time DESC LIMIT 10;"
```

**关键发现**: 发现大量针对`orders`和`order_items`表的查询执行时间从平时的几十毫秒飙升到数秒甚至十几秒。这些查询的WHERE条件包含`customer_id`和`order_date`字段，这两个字段上均建有索引。

**考虑的假设**: C4-RC-01, C4-RC-05, B1-RC-01
**排除的假设**: C4-RC-01 (随机读负载突增)：检查pg_stat_database发现`blks_read`速率极高，但`tup_returned`与`tup_fetched`比例异常，暗示可能是顺序读而非随机读。, C4-RC-05 (存储硬件性能退化)：检查同一存储卷上的其他应用和OS日志，未发现硬件报错，且基线性能测试正常。, B1-RC-01 (缺少必要索引)：确认`customer_id`和`order_date`字段上的索引存在且状态正常。

### 根因确认 [T+25m]

怀疑是执行计划问题。使用gsql的`\d+`命令查看表定义，并使用EXPLAIN ANALYZE分析一个典型慢查询。进一步检查表的统计信息状态。

**确认根因**: B1-RC-02
**证据**: 1. 对慢查询执行`EXPLAIN (ANALYZE, BUFFERS) SELECT ... FROM orders WHERE customer_id = $1`，发现优化器选择了Seq Scan，估算行数为数万行，但实际返回仅10行，估算严重失真。
2. 查询`pg_stat_all_tables`：`SELECT schemaname, relname, n_tup_ins, n_tup_upd, n_tup_del, last_analyze, last_autoanalyze FROM pg_stat_all_tables WHERE relname IN ('orders', 'order_items');` 结果显示`last_autoanalyze`为3天前，而`n_tup_ins`和`n_tup_upd`在过去3天内有数百万次变化。
3. 检查`postgresql.conf`及相关配置：`gsql -d postgres -c "SHOW autovacuum; SHOW autovacuum_analyze_threshold; SHOW autovacuum_analyze_scale_factor;"` 发现`autovacuum`为on，但`autovacuum_analyze_threshold`被误设置为一个极大的值（例如1000000），且`autovacuum_analyze_scale_factor`为0.1。这意味着表需要变化超过100万+10%的行数才会触发autoanalyze，对于这两个核心表，此阈值过高，导致在业务高峰期的数据变化后未能及时更新统计信息。

### 修复措施

立即手动更新统计信息以快速恢复业务，并修正错误的autoanalyze配置以防止复发。

**修复操作**:

- 在业务低峰期，对关键表执行手动ANALYZE：`gsql -d prod_db -c "ANALYZE VERBOSE orders, order_items;"`
- 动态调整autoanalyze阈值参数：`gsql -d postgres -c "ALTER SYSTEM SET autovacuum_analyze_threshold TO 5000;"` （将阈值调整为5000行）
- 重载配置使动态参数生效：`gsql -d postgres -c "SELECT pg_reload_conf();"`
- 将配置永久写入`postgresql.conf`文件并重启确认（根据维护窗口安排）。
- 将`autovacuum_analyze_threshold`和`autovacuum_analyze_scale_factor`纳入日常配置巡检清单。
