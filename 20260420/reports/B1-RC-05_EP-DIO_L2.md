# 核心交易表索引膨胀引发全表扫描风暴导致磁盘I/O饱和

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `B1-RC-05_EP-DIO_L2` |
| 生成模式 | direct |
| 根因 | B1-RC-05 — 索引长期未REINDEX维护 |
| 表象入口 | OB-028 — 磁盘I/O等待率高（await持续高） |
| 入口组 | EP-DIO |
| 复杂度等级 | L1 (score=4) |
| 链路深度 | 3 |
| 涉及 OB 数 | 3 |
| 误导假设数 | 0 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 主备
- 节点数: 2
- 数据库版本: openGauss 5.0.0
- 关键配置:
  - `work_mem` = `64MB`
  - `shared_buffers` = `32GB`
  - `maintenance_work_mem` = `2GB`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| B1-RC-05 | RC | 索引长期未REINDEX维护 | root_cause |
| OB-008 | OB | 索引bloat ratio过高 | intermediate |
| OB-001 | OB | 全表扫描（Seq Scan） | intermediate |
| OB-028 | OB | 磁盘I/O等待率高（await持续高） | surface |

### 因果边

- **B1-RC-05** → **OB-008**: 由于索引长期未进行REINDEX维护，索引页内存在大量死元组和页面碎片，导致索引物理体积（占用的磁盘页数）远大于其逻辑数据量，索引膨胀率（bloat ratio）显著升高。
- **OB-008** → **OB-001**: 索引的物理结构膨胀导致其B-Tree深度增加，分支节点增多，随机I/O路径变长。优化器基于成本估算时，会认为扫描这个膨胀的索引成本过高，转而选择执行全表扫描（Seq Scan），即使该查询原本可以通过索引高效执行。
- **OB-001** → **OB-028**: 大量查询计划从索引扫描退化为全表扫描，需要从磁盘读取整个表的数据页，产生了远超正常水平的顺序读I/O负载。当并发此类查询时，磁盘I/O队列迅速饱和，导致平均I/O等待时间（await）持续处于高位。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发告警，显示数据库主节点（Primary）数据盘I/O等待时间（await）持续超过100ms，峰值达300ms，远超基线（<10ms）。同时，业务侧反馈核心交易查询响应时间普遍变慢。

**观察到的现象**: OB-028, OB-004

### 排查过程 [T+10m]

登录主节点，首先排除系统级和存储硬件问题。使用iostat确认是数据库进程（gaussdb）导致的高I/O等待。然后检查数据库内部状态，定位产生高I/O的查询。

**观察到的现象**: OB-018, OB-004, OB-001

**执行的命令**:

```sql
iostat -x 1
```

```sql
gsql -d postgres -c "SELECT pid, query, state, wait_event_type, wait_event FROM dbe_perf.session_stat WHERE state='active' ORDER BY query_start;"
```

```sql
gsql -d postgres -c "SELECT datname, usename, application_name, client_addr, state, count(*) FROM dbe_perf.session_stat GROUP BY 1,2,3,4,5 ORDER BY count DESC;"
```

```sql
gsql -d postgres -c "SELECT query, calls, total_time, mean_time, rows FROM dbe_perf.statement ORDER BY total_time DESC LIMIT 10;"
```

**关键发现**: 1. iostat显示await高，%util接近100%。2. session_stat显示大量活跃查询状态为‘active’。3. statement视图显示多条针对`t_order`表的简单点查（WHERE order_id=xxx）总耗时和平均耗时异常高。4. 对其中一条慢查询执行`EXPLAIN (ANALYZE, BUFFERS)`，发现其执行计划为`Seq Scan on t_order`，而非预期的`Index Scan using idx_order_id`。

**考虑的假设**: B1-RC-01, B1-RC-02, B1-RC-05
**排除的假设**: B1-RC-01（缺少必要索引）：检查确认`t_order`表上`order_id`字段的索引`idx_order_id`存在。, B1-RC-02（统计信息滞后）：执行`SELECT last_analyze, last_autoanalyze FROM pg_stat_all_tables WHERE relname = 't_order';`，发现最近一天内有过autoanalyze。手动执行`ANALYZE t_order;`后，执行计划仍未改变，排除此原因。

### 根因确认 [T+30m]

怀疑索引本身存在问题。检查`idx_order_id`索引的健康状况和大小。

**确认根因**: B1-RC-05
**证据**: 执行命令：`gsql -d postgres -c "SELECT schemaname, tablename, indexname, pg_relation_size(indexrelid) as index_size, pg_relation_size(relid) as table_size FROM pg_stat_all_indexes WHERE indexrelname = 'idx_order_id';"` 发现索引大小（~15GB）异常接近表大小（~20GB）。进一步使用社区脚本估算索引膨胀率：`SELECT * FROM gs_index_advise('SELECT * FROM t_order WHERE order_id = 1');` （假设该函数或类似功能存在）或通过查询估算，确认`idx_order_id`的bloat ratio超过70%。该表为高并发更新表，索引自一年前创建后从未进行过REINDEX维护，导致严重膨胀，成本估算失真。

### 修复措施

在业务低峰期，对膨胀索引进行重建，并考虑建立定期索引维护任务。

**修复操作**:

- 在业务低峰期（如凌晨），在Primary节点执行：`gsql -d mydb -c 'REINDEX INDEX CONCURRENTLY idx_order_id;'`。使用CONCURRENTLY选项避免长时间锁表。
- 重建后，验证点查查询计划恢复为`Index Scan using idx_order_id`。
- 观察磁盘I/O等待时间（await）在索引重建完成后迅速回落至正常水平。
- 制定计划，对核心高更新表的重要索引，定期（如每月）检查膨胀率并执行REINDEX。
