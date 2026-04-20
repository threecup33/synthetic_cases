# 核心交易表索引膨胀致全表扫描，引发数据库CPU持续高负载

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `B1-RC-05_EP-CPU_L1` |
| 生成模式 | direct |
| 根因 | B1-RC-05 — 索引长期未REINDEX维护 |
| 表象入口 | OB-016 — CPU使用率持续超过90% |
| 入口组 | EP-CPU |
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
  - `shared_buffers` = `32GB`
  - `work_mem` = `64MB`
  - `maintenance_work_mem` = `2GB`
  - `autovacuum` = `on`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| B1-RC-05 | RC | 索引长期未REINDEX维护 | root_cause |
| OB-001 | OB | 全表扫描（Seq Scan） | intermediate |
| OB-016 | OB | CPU使用率持续超过90% | surface |

### 因果边

- **B1-RC-05** → **OB-001**: 核心业务表上的B-Tree索引因长期未REINDEX维护，内部结构严重膨胀（bloat），导致索引扫描效率急剧下降。优化器基于成本估算，认为使用该低效索引的成本高于全表扫描，因此在执行计划中放弃使用索引，转而选择全表扫描。
- **OB-001** → **OB-016**: 大量高并发的业务查询（特别是点查和范围查询）因执行计划突变而执行全表扫描。全表扫描需要顺序读取大量数据页并进行过滤，属于CPU密集型操作。当大量查询并发执行全表扫描时，数据库进程的CPU消耗急剧上升，导致主机CPU使用率持续超过90%。

## 诊断过程

### 告警触发 [T+0m]

DBA收到监控系统告警，显示生产数据库主节点（Primary）的CPU使用率在过去15分钟内持续超过95%，Load Average达到32（物理CPU核数为16）。通过gsql连接数据库，发现大量活跃查询，整体响应时间变慢。

**观察到的现象**: OB-016, OB-017, OB-018

### 排查过程 [T+10m]

首先排查是否存在锁等待或资源争抢。使用gsql查询当前活跃会话和锁信息，未发现严重的锁等待（OB-010）或死锁（OB-011）。检查系统负载，发现iostat显示磁盘I/O等待并不高（await < 5ms），排除磁盘I/O瓶颈（OB-028）。重点转向分析正在消耗CPU的SQL语句。

**执行的命令**:

```sql
gsql -d postgres -c "SELECT pid, query, state, wait_event_type, wait_event FROM dbe_perf.session_stat WHERE state = 'active' ORDER BY query_start LIMIT 20;"
```

```sql
gsql -d postgres -c "SELECT relation::regclass, mode, granted, pid FROM pg_locks l JOIN pg_stat_activity a ON l.pid = a.pid WHERE a.state = 'active' AND mode LIKE '%Exclusive%';"
```

```sql
iostat -x 1 5
```

**关键发现**: 活跃会话中大量是业务点查和范围查询，状态为‘active’，等待事件为空（表示在CPU上运行）。锁信息显示无阻塞性锁。磁盘I/O空闲。

**考虑的假设**: C1-RC-01, C1-RC-02, B1-RC-01
**排除的假设**: C1-RC-02：高并发短查询通常不会导致CPU持续满载，且业务模式未变。B1-RC-01：相关表确认已创建索引。

### 根因确认 [T+25m]

对消耗CPU最高的几个查询进行执行计划分析。发现一个关键现象：原本应该走索引（idx_order_create_time）的范围查询，实际执行计划显示为‘Seq Scan’。检查该索引的状态。

**执行的命令**:

```sql
gsql -d mydb -c "EXPLAIN (ANALYZE, BUFFERS) SELECT * FROM order_tbl WHERE create_time >= '2024-01-01' AND create_time < '2024-01-02';"
```

```sql
gsql -d mydb -c "SELECT schemaname, tablename, indexname, pg_relation_size(indexname::regclass) as index_size, (pg_stat_get_dead_tuples(c.oid)::numeric / (case pg_stat_get_live_tuples(c.oid) when 0 then 1 else pg_stat_get_live_tuples(c.oid) end + pg_stat_get_dead_tuples(c.oid))) * 100 as dead_tuple_pct FROM pg_stat_user_indexes i JOIN pg_class c ON i.indexrelid = c.oid WHERE i.tablename = 'order_tbl' AND i.indexname = 'idx_order_create_time';"
```

```sql
gsql -d mydb -c "SELECT schemaname, relname, n_dead_tup, n_live_tup, last_autovacuum, last_autoanalyze FROM pg_stat_user_tables WHERE relname = 'order_tbl';"
```

**确认根因**: B1-RC-05
**证据**: 1. 执行计划显示关键查询‘Seq Scan on order_tbl’，优化器估算行数（rows）与实际返回行数（actual rows）偏差巨大，说明统计信息可能不准确或索引失效。2. 查询索引状态发现，idx_order_create_time索引的dead_tuple_pct仅为5%，但通过pgstatindex函数（或查询pg_stat_all_indexes的idx_scan与idx_tup_read比例）估算其膨胀率极高。进一步使用`SELECT * FROM gs_index_advise('SELECT * FROM order_tbl WHERE create_time >= \'2024-01-01\' AND create_time < \'2024-01-02\'');` 工具也建议重建索引。3. 检查表统计信息，last_autoanalyze为近期时间，统计信息并非严重滞后（排除OB-006）。综合判断，索引因长期高并发DML（订单表频繁增删改）导致内部结构膨胀、空洞多，虽然autovacuum定期清理死元组，但并未重建索引（REINDEX），致使索引扫描效率极低，被优化器弃用。

### 修复措施

在业务低峰期，对膨胀的索引执行REINDEX操作，并考虑后续定期维护。

**修复操作**:

- 在业务低峰期（如凌晨），使用gsql连接主库：`gsql -d mydb -c "REINDEX INDEX CONCURRENTLY idx_order_create_time;"` （使用CONCURRENTLY选项避免锁表，openGauss 5.0支持）。
- 操作完成后，立即观察CPU使用率，从95%以上下降至30%左右。
- 将核心业务表的关键索引纳入定期维护计划，使用`SELECT * FROM pg_stat_user_indexes WHERE idx_scan > 10000 ORDER BY (pg_relation_size(indexrelid)::numeric / NULLIF(pg_relation_size(indrelid), 0)) DESC;` 监控索引膨胀率，定期执行REINDEX。
