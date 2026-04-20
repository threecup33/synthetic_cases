# 因autovacuum禁用导致表膨胀引发全表扫描，进而造成CPU持续高负载

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `B1-RC-03_EP-CPU_L1` |
| 生成模式 | direct |
| 根因 | B1-RC-03 — autovacuum被禁用或配置不当 |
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
  - `autovacuum` = `off`
  - `shared_buffers` = `32GB`
  - `work_mem` = `64MB`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| B1-RC-03 | RC | autovacuum被禁用或配置不当 | root_cause |
| OB-001 | OB | 全表扫描（Seq Scan） | intermediate |
| OB-016 | OB | CPU使用率持续超过90% | surface |

### 因果边

- **B1-RC-03** → **OB-001**: 由于autovacuum被禁用，导致表上的死元组（dead tuples）无法被及时清理，表膨胀严重。优化器基于过时的统计信息（n_dead_tup/n_live_tup比例失真）和膨胀的页面数，错误地认为全表扫描比使用索引的成本更低，从而生成了大量全表扫描的执行计划。
- **OB-001** → **OB-016**: 大量并发查询执行全表扫描，需要顺序读取大量数据页并进行过滤计算，这属于CPU密集型操作。高并发的全表扫描导致数据库进程（主要是backend进程）持续占用CPU资源，使得整个节点的CPU使用率持续超过90%。

## 诊断过程

### 告警触发 [T+0m]

DBA收到监控系统告警，显示数据库主节点CPU使用率持续超过95%，持续时间超过30分钟。通过操作系统命令 `top` 观察，发现 `gaussdb` 进程占用了绝大部分CPU资源。

**观察到的现象**: OB-016

### 排查过程 [T+5m]

DBA首先连接到数据库，检查当前活跃会话和正在执行的SQL，以定位消耗CPU的源头。

**观察到的现象**: OB-001, OB-004

**执行的命令**:

```sql
gsql -d postgres -c "SELECT pid, query, state, wait_event_type, wait_event FROM dbe_perf.session WHERE state='active' ORDER BY query_start;"
```

```sql
gsql -d postgres -c "SELECT query, calls, total_time, mean_time, rows FROM dbe_perf.statement ORDER BY total_time DESC LIMIT 10;"
```

**关键发现**: 发现大量活跃会话正在执行几个相似的业务查询，这些查询的执行时间（mean_time）从平时的几十毫秒飙升到了数秒。通过 `EXPLAIN (ANALYZE, BUFFERS)` 分析其中一个慢查询，发现其执行计划从之前的“Index Scan”变成了“Seq Scan”（全表扫描），扫描的行数（rows）远大于实际返回的行数。

**考虑的假设**: B1-RC-01, B1-RC-02, B1-RC-03
**排除的假设**: B1-RC-01（缺少必要索引）：检查表结构，确认相关查询字段上存在索引。, B1-RC-02（autoanalyze被禁用）：检查 `pg_stat_all_tables`，发现 `last_autoanalyze` 时间较近，说明analyze有执行。

### 根因确认 [T+20m]

DBA怀疑是表膨胀导致优化器误判。进一步检查表的膨胀情况和autovacuum状态。

**确认根因**: B1-RC-03
**证据**: 执行命令 `gsql -d postgres -c "SELECT schemaname, relname, n_live_tup, n_dead_tup, last_autovacuum FROM pg_stat_all_tables WHERE n_dead_tup > 1000 ORDER BY n_dead_tup DESC LIMIT 5;"`，发现核心业务表的 `n_dead_tup`（死元组数量）高达数百万，而 `last_autovacuum` 列为空，表明从未执行过autovacuum。检查数据库参数 `gsql -d postgres -c 'SHOW autovacuum;'`，返回结果为 `off`。确认根因为全局禁用了autovacuum，导致死元组堆积，表严重膨胀，进而引发优化器选择低效的全表扫描计划，消耗大量CPU。

### 修复措施

临时启用autovacuum并手动清理膨胀最严重的表，长期则需合理配置autovacuum参数并监控其运行状态。

**修复操作**:

- 在业务低峰期，通过 `gsql` 执行 `VACUUM (VERBOSE, ANALYZE) schema_name.table_name;` 手动清理核心业务表。
- 修改数据库配置文件 `postgresql.conf`，将 `autovacuum` 参数设置为 `on`，并调整 `autovacuum_vacuum_scale_factor` 和 `autovacuum_analyze_scale_factor` 为更敏感的值（如0.01）。
- 执行 `gs_ctl reload` 重新加载配置，使autovacuum参数生效。
- 添加监控项，定期检查 `pg_stat_all_tables` 中的 `n_dead_tup` 比例和 `last_autovacuum` 时间。
