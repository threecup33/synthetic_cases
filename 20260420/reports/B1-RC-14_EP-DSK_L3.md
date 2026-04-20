# 版本升级后优化器行为变更引发全表扫描，导致I/O瓶颈与磁盘空间告警

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `B1-RC-14_EP-DSK_L3` |
| 生成模式 | direct |
| 根因 | B1-RC-14 — 优化器跨版本行为变更 |
| 表象入口 | OB-024 — 磁盘使用率超过阈值 |
| 入口组 | EP-DSK |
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
  - `shared_buffers` = `16GB`
  - `maintenance_work_mem` = `2GB`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| B1-RC-14 | RC | 优化器跨版本行为变更 | root_cause |
| OB-003 | OB | 执行计划发生突变 | intermediate |
| OB-001 | OB | 全表扫描（Seq Scan） | intermediate |
| OB-028 | OB | 磁盘I/O等待率高（await持续高） | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | intermediate |
| OB-024 | OB | 磁盘使用率超过阈值 | surface |

### 因果边

- **B1-RC-14** → **OB-003**: 数据库从5.x版本升级到6.x后，优化器对特定复杂子查询的成本估算模型发生变更，导致原本使用索引的查询计划被错误地评估为全表扫描成本更低。
- **OB-003** → **OB-001**: 执行计划突变后，核心业务查询（如涉及多表关联和子查询的报表SQL）放弃了原有的高效索引扫描，转而使用全表扫描来访问大表。
- **OB-001** → **OB-028**: 大量并发查询进行全表扫描，产生了极高的随机I/O负载，远超存储系统的处理能力，导致磁盘I/O等待队列堆积，await指标持续飙高。
- **OB-028** → **OB-004**: 高I/O等待导致每个查询的物理读时间大幅增加，整体查询响应时间（RT）从毫秒级恶化到秒级甚至分钟级，业务端感知明显卡顿。
- **OB-004** → **OB-024**: 查询响应时间异常升高，导致应用端事务提交变慢，长事务比例增加。这些长事务阻止了VACUUM对旧版本元组的清理，使得表膨胀加速，数据库物理文件（pg_database_size）持续快速增长，最终触发磁盘空间告警。

## 误导假设

### 假设 1: B1-RC-01 — 缺少必要索引

- 支持该假设的 OB: OB-001, OB-004
- 排除证据: DBA使用 `\d+` 命令检查了相关表结构，确认所有查询条件涉及的字段均已创建索引。进一步使用 `EXPLAIN (ANALYZE, BUFFERS)` 对慢SQL进行分析，发现优化器‘看到’了索引但依然选择了全表扫描，且执行计划的预估行数与实际行数偏差巨大，这指向了优化器成本估算问题，而非索引缺失。

## 诊断过程

### 告警触发 [T+0m]

监控平台触发告警，显示数据库主节点 `/data` 分区磁盘使用率超过90%阈值。同时，业务侧反馈核心报表查询速度极慢，页面超时。

**观察到的现象**: OB-024, OB-004

### 排查过程 [T+15m]

DBA首先登录主库，检查空间使用详情并排查慢SQL。

**观察到的现象**: OB-005, OB-007, OB-027

**执行的命令**:

```sql
df -h /data
```

```sql
gsql -d postgres -c "SELECT pg_database_size('业务库名');"
```

```sql
gsql -d 业务库名 -c "SELECT query, state, now()-query_start as duration FROM dbe_perf.session WHERE state='active' AND duration > interval '30 seconds' ORDER BY duration DESC LIMIT 10;"
```

```sql
gsql -d 业务库名 -c "SELECT schemaname, relname, n_dead_tup, n_live_tup FROM pg_stat_user_tables WHERE n_dead_tup > 1000 ORDER BY n_dead_tup DESC LIMIT 5;"
```

**关键发现**: 1. 数据库数据目录占用空间在过去一周内异常增长了40%。2. 发现多个长时间运行的活跃查询，均为同一报表SQL的变体。3. 几个核心大表的死元组比例较高，但未达到紧急阈值。初步怀疑是慢查询导致事务变长，阻碍了空间回收。

**考虑的假设**: B1-RC-01, B1-RC-06
**排除的假设**: B1-RC-01 (证据见red_herrings), B1-RC-06: autovacuum进程运行正常，`pg_stat_user_tables`显示last_autovacuum时间较近，且`n_dead_tup`绝对值虽高但相对于表大小比例尚可，不是空间暴涨的主因。

### 根因确认 [T+45m]

深入分析慢SQL的执行计划，并与历史计划对比，同时检查系统变更记录。

**执行的命令**:

```sql
gsql -d 业务库名 -c "EXPLAIN (ANALYZE, BUFFERS, COSTS OFF) /* 粘贴问题SQL */"
```

```sql
gsql -d 业务库名 -c "SELECT queryid, query, plans FROM dbe_perf.statement_history WHERE query LIKE '%关键表名%' AND dbname='业务库名' AND start_time > now() - interval '7 days' ORDER BY start_time DESC LIMIT 20;"
```

```sql
cat /var/log/gaussdb/升级记录.log
```

**确认根因**: B1-RC-14
**证据**: 1. 当前执行计划显示对`orders`大表（数亿行）进行了全表扫描（Seq Scan），而`statement_history`中一周前的历史计划显示使用的是`idx_order_date`索引扫描。2. 对比发现，在数据库从5.0升级到6.0版本后的第二天，该SQL的执行计划发生了突变。3. 使用`SET enable_seqscan=off`强制禁用全表扫描后，该SQL恢复使用索引，执行时间从分钟级降至毫秒级，且I/O负载骤降。这证实了是优化器在新版本中对该特定查询模式（如包含`NOT EXISTS`子查询）的成本计算逻辑发生了变化，做出了次优选择。

### 修复措施

采取临时规避措施并制定长期优化方案。

**修复操作**:

- 对受影响的特定查询，在应用层使用`SET`会话级参数临时禁用全表扫描：`SET enable_seqscan=off;`
- 清理膨胀空间：在业务低峰期，对确认膨胀严重的表执行`VACUUM FULL`（需考虑锁影响）。
- 提交工单给研发团队，分析优化器行为变更的详细原因，评估是否需要回退相关优化器参数或等待补丁。
- 建立SQL执行计划基线管理流程，在版本升级前后进行核心SQL的性能比对。
