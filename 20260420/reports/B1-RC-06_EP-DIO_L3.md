# 死元组堆积引发执行计划退化与磁盘I/O风暴

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `B1-RC-06_EP-DIO_L3` |
| 生成模式 | direct |
| 根因 | B1-RC-06 — autovacuum清理速率追不上写入产生死元组速率 |
| 表象入口 | OB-028 — 磁盘I/O等待率高（await持续高） |
| 入口组 | EP-DIO |
| 复杂度等级 | L2 (score=7) |
| 链路深度 | 4 |
| 涉及 OB 数 | 5 |
| 误导假设数 | 1 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 主备
- 节点数: 3
- 数据库版本: openGauss 5.0.0
- 关键配置:
  - `autovacuum` = `on`
  - `autovacuum_vacuum_cost_limit` = `200`
  - `autovacuum_max_workers` = `3`
  - `shared_buffers` = `16GB`
  - `work_mem` = `64MB`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| B1-RC-06 | RC | autovacuum清理速率追不上写入产生死元组速率 | root_cause |
| OB-007 | OB | 死元组比例超过阈值 | intermediate |
| OB-003 | OB | 执行计划发生突变 | intermediate |
| OB-001 | OB | 全表扫描（Seq Scan） | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | intermediate |
| OB-028 | OB | 磁盘I/O等待率高（await持续高） | surface |

### 因果边

- **B1-RC-06** → **OB-007**: 由于业务写入量巨大且autovacuum进程的清理速度（受限于autovacuum_vacuum_cost_limit和autovacuum_max_workers）无法匹配，导致表中死元组（dead tuples）持续累积，无法被及时回收。
- **OB-007** → **OB-003**: 表中死元组比例过高，导致优化器基于pg_statistic的统计信息（如n_dead_tup）估算出的行数严重失真。对于需要扫描全表的查询，优化器可能低估了实际需要扫描的物理页数，从而选择了看似成本更低但实际I/O开销巨大的执行计划。
- **OB-003** → **OB-001**: 由于统计信息失真，优化器错误地认为全表扫描的成本低于使用索引扫描，导致原本应走索引的查询退化为全表扫描，访问大量数据页。
- **OB-001** → **OB-004**: 全表扫描需要从磁盘读取大量数据页，显著增加了查询的物理I/O开销，导致单个查询的响应时间（RT）大幅上升。
- **OB-004** → **OB-028**: 大量并发查询因执行计划退化而进行全表扫描，对磁盘产生密集的随机读I/O请求。磁盘队列深度（queue depth）饱和，I/O等待时间（await）持续升高，表现为系统级I/O延迟告警。

## 误导假设

### 假设 1: B1-RC-01 — 缺少必要索引

- 支持该假设的 OB: OB-001, OB-004
- 排除证据: DBA通过gsql连接到数据库，使用`\d+`命令检查了响应慢的核心业务表，确认相关查询字段上已存在B-tree索引。进一步使用`EXPLAIN (ANALYZE, BUFFERS)`分析慢查询，发现执行计划中确实显示了索引的存在，但优化器因成本估算错误而未选择它，排除了索引缺失的可能性。

## 诊断过程

### 告警触发 [T+0m]

监控平台触发磁盘I/O延迟（await）持续高于100ms的告警，对应数据库主节点（Primary）。同时，业务侧反馈多个核心查询接口响应时间（P99）从平时的200ms飙升至5秒以上。

**观察到的现象**: OB-028, OB-004

### 排查过程 [T+10m]

DBA登录主节点，首先使用iostat确认磁盘await指标异常。随后通过gsql连接数据库，检查当前活跃会话和慢查询。

**观察到的现象**: OB-018, OB-005, OB-007

**执行的命令**:

```sql
iostat -x 1
```

```sql
gsql -d postgres -c "SELECT pid, query_start, state, query FROM dbe_perf.session WHERE state='active' AND query NOT LIKE '%dbe_perf%' ORDER BY query_start;"
```

```sql
gsql -d postgres -c "SELECT schemaname, relname, n_live_tup, n_dead_tup, round(n_dead_tup::numeric/(n_live_tup+n_dead_tup), 4) as dead_ratio FROM pg_stat_user_tables WHERE n_live_tup > 10000 ORDER BY dead_ratio DESC LIMIT 5;"
```

**关键发现**: 1. iostat显示磁盘util接近100%，await持续在150ms以上。2. 活跃会话中有大量相同的业务查询处于‘active’状态，执行时间已超时。3. 发现核心订单表（order_tbl）的死元组比例（dead_ratio）高达0.65，远超10%的经验阈值。

**考虑的假设**: B1-RC-01, B1-RC-06
**排除的假设**: B1-RC-01 (排除原因见red_herrings)

### 根因确认 [T+25m]

针对死元比例过高的问题，深入分析autovacuum的运行状态和表上的写入模式。

**执行的命令**:

```sql
gsql -d postgres -c "SELECT relname, last_autovacuum, last_autoanalyze FROM pg_stat_user_tables WHERE relname = 'order_tbl';"
```

```sql
gsql -d postgres -c "SELECT schemaname, relname, phase, heap_blks_total, heap_blks_scanned FROM dbe_perf.autovacuum WHERE pid IS NOT NULL;"
```

```sql
gsql -d postgres -c "EXPLAIN (ANALYZE, BUFFERS) SELECT * FROM order_tbl WHERE user_id = 12345 AND create_date > '2024-01-01';"
```

**确认根因**: B1-RC-06
**证据**: 1. order_tbl表的last_autovacuum时间在2小时前，但当前死元组比例仍极高，说明清理不彻底。2. 当前正在运行的autovacuum进程扫描速度缓慢（heap_blks_scanned增长慢）。3. 对慢查询进行执行计划分析，发现优化器选择了全表扫描（Seq Scan），而实际上user_id字段有索引。计划显示‘Rows Removed by Filter: 980000’，表明优化器严重低估了需要过滤的行数，这正是死元组过多导致统计信息失真的典型表现。结合业务确认，该表在过去一小时内经历了批量数据更新（UPDATE）活动，产生了大量死元组，而autovacuum的清理速度（受cost_limit限制）完全跟不上。

### 修复措施

临时缓解与长期优化相结合。

**修复操作**:

- 【紧急】在业务低峰期，对order_tbl表执行手动VACUUM ANALYZE，以快速回收空间并更新统计信息：`gsql -d postgres -c "VACUUM (VERBOSE, ANALYZE) order_tbl;"`。
- 【调优】根据服务器I/O能力，动态调整autovacuum参数，提升清理效率：`gsql -d postgres -c "ALTER SYSTEM SET autovacuum_vacuum_cost_limit = 1000;"` 并重启生效。同时针对该大表单独设置更激进的autovacuum参数。
- 【业务】与开发团队沟通，评估将大批量更新改为分批执行的可能性，降低单次事务产生的死元组峰值。
