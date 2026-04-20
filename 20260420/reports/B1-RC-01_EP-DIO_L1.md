# 核心交易表缺少索引导致磁盘I/O饱和与查询响应延迟

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `B1-RC-01_EP-DIO_L1` |
| 生成模式 | direct |
| 根因 | B1-RC-01 — 缺少必要索引 |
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
- 数据库版本: GaussDB 6.0
- 关键配置:
  - `shared_buffers` = `32GB`
  - `work_mem` = `64MB`
  - `max_connections` = `1000`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| B1-RC-01 | RC | 缺少必要索引 | root_cause |
| OB-001 | OB | 全表扫描（Seq Scan） | intermediate |
| OB-028 | OB | 磁盘I/O等待率高（await持续高） | surface |

### 因果边

- **B1-RC-01** → **OB-001**: 由于目标表缺少针对查询条件列的索引，优化器无法生成高效的索引扫描计划，只能选择全表扫描（Seq Scan）来执行查询。
- **OB-001** → **OB-028**: 高并发查询同时执行全表扫描，需要从磁盘读取大量数据页，导致存储设备的I/O队列深度（queue depth）和平均等待时间（await）急剧上升，表现为磁盘I/O饱和。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发告警，显示数据库主节点（Primary）所在服务器的磁盘I/O等待时间（await）持续超过100ms，远高于正常基线（<10ms）。同时，应用侧报告多个核心交易查询响应时间从毫秒级飙升至数秒，部分交易超时。

**观察到的现象**: OB-028, OB-004

### 排查过程 [T+5m]

登录主节点，首先使用操作系统命令（iostat）确认磁盘I/O等待高，并排除其他进程干扰。随后连接数据库，检查当前活跃会话和慢查询。

**观察到的现象**: OB-018, OB-004

**执行的命令**:

```sql
iostat -x 1 10
```

```sql
gsql -d postgres -c "SELECT pid, query, state, wait_event_type, wait_event FROM dbe_perf.session WHERE state='active' AND query NOT LIKE '%dbe_perf%' ORDER BY query_start LIMIT 20;"
```

```sql
gsql -d postgres -c "SELECT datname, usename, query, total_time FROM dbe_perf.statement_history WHERE total_time > 5000 ORDER BY total_time DESC LIMIT 10;"
```

**关键发现**: iostat显示磁盘await持续在120ms以上。数据库会话中发现大量状态为‘active’的会话，其wait_event_type为‘IO’，wait_event为‘DataFileRead’。慢查询历史中，多个针对`t_order`表的查询执行时间超过5秒，查询条件均包含`customer_id`和`order_date`。

**考虑的假设**: C4-RC-01, C4-RC-02, B1-RC-01
**排除的假设**: C4-RC-01 (随机读负载突增)：检查业务日志，未发现新的随机读密集型任务上线。, C4-RC-02 (checkpoint期间full_page_writes致I/O突发)：检查pg_stat_bgwriter，checkpoint写入频率和数量正常，且告警时间点与checkpoint周期不匹配。

### 根因确认 [T+15m]

针对慢查询中频繁出现的`t_order`表查询，分析其执行计划，确认是否存在全表扫描。

**确认根因**: B1-RC-01
**证据**: 使用gsql对典型慢查询执行`EXPLAIN (ANALYZE, BUFFERS)`，发现执行计划为`Seq Scan on t_order`，且`Buffers: shared hit=XX read=YYYYY`中`read`值极高，表明大量物理读。进一步检查表结构，确认在`customer_id`和`order_date`列上均无索引。查询`dbe_perf.stat_all_tables`，该表的`seq_scan`和`seq_tup_read`计数在告警时段内急剧上升。

### 修复措施

在业务低峰期，为`t_order`表创建复合索引，以覆盖高频查询条件。

**修复操作**:

- gsql -d business_db -c "CREATE INDEX CONCURRENTLY idx_order_customer_date ON t_order(customer_id, order_date);"
- 创建索引后，收集表统计信息：`gsql -d business_db -c \"ANALYZE t_order;\"`
- 索引生效后，监控磁盘I/O等待时间恢复正常，相关查询执行计划变为`Index Scan using idx_order_customer_date`，响应时间恢复至毫秒级。
