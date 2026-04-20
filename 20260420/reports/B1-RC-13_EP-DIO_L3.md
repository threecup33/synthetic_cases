# 绑定变量偏斜导致全表扫描与临时文件激增，引发磁盘I/O饱和

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `B1-RC-13_EP-DIO_L3` |
| 生成模式 | direct |
| 根因 | B1-RC-13 — 绑定变量偏斜（bind peeking） |
| 表象入口 | OB-028 — 磁盘I/O等待率高（await持续高） |
| 入口组 | EP-DIO |
| 复杂度等级 | L2 (score=7) |
| 链路深度 | 4 |
| 涉及 OB 数 | 5 |
| 误导假设数 | 1 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 主备
- 节点数: 2
- 数据库版本: openGauss 5.0.0
- 关键配置:
  - `work_mem` = `4MB`
  - `shared_buffers` = `8GB`
  - `max_connections` = `1000`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| B1-RC-13 | RC | 绑定变量偏斜（bind peeking） | root_cause |
| OB-003 | OB | 执行计划发生突变 | intermediate |
| OB-001 | OB | 全表扫描（Seq Scan） | intermediate |
| OB-002 | OB | 磁盘排序/Hash溢出（temp files生成） | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | intermediate |
| OB-028 | OB | 磁盘I/O等待率高（await持续高） | surface |

### 因果边

- **B1-RC-13** → **OB-003**: 优化器在首次执行带绑定变量的查询时，会根据传入的绑定变量值（例如一个高频出现的值）生成并缓存执行计划。当后续传入一个数据分布完全不同的变量值时（例如一个低频值），优化器仍使用之前缓存的、针对高频值优化的计划，导致计划选择不当。
- **OB-003** → **OB-001**: 由于绑定变量偏斜，优化器错误地估计了返回行数，认为使用索引扫描成本更高，从而为低频值查询选择了全表扫描的执行计划。
- **OB-001** → **OB-002**: 全表扫描产生大量中间结果，在并发执行时，每个查询的work_mem不足以在内存中完成排序或Hash操作，导致大量临时文件（temp files）被写入磁盘。
- **OB-002** → **OB-004**: 大量临时文件的读写操作引入了额外的磁盘I/O开销，显著增加了查询的物理I/O等待时间，导致查询整体响应时间异常升高。
- **OB-004** → **OB-028**: 大量并发查询因等待临时文件I/O而长时间处于active状态，持续对磁盘施加高负载，导致磁盘I/O等待队列增长，iostat等工具显示await指标持续处于高位。

## 误导假设

### 假设 1: B1-RC-01 — 缺少必要索引

- 支持该假设的 OB: OB-001, OB-004
- 排除证据: DBA通过gsql连接到数据库，使用`\d+`命令检查了相关表结构，确认查询涉及的字段上已存在B-tree索引。进一步使用`EXPLAIN (ANALYZE, BUFFERS)`分析慢查询，发现执行计划中确实显示了索引扫描（Index Scan）选项，但优化器估算其成本高于全表扫描（Seq Scan）而未选用，排除了索引缺失的可能性。

## 诊断过程

### 告警触发 [T+0m]

监控平台触发磁盘I/O等待率（await）持续超过50ms的告警，对应数据库主节点数据盘。同时，业务侧反馈多个关键查询响应时间从平时的毫秒级增长到数秒甚至数十秒。

**观察到的现象**: OB-028, OB-004

### 排查过程 [T+10m]

登录主库节点，使用iostat确认磁盘await持续高位。连接数据库，查询当前活跃会话和慢SQL。

**观察到的现象**: OB-018, OB-004, OB-005

**执行的命令**:

```sql
iostat -x 1 10
```

```sql
gsql -d postgres -c "SELECT * FROM dbe_perf.session_stat_activity WHERE state='active' AND application_name NOT LIKE '%gs_clean%' ORDER BY query_start;"
```

```sql
gsql -d postgres -c "SELECT query, calls, total_time, rows FROM dbe_perf.statement_history ORDER BY total_time DESC LIMIT 5;"
```

**关键发现**: iostat显示数据盘await在80-120ms区间。数据库中发现大量活跃会话执行同一条查询语句（`SELECT * FROM orders WHERE status = $1 AND region = $2 ORDER BY create_time DESC LIMIT 100`），且执行时间均超过5秒。statement_history显示该查询近期平均执行时间暴涨。

**考虑的假设**: B1-RC-01, B1-RC-04, B1-RC-13
**排除的假设**: B1-RC-01：检查确认相关字段存在索引，但执行计划未使用。

### 根因确认 [T+25m]

深入分析该查询的执行计划历史与绑定变量值分布。

**执行的命令**:

```sql
gsql -d postgres -c "EXPLAIN (ANALYZE, BUFFERS) SELECT * FROM orders WHERE status = 'shipped' AND region = 'US' ORDER BY create_time DESC LIMIT 100;"
```

```sql
gsql -d postgres -c "EXPLAIN (ANALYZE, BUFFERS) SELECT * FROM orders WHERE status = 'pending' AND region = 'CN' ORDER BY create_time DESC LIMIT 100;"
```

```sql
gsql -d postgres -c "SELECT status, region, COUNT(*) FROM orders GROUP BY status, region ORDER BY count DESC LIMIT 5;"
```

**确认根因**: B1-RC-13
**证据**: 1. 对高频条件（status='shipped', region='US'）执行EXPLAIN，计划使用索引扫描，预计行数少。2. 对低频条件（status='pending', region='CN'）执行EXPLAIN，计划变为全表扫描，并显示有大量排序写入临时文件（temp files），预计行数严重偏差（实际少，估算多）。3. 表数据分布统计显示('shipped','US')组合占比超过70%，而('pending','CN')占比不足0.1%。结合查询日志，发现该查询首次被预编译时传入的参数正是('shipped','US')，优化器基于此生成并缓存了针对大量数据的索引扫描计划。当后续传入('pending','CN')时，由于绑定变量偏斜，优化器仍沿用旧计划，但实际数据分布迥异，导致全表扫描和大量临时文件产生。

### 修复措施

解决绑定变量偏斜导致的执行计划劣化问题。

**修复操作**:

- 1. 对该特定查询使用`EXECUTE`语句进行动态执行，避免使用缓存的通用计划。
- 2. 考虑对应用进行修改，对具有高度偏斜数据分布的查询，根据变量值范围使用不同的SQL模板。
- 3. 评估并设置`plan_cache_mode`为`force_custom_plan`对于特定会话或查询，强制每次生成自定义计划，但需权衡CPU开销。
- 4. 清理当前错误的缓存计划：在数据库中执行`DISCARD PLANS;`（注：此命令在openGauss中可用，用于丢弃缓存的执行计划）。
