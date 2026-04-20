# 统计信息采样偏差导致关键查询计划突变引发CPU告警

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `B1-RC-11_EP-CPU_L2` |
| 生成模式 | direct |
| 根因 | B1-RC-11 — 统计信息采样偏差致数据分布判断失真 |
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
  - `autovacuum` = `on`
  - `default_statistics_target` = `100`
  - `enable_auto_analyze` = `on`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| B1-RC-11 | RC | 统计信息采样偏差致数据分布判断失真 | root_cause |
| OB-003 | OB | 执行计划发生突变 | intermediate |
| OB-001 | OB | 全表扫描（Seq Scan） | intermediate |
| OB-016 | OB | CPU使用率持续超过90% | surface |

### 因果边

- **B1-RC-11** → **OB-003**: 由于统计信息采样率不足或采样方法导致对数据分布（如某个字段的极值或数据倾斜）判断错误，优化器基于失真的统计信息生成了与实际情况不符的执行计划，导致计划突变。
- **OB-003** → **OB-001**: 失真的统计信息可能让优化器低估了索引扫描的成本，或者高估了过滤条件的选择性，从而错误地选择了全表扫描（Seq Scan）而非更高效的索引扫描。
- **OB-001** → **OB-016**: 全表扫描需要顺序读取表中的所有数据页并进行过滤，这是一个CPU密集型操作。当大量并发查询或单个大表查询错误地采用全表扫描时，会急剧增加CPU的计算负载，导致CPU使用率持续高位。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发CPU使用率告警，显示数据库主节点CPU使用率持续超过95%，load average达到8（4核CPU）。业务侧反馈核心交易查询响应变慢。

**观察到的现象**: OB-016, OB-017

### 排查过程 [T+10m]

登录主节点，使用gsql连接数据库，首先查看当前活跃会话和正在执行的SQL。发现多个会话在执行同一个涉及大表`t_order`的查询，且状态均为‘active’。通过`explain analyze`分析其中一个会话的查询计划，发现该查询未使用`idx_order_time`索引，而是进行了全表扫描。对比历史执行计划（通过`dbe_perf.statement_history`或运维记录），确认该查询计划发生了突变。

**观察到的现象**: OB-018, OB-003, OB-001

**执行的命令**:

```sql
top -c
```

```sql
gsql -d postgres -c "SELECT pid, query, state FROM pg_stat_activity WHERE state='active' AND query NOT LIKE '%pg_stat_activity%' ORDER BY query_start;"
```

```sql
gsql -d postgres -c "EXPLAIN (ANALYZE, BUFFERS) SELECT * FROM t_order WHERE order_time > '2024-01-01' AND status = 'PAID';"
```

```sql
gsql -d postgres -c "SELECT queryid, query, planid FROM dbe_perf.statement_history WHERE query LIKE '%t_order%' ORDER BY start_time DESC LIMIT 5;"
```

**关键发现**: 1. 多个活跃会话在执行同一核心查询。2. 该查询当前执行计划为对`t_order`表的全表扫描，过滤大量行。3. 历史执行计划显示该查询曾稳定使用`idx_order_time`索引。

**考虑的假设**: B1-RC-01, B1-RC-02, B1-RC-11
**排除的假设**: B1-RC-01（缺少必要索引）：检查确认`idx_order_time`索引存在且未被损坏（通过`\d+ t_order`和`REINDEX VERBOSE`测试）。, B1-RC-02（autoanalyze未执行）：检查`pg_stat_all_tables`，确认`t_order`表的`last_analyze`和`last_autoanalyze`时间均为近期，表明自动分析已执行。

### 根因确认 [T+30m]

怀疑统计信息可能不准确。检查`t_order`表的统计信息详情，特别是`order_time`和`status`字段的直方图边界和最常见值。发现`order_time`字段的统计信息中，最大值远小于实际表中的最大值（大量新数据在统计信息收集之后插入）。同时，`status='PAID'`的选择性被严重低估。这是由于默认的`default_statistics_target`（100）和自动分析采用的采样方法，未能捕捉到近期数据倾斜（大量`PAID`状态订单集中在最近时间）的真实分布。优化器基于这些失真的统计信息，错误地认为索引扫描成本高于全表扫描。

**确认根因**: B1-RC-11
**证据**: 1. 执行`SELECT tablename, attname, histogram_bounds FROM pg_stats WHERE tablename='t_order' AND attname IN ('order_time', 'status');`，显示`order_time`的直方图边界最大值远小于`SELECT MAX(order_time) FROM t_order;`的结果。2. 执行`SELECT most_common_vals, most_common_freqs FROM pg_stats WHERE tablename='t_order' AND attname='status';`，显示`'PAID'`的出现频率被严重低估。这证实了统计信息失真。

### 修复措施

手动收集该表更准确的统计信息，并考虑调整相关表的统计信息收集策略。

**修复操作**:

- 使用`ANALYZE VERBOSE t_order;`命令，以更高的采样率（默认）重新收集`t_order`表的统计信息。
- 观察查询计划是否恢复为使用索引。确认后，业务查询响应时间和CPU使用率恢复正常。
- 长期措施：评估并对数据增长快、数据分布易倾斜的关键业务表，提高`default_statistics_target`或使用`ALTER TABLE ... ALTER COLUMN ... SET STATISTICS`命令设置更大的统计目标，并可能调整`autoanalyze`的触发阈值（`autovacuum_analyze_threshold`等）。
