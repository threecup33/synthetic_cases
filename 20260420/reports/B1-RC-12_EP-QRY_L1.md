# Hint失效导致核心报表查询性能急剧下降

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `B1-RC-12_EP-QRY_L1` |
| 生成模式 | direct |
| 根因 | B1-RC-12 — Hint或Plan guide失效 |
| 表象入口 | OB-004 — 查询响应时间异常升高 |
| 入口组 | EP-QRY |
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
  - `enable_hint` = `on`
  - `enable_force_vector_engine` = `off`
  - `enable_opfusion` = `off`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| B1-RC-12 | RC | Hint或Plan guide失效 | root_cause |
| OB-001 | OB | 全表扫描（Seq Scan） | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | surface |

### 因果边

- **B1-RC-12** → **OB-001**: 由于Hint失效，优化器未能按照预期的索引扫描路径执行，而是选择了成本更低的全表扫描计划。
- **OB-001** → **OB-004**: 全表扫描需要读取表中的所有数据页，导致I/O和CPU消耗急剧增加，查询响应时间从毫秒级飙升至分钟级。

## 诊断过程

### 告警触发 [T+0m]

DBA收到业务部门投诉，核心报表系统的一个关键查询（`report_daily_summary`）响应时间从平时的约100ms突然上升到超过5分钟，导致前端应用超时。

**观察到的现象**: OB-004

### 排查过程 [T+10m]

DBA登录主库，使用gsql连接到数据库，首先检查当前活动会话和慢查询。

**观察到的现象**: OB-004, OB-005

**执行的命令**:

```sql
gsql -d postgres -p 5432 -c "SELECT pid, query_start, state, query FROM dbe_perf.session WHERE query LIKE '%report_daily_summary%' AND state = 'active';"
```

```sql
gsql -d postgres -p 5432 -c "SELECT query, total_time, calls FROM dbe_perf.statement_history WHERE query LIKE '%report_daily_summary%' ORDER BY total_time DESC LIMIT 5;"
```

**关键发现**: 发现该查询正在执行，且运行时间已超过5分钟。历史记录显示，该查询过去平均执行时间为100ms，但最近一次执行耗时超过300秒。

**考虑的假设**: B1-RC-01, B1-RC-06, B1-RC-12
**排除的假设**: B1-RC-01：检查相关表`t_order`的索引，发现`idx_order_date`索引存在且状态正常。, B1-RC-06：检查`t_order`表的死元组比例，`n_dead_tup`仅为总行数的0.1%，远低于阈值，且autovacuum运行正常。

### 根因确认 [T+25m]

DBA进一步分析该查询的执行计划，并与历史正常计划进行对比。

**确认根因**: B1-RC-12
**证据**: 使用`EXPLAIN (VERBOSE, COSTS)`分析问题查询，发现其执行计划为对`t_order`表的全表扫描（Seq Scan）。而该查询的SQL文本中明确使用了Hint `/*+ indexscan(t_order idx_order_date) */` 来强制使用日期索引。进一步检查数据库参数`enable_hint`为on，但通过`gsql`的`\d+`命令查看表结构，发现`t_order`表的`order_date`字段在近期从`date`类型修改为`timestamp`类型以支持更细粒度。Hint中指定的索引`idx_order_date`是基于旧的`date`类型创建的，在字段类型变更后，该索引虽然物理存在，但优化器在考虑Hint时，由于数据类型不精确匹配（Hint绑定到旧类型），导致Hint被安全地忽略，优化器选择了它认为成本更低的全表扫描计划。

### 修复措施

修复Hint使其与当前表结构匹配，并重建索引以确保最优性能。

**修复操作**:

- 1. 立即终止长时间运行的查询会话：`SELECT pg_terminate_backend(pid);`
- 2. 修改应用SQL中的Hint，将索引名更新为基于新`timestamp`类型重建的索引名，或使用更通用的Hint形式。
- 3. 为`t_order(order_date)`字段基于`timestamp`类型创建新的高效索引：`CREATE INDEX CONCURRENTLY idx_order_date_ts ON t_order(order_date);`
- 4. 更新应用SQL，将Hint修改为`/*+ indexscan(t_order idx_order_date_ts) */`。
- 5. 验证修复后，查询执行计划恢复为索引扫描，响应时间回到100ms左右。
