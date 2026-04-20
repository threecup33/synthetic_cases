# Hint失效引发全表扫描导致磁盘I/O饱和

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `B1-RC-12_EP-DIO_L2` |
| 生成模式 | direct |
| 根因 | B1-RC-12 — Hint或Plan guide失效 |
| 表象入口 | OB-028 — 磁盘I/O等待率高（await持续高） |
| 入口组 | EP-DIO |
| 复杂度等级 | L2 (score=4) |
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
  - `shared_buffers` = `16GB`
  - `max_connections` = `1000`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| B1-RC-12 | RC | Hint或Plan guide失效 | root_cause |
| OB-001 | OB | 全表扫描（Seq Scan） | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | intermediate |
| OB-028 | OB | 磁盘I/O等待率高（await持续高） | surface |

### 因果边

- **B1-RC-12** → **OB-001**: 由于Hint失效，优化器未能使用预期的索引扫描，而是选择了全表扫描作为执行计划。
- **OB-001** → **OB-004**: 全表扫描需要读取大量数据页，导致单个查询的物理I/O和CPU消耗显著增加，响应时间变长。
- **OB-004** → **OB-028**: 大量并发执行的慢查询（全表扫描）持续产生高强度的磁盘读取请求，超过了存储子系统的处理能力，导致I/O队列堆积和等待时间（await）持续升高。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发磁盘I/O等待率（await）持续超过50ms的告警，持续10分钟。主库节点磁盘使用率正常（~60%），但iostat显示磁盘util接近100%，await高达80ms。

**观察到的现象**: OB-028

### 排查过程 [T+5m]

登录主库，检查当前活跃会话和资源使用情况。发现大量活跃查询，CPU使用率也偏高（~70%）。

**观察到的现象**: OB-004, OB-018

**执行的命令**:

```sql
gsql -d postgres -c "SELECT pid, query, state, wait_event_type, wait_event FROM dbe_perf.session_stat_activity WHERE state='active' AND application_name NOT LIKE 'gs_%';"
```

```sql
gsql -d postgres -c "SELECT datname, pid, usename, application_name, client_addr, state, query_start, now()-query_start as duration, query FROM dbe_perf.session_stat_activity WHERE state='active' ORDER BY duration DESC LIMIT 10;"
```

**关键发现**: 发现多个来自同一业务应用的会话，执行时间超过30秒，查询语句类似，均为对核心交易表 `t_order` 的条件查询（WHERE order_date >= ... AND status = ...）。

**考虑的假设**: B1-RC-01, B1-RC-02, C4-RC-01
**排除的假设**: B1-RC-01：检查 `t_order` 表，确认在 `order_date` 和 `status` 字段上存在复合索引 `idx_order_date_status`。, B1-RC-02：检查 `t_order` 表的 `last_analyzed` 时间，发现是1小时前，统计信息较新。, C4-RC-01：虽然I/O等待高，但这是结果而非原因。需要找到导致高I/O的查询行为。

### 根因确认 [T+20m]

对其中一个慢查询执行 `EXPLAIN (ANALYZE, BUFFERS)`，分析其执行计划。

**执行的命令**:

```sql
gsql -d mydb -c "EXPLAIN (ANALYZE, BUFFERS) SELECT * FROM t_order WHERE order_date >= '2024-01-01' AND status = 'PAID' LIMIT 100;"
```

**确认根因**: B1-RC-12
**证据**: 执行计划显示优化器选择了 `Seq Scan on t_order`，过滤了约2000万行中的500万行，耗时极长。而该SQL在应用代码中使用了 `/*+ indexscan(t_order idx_order_date_status) */` 的优化器Hint。进一步检查发现，由于近期对该表执行了 `ALTER TABLE t_order ALTER COLUMN status TYPE varchar(20)`，修改了 `status` 字段的数据类型，导致原有Hint中引用的索引列数据类型与查询条件中的常量（字符串'PAID'）在优化器内部处理时产生了隐式类型转换的歧义，使得Hint被优化器忽略（失效）。

### 修复措施

修复Hint，使其适应新的数据类型，并考虑使用更稳定的Plan Guide（openGauss的Plan Hint绑定功能）替代代码内嵌Hint。

**修复操作**:

- 紧急修改应用SQL中的Hint，将 `/*+ indexscan(t_order idx_order_date_status) */` 修改为 `/*+ indexscan(t_order (order_date, status)) */` （使用列名而非索引名，避免因索引变更或列类型变更导致失效）。
- 在业务低峰期，使用 `dbe_perf.create_plan_guide` 为该SQL模式创建执行计划绑定，强制使用索引扫描。
- 清理无效的Hint，并建立SQL审核流程，对涉及DDL变更的SQL进行Hint有效性复查。
