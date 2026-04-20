# 核心业务查询因缺少索引导致全表扫描，引发磁盘I/O瓶颈与响应时间飙升

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `B1-RC-01_EP-QRY_L2` |
| 生成模式 | direct |
| 根因 | B1-RC-01 — 缺少必要索引 |
| 表象入口 | OB-004 — 查询响应时间异常升高 |
| 入口组 | EP-QRY |
| 复杂度等级 | L2 (score=5) |
| 链路深度 | 3 |
| 涉及 OB 数 | 3 |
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

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| B1-RC-01 | RC | 缺少必要索引 | root_cause |
| OB-001 | OB | 全表扫描（Seq Scan） | intermediate |
| OB-028 | OB | 磁盘I/O等待率高（await持续高） | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | surface |

### 因果边

- **B1-RC-01** → **OB-001**: 由于表上缺少针对查询条件（如WHERE子句中的`user_id`）的索引，优化器无法生成高效的索引扫描计划，只能选择全表扫描来定位目标数据行。
- **OB-001** → **OB-028**: 全表扫描需要顺序读取表中的所有数据页，当表数据量较大时，会产生大量的物理磁盘I/O操作。高并发或频繁的全表扫描导致磁盘I/O队列饱和，I/O等待时间（await）显著升高。
- **OB-028** → **OB-004**: 磁盘I/O等待时间高意味着查询执行过程中，大量时间被消耗在等待数据从磁盘加载到内存，而非CPU计算。这直接导致单个查询的响应时间（RT）大幅增加，从毫秒级上升到秒级甚至分钟级。

## 诊断过程

### 告警触发 [T+0m]

DBA收到应用团队告警，核心交易系统中的用户订单查询接口响应时间（P99）从平时的50ms左右飙升至5秒以上，大量用户请求超时。通过监控平台查看数据库实例，发现活跃查询数正常，但平均查询执行时间异常高。

**观察到的现象**: OB-004

### 排查过程 [T+10m]

DBA登录主库，使用gsql连接数据库，首先检查当前活跃会话和慢查询。

**观察到的现象**: OB-004, OB-003

**执行的命令**:

```sql
gsql -d postgres -p 5432 -c "SELECT pid, query_start, state, query FROM pg_stat_activity WHERE state='active' AND query NOT LIKE '%pg_stat_activity%' ORDER BY query_start;"
```

```sql
gsql -d postgres -p 5432 -c "SELECT * FROM dbe_perf.statement_history WHERE query like '%SELECT * FROM orders%' ORDER BY start_time DESC LIMIT 10;"
```

**关键发现**: 发现大量正在执行的查询语句模式相同：`SELECT * FROM orders WHERE user_id = $1 AND status = 'active'`，且执行时间都已超过数秒。从`dbe_perf.statement_history`中确认该语句近期执行计划发生了变化，执行时间显著变长。

**考虑的假设**: B1-RC-02, B1-RC-04, B1-RC-01
**排除的假设**: B1-RC-02：检查`pg_stat_user_tables`，确认`orders`表的`last_analyze`和`last_autoanalyze`时间均在最近几小时内，统计信息是最新的。, B1-RC-04：检查系统I/O监控，发现磁盘util和await指标在查询高峰时持续处于高位，但`temp_files`目录并未异常增长，且查询计划中未显示明显的`Disk Spill`，因此排除work_mem不足导致的磁盘排序/Hash溢出。

### 根因确认 [T+25m]

DBA深入分析问题查询的执行计划，并检查相关表的索引情况。

**执行的命令**:

```sql
gsql -d postgres -p 5432 -c "EXPLAIN (ANALYZE, BUFFERS) SELECT * FROM orders WHERE user_id = 12345 AND status = 'active';"
```

```sql
gsql -d postgres -p 5432 -c "\d+ orders"
```

```sql
gsql -d postgres -p 5432 -c "SELECT schemaname, tablename, attname FROM pg_stats WHERE tablename = 'orders' AND attname IN ('user_id', 'status');"
```

**确认根因**: B1-RC-01
**证据**: 1. `EXPLAIN`结果显示执行计划为`Seq Scan on orders`，过滤条件为`Filter: ((user_id = 12345) AND ((status)::text = 'active'::text))`，扫描行数（rows）接近全表数据量（约1000万行）。
2. `\d+ orders`命令输出显示，`orders`表上存在`orders_pkey`主键索引（在`order_id`列）和`idx_order_date`索引（在`order_date`列），但**没有**在`(user_id, status)`或`user_id`列上的索引。
3. 结合`pg_stats`确认`user_id`和`status`列均有统计信息。结论：由于缺少针对`user_id`（或`user_id, status`组合）的索引，优化器只能选择全表扫描，这是查询性能退化的根本原因。全表扫描引发了高磁盘I/O（OB-028），最终表现为响应时间升高（OB-004）。

### 修复措施

为问题查询创建合适的索引，并验证性能恢复。

**修复操作**:

- 在业务低峰期，使用gsql执行创建索引命令：`CREATE INDEX CONCURRENTLY idx_orders_user_status ON orders(user_id, status);`
- 索引创建完成后，再次执行问题查询的`EXPLAIN ANALYZE`，确认执行计划已变为`Index Scan using idx_orders_user_status on orders`，扫描行数大幅减少，执行时间恢复至毫秒级。
- 通知应用团队验证接口性能，确认响应时间已恢复正常。
