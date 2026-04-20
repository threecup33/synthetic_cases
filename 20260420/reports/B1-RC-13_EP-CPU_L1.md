# 绑定变量首次执行参数误导，引发全表扫描导致CPU持续高负载

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `B1-RC-13_EP-CPU_L1` |
| 生成模式 | direct |
| 根因 | B1-RC-13 — 绑定变量偏斜（bind peeking） |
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
  - `plan_cache_mode` = `auto`
  - `enable_auto_analyze` = `on`
  - `autovacuum` = `on`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| B1-RC-13 | RC | 绑定变量偏斜（bind peeking） | root_cause |
| OB-001 | OB | 全表扫描（Seq Scan） | intermediate |
| OB-016 | OB | CPU使用率持续超过90% | surface |

### 因果边

- **B1-RC-13** → **OB-001**: 应用使用绑定变量执行查询，首次执行时传入了一个高选择性的参数值（如user_id=100），优化器基于此值生成了使用索引的高效计划并缓存。后续大量查询传入低选择性的参数值（如status=0），但由于计划已缓存，优化器未重新评估，仍使用原计划，导致大量查询错误地使用了索引扫描，而实际数据分布更适合全表扫描，最终优化器在部分查询中选择了全表扫描。
- **OB-001** → **OB-016**: 大量并发查询错误地选择了全表扫描，需要顺序读取大量数据页并进行过滤，产生了极高的CPU计算负载（数据解压、谓词计算、行投影），导致数据库进程CPU使用率持续超过90%。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发CPU使用率告警，显示数据库主节点CPU使用率持续超过95%，持续时间超过10分钟。通过gsql连接数据库，使用top命令确认gaussdb进程CPU占用率极高。

**观察到的现象**: OB-016

### 排查过程 [T+5m]

首先排查活跃会话，确认高CPU负载的来源。

**观察到的现象**: OB-005

**执行的命令**:

```sql
gsql -d postgres -c "SELECT pid, query_start, state, query FROM dbe_perf.session WHERE state='active' ORDER BY query_start LIMIT 20;"
```

**关键发现**: 发现大量活跃会话在执行同一个查询模式：`SELECT * FROM order_table WHERE status = $1 AND create_time > $2`，状态为'running'。查询时间已持续数秒到数十秒不等。

**考虑的假设**: C1-RC-01, B1-RC-01
**排除的假设**: C1-RC-01：虽然现象是CPU高，但初步查看查询语句，where条件字段`status`和`create_time`上均有索引，理论上不应引发全表扫描。, B1-RC-01：检查表结构确认`status`和`create_time`字段上确实存在复合索引，排除完全缺少索引的可能。

### 排查过程 [T+15m]

进一步分析慢查询的执行计划。抓取一个正在运行的会话的查询计划。

**观察到的现象**: OB-001, OB-003

**执行的命令**:

```sql
gsql -d postgres -c "SELECT queryid, query, plan FROM dbe_perf.statement WHERE query LIKE '%order_table%status%' ORDER BY total_time DESC LIMIT 1;"
```

**关键发现**: 获取到该查询的缓存计划，显示优化器选择了对`order_table`进行全表扫描（Seq Scan），尽管`status`字段有索引。计划中显示预估行数极低（rows=10），但实际表`order_table`有数千万行，`status=0`的记录占比超过70%。

**考虑的假设**: B1-RC-02, B1-RC-11
**排除的假设**: B1-RC-02：检查`pg_stat_all_tables`，确认`order_table`的`last_analyze`时间在几小时前，统计信息并非严重滞后。, B1-RC-11：手动执行`ANALYZE order_table;`后，问题查询的缓存计划仍未改变，执行依然慢，排除单纯统计信息采样偏差。

### 根因确认 [T+30m]

怀疑是绑定变量窥视（bind peeking）导致计划缓存了不适用于当前参数值的执行计划。检查该查询计划首次生成时的参数。

**执行的命令**:

```sql
gsql -d postgres -c "SELECT query, plan FROM dbe_perf.statement_history WHERE query LIKE '%order_table%status%' ORDER BY start_time ASC LIMIT 1;"
```

**确认根因**: B1-RC-13
**证据**: 从历史语句视图中发现，该绑定变量查询首次被执行时，传入的参数是`status=3`（表示'已完成'）。`status=3`的记录在表中占比不足1%，优化器基于此高选择性生成了使用索引扫描的高效计划并缓存。后续业务高峰期，应用传入的参数主要是`status=0`（表示'待处理'，占比70%），但优化器复用了为`status=3`生成的索引扫描计划，导致大量随机I/O和回表，性能极差。在某些情况下，优化器甚至选择了全表扫描作为替代方案，进一步加剧了CPU消耗。这符合绑定变量偏斜（bind peeking）的典型特征：计划基于首次执行时的参数值生成，不适用于后续不同的数据分布。

### 修复措施

解决绑定变量偏斜问题，并临时缓解CPU压力。

**修复操作**:

- 1. 临时措施：在业务低峰期，使用`gsql`连接数据库，执行`DEALLOCATE ALL;`或重启对应应用连接池，清空所有会话的计划缓存，迫使查询重新生成计划。
- 2. 长期优化：建议应用层修改，对`status`这种低选择性的查询条件，考虑使用动态SQL（如`EXECUTE IMMEDIATE`拼接参数值）或Hint（如`/*+ SeqScan(order_table) */`）来引导优化器。同时，评估是否可以将`status=0`的数据归档到历史表，减少主表数据量。
- 3. 监控：将相关查询加入慢查询监控，并定期审查其执行计划。
