# 核心交易表索引膨胀致全表扫描，引发磁盘I/O饱和

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `B1-RC-05_EP-DIO_L1` |
| 生成模式 | direct |
| 根因 | B1-RC-05 — 索引长期未REINDEX维护 |
| 表象入口 | OB-028 — 磁盘I/O等待率高（await持续高） |
| 入口组 | EP-DIO |
| 复杂度等级 | L2 (score=3) |
| 链路深度 | 2 |
| 涉及 OB 数 | 2 |
| 误导假设数 | 0 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 主备
- 节点数: 3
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
| OB-001 | OB | 全表扫描（Seq Scan） | intermediate |
| OB-028 | OB | 磁盘I/O等待率高（await持续高） | surface |

### 因果边

- **B1-RC-05** → **OB-001**: 核心业务表上的B树索引因长期未进行REINDEX维护，内部结构严重膨胀（Bloat），导致索引扫描效率急剧下降。优化器基于失真的统计信息（如`pg_stat_all_indexes.idx_scan`成本估算）判断使用索引的成本高于全表扫描，从而在查询计划中放弃使用索引，转而选择全表扫描。
- **OB-001** → **OB-028**: 大量并发查询因执行计划突变而执行全表扫描，需要从磁盘读取大量数据页（heap pages）。这导致存储设备的I/O队列深度（queue depth）急剧增加，I/O等待时间（await）持续处于高位，表现为磁盘I/O饱和。

## 诊断过程

### 告警触发 [T+0m]

监控平台触发告警，显示数据库主节点（Primary）所在服务器的磁盘I/O等待时间（await）持续超过100ms，使用率接近100%。同时，业务侧反馈多个核心交易查询响应时间（RT）从平时的毫秒级飙升至数秒。

**观察到的现象**: OB-028, OB-004

### 排查过程 [T+10m]

登录主节点，首先排除系统层和存储硬件问题。使用`iostat -x 1`确认是数据库进程（gaussdb）导致的高I/O。随后连接到数据库，检查当前活跃会话和慢SQL。

**观察到的现象**: OB-005, OB-018

**执行的命令**:

```sql
gsql -d postgres -c "SELECT pid, query_start, state, query FROM dbe_perf.session WHERE state='active' ORDER BY query_start LIMIT 20;"
```

```sql
gsql -d postgres -c "SELECT query, calls, total_time, rows FROM dbe_perf.statement_history WHERE dbname='trade_db' AND total_time > 1000 ORDER BY total_time DESC LIMIT 10;"
```

**关键发现**: 发现大量活跃会话在执行同一条涉及`orders`表的SELECT语句，状态为`active`，已运行数秒。从`dbe_perf.statement_history`中确认该语句历史平均执行时间仅50ms，现在已超过5秒。

**考虑的假设**: B1-RC-01, B1-RC-02, B1-RC-04, C4-RC-01
**排除的假设**: B1-RC-01（缺少必要索引）：检查`orders`表，确认查询条件列`order_date`和`customer_id`上存在联合索引`idx_orders_date_customer`。, B1-RC-04（work_mem不足）：检查执行计划，未发现明显的`Disk Spill`（临时文件）操作。且`work_mem`配置为64MB，对于该查询通常足够。, C4-RC-01（随机读负载突增）：未发现其他异常的大批量随机读作业。I/O模式与全表扫描的顺序读更为匹配。

### 根因确认 [T+25m]

深入分析问题SQL的执行计划，并检查相关索引的健康状况。

**确认根因**: B1-RC-05
**证据**: 1. 使用`EXPLAIN (ANALYZE, BUFFERS)`分析问题SQL，发现优化器选择了对`orders`表的全表扫描（Seq Scan），而放弃了本该使用的索引`idx_orders_date_customer`。计划中显示`Filter`条件，但无`Index Cond`。
2. 检查该索引的膨胀情况：`SELECT schemaname, tablename, indexname, pg_relation_size(indexrelid) as index_size, idx_scan FROM pg_stat_all_indexes WHERE tablename='orders';` 发现`idx_orders_date_customer`的`idx_scan`值近期骤降，但索引体积异常巨大（超过20GB）。
3. 进一步使用`SELECT n_dead_tup, last_vacuum, last_autovacuum FROM pg_stat_all_tables WHERE relname='orders';` 确认表上有一定死元组，但autovacuum运行正常。
4. 关键证据：使用`SELECT * FROM gs_index_advise('SELECT * FROM orders WHERE order_date > $1 AND customer_id = $2');`（模拟）或直接计算索引膨胀率（需估算），结合历史维护记录，发现该索引自半年前创建后从未进行过`REINDEX`或`VACUUM FULL`操作。长期的UPDATE/DELETE操作导致索引内部产生大量无效的“死”条目，结构臃肿，使得索引扫描的预估成本变得极高，触发优化器选择全表扫描。

### 修复措施

在业务低峰期，对膨胀的索引进行重建，并优化维护策略。

**修复操作**:

- 1. 在业务低峰期（如凌晨），在Primary节点上执行索引重建：`gsql -d trade_db -c 'SET maintenance_work_mem TO "2GB"; REINDEX INDEX CONCURRENTLY idx_orders_date_customer;'`。使用CONCURRENTLY选项避免锁表。
- 2. 重建后，立即执行`ANALYZE orders;`更新统计信息。
- 3. 验证修复效果：问题SQL的执行计划恢复为高效的索引扫描，执行时间回落至毫秒级。服务器磁盘I/O等待时间（await）恢复正常水平。
- 4. 制定预防性维护计划：将核心业务表的大索引纳入定期维护窗口，通过调度任务周期性检查索引膨胀率（例如查询`pg_stat_all_indexes`并结合估算公式），对超过阈值的索引安排`REINDEX CONCURRENTLY`。
