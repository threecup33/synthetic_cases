# Hint失效导致关键业务查询全表扫描，引发CPU持续高负载

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `B1-RC-12_EP-CPU_L2` |
| 生成模式 | direct |
| 根因 | B1-RC-12 — Hint或Plan guide失效 |
| 表象入口 | OB-016 — CPU使用率持续超过90% |
| 入口组 | EP-CPU |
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
  - `enable_hint` = `on`
  - `enable_force_vector_engine` = `off`
  - `work_mem` = `64MB`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| B1-RC-12 | RC | Hint或Plan guide失效 | root_cause |
| OB-001 | OB | 全表扫描（Seq Scan） | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | intermediate |
| OB-016 | OB | CPU使用率持续超过90% | surface |

### 因果边

- **B1-RC-12** → **OB-001**: 由于Hint失效，优化器未能使用预期的索引扫描计划，而是选择了全表扫描作为执行计划。
- **OB-001** → **OB-004**: 全表扫描需要顺序读取大量数据页，导致单个查询的I/O和CPU消耗显著增加，响应时间变长。
- **OB-004** → **OB-016**: 大量并发查询因执行计划劣化而变慢，导致更多查询积压并同时执行，CPU密集型操作（如数据过滤、计算）的并发度激增，使CPU使用率持续处于高位。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发CPU使用率告警，显示主库节点CPU使用率持续超过95%，持续时间超过10分钟。

**观察到的现象**: OB-016

### 排查过程 [T+5m]

登录主库节点，使用gsql连接数据库，首先检查当前活跃会话和慢查询。

**观察到的现象**: OB-004, OB-018

**执行的命令**:

```sql
gsql -d postgres -p 5432 -c "SELECT pid, query_start, state, query FROM pg_stat_activity WHERE state='active' ORDER BY query_start;"
```

```sql
gsql -d postgres -p 5432 -c "SELECT query, calls, total_time, rows FROM dbe_perf.statement_history WHERE dbname='prod_db' AND total_time > 1000 ORDER BY total_time DESC LIMIT 10;"
```

**关键发现**: 发现大量活跃会话在执行同一个报表查询，其执行时间远超历史基线（从平均200ms升至15s以上）。statement_history显示该查询的调用次数和总耗时在告警时段内急剧上升。

**考虑的假设**: B1-RC-01, B1-RC-02, B1-RC-04
**排除的假设**: B1-RC-01：检查目标表确认存在相关索引，且索引状态正常。, B1-RC-02：检查pg_stat_user_tables，目标表的last_analyze时间在近期，统计信息并非陈旧。, B1-RC-04：检查查询计划，未发现明显的磁盘排序（temp file）迹象，且work_mem配置充足。

### 根因确认 [T+20m]

深入分析问题查询的执行计划，并与历史正常计划进行对比。

**确认根因**: B1-RC-12
**证据**: 使用EXPLAIN (ANALYZE, BUFFERS)分析问题查询，发现其执行计划为全表扫描（Seq Scan）。而根据应用开发文档，该查询应使用/*+ indexscan(table_name idx_name) */ Hint来强制使用索引。进一步检查，发现该表近期因业务变更增加了一个新的计算列，优化器在生成计划时，由于Hint语法或上下文环境（如计算列导致的条件变化）未被正确处理，导致Hint失效，优化器选择了它认为成本更低的全表扫描计划。通过gsql设置debug_print_plan查看详细优化日志，确认Hint未被采纳。

### 修复措施

临时规避并长期修复Hint失效问题。

**修复操作**:

- 【临时措施】在业务低峰期，使用gsql对该问题查询使用set param方式临时调整优化器行为，例如：`set enable_seqscan=off;`，强制优化器考虑索引扫描。
- 【根本解决】与开发团队复核查询Hint的语法和适用性。修正Hint写法，并考虑使用更稳定的Plan Guide（如通过dbe_perf.create_plan_guide）来固定该查询的执行计划。
- 【预防】在测试环境加强SQL审核，对核心查询的Hint进行版本升级和Schema变更后的回归验证。
