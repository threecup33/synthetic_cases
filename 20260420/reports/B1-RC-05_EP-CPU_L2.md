# 核心交易表索引膨胀致全表扫描，引发CPU持续高负载

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `B1-RC-05_EP-CPU_L2` |
| 生成模式 | direct |
| 根因 | B1-RC-05 — 索引长期未REINDEX维护 |
| 表象入口 | OB-016 — CPU使用率持续超过90% |
| 入口组 | EP-CPU |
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
  - `work_mem` = `64MB`
  - `shared_buffers` = `32GB`
  - `max_connections` = `1000`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| B1-RC-05 | RC | 索引长期未REINDEX维护 | root_cause |
| OB-001 | OB | 全表扫描（Seq Scan） | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | intermediate |
| OB-016 | OB | CPU使用率持续超过90% | surface |

### 因果边

- **B1-RC-05** → **OB-001**: 由于核心交易表的索引长期未进行REINDEX维护，索引页内部产生大量碎片和死元组，导致索引的物理结构变得稀疏，索引扫描（Index Scan）的成本急剧上升，优化器在生成执行计划时，基于错误的成本估算，错误地选择了全表扫描（Seq Scan）作为更优的执行路径。
- **OB-001** → **OB-004**: 原本应通过高效索引定位少量数据的查询，被迫转为全表扫描，需要顺序读取表中的所有数据页。这导致单条查询需要处理的数据量剧增，I/O和CPU消耗显著上升，查询响应时间（RT）因此异常升高。
- **OB-004** → **OB-016**: 业务高峰期，大量并发查询的执行计划都退化为全表扫描。每个查询都需要消耗大量CPU资源进行数据过滤和计算。高并发下，大量CPU密集型操作叠加，导致数据库进程的CPU使用率持续超过90%，系统负载（load average）也随之飙升。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发CPU使用率告警，显示数据库主节点CPU使用率持续超过95%，持续15分钟。同时，业务侧反馈核心交易查询响应缓慢，部分页面超时。

**观察到的现象**: OB-016

### 排查过程 [T+5m]

登录主节点，首先使用gsql连接数据库，检查当前活跃会话和慢查询。

**观察到的现象**: OB-004, OB-005

**执行的命令**:

```sql
gsql -d postgres -c "SELECT pid, query_start, state, query FROM pg_stat_activity WHERE state='active' AND backend_type='client backend' ORDER BY query_start;"
```

```sql
gsql -d postgres -c "SELECT * FROM dbe_perf.statement_history WHERE finish_time > now() - interval '30 minutes' ORDER BY duration desc LIMIT 10;"
```

**关键发现**: 发现大量活跃会话在执行同一条核心交易查询（SELECT * FROM t_order WHERE user_id=? AND create_time>?），状态为‘active’，已运行数秒至数十秒。statement_history显示该查询近期平均耗时从毫秒级增长到秒级。

**考虑的假设**: C1-RC-01, C1-RC-02, B1-RC-01
**排除的假设**: C1-RC-01 (大量并发全表扫描)：初步怀疑，但需要确认执行计划。, C1-RC-02 (高并发短查询CPU争抢)：查询已变慢，非短查询特征。, B1-RC-01 (缺少必要索引)：表上已有(user_id, create_time)复合索引，理论上不应全表扫描。

### 根因确认 [T+20m]

深入分析问题查询的执行计划，并检查相关索引的健康状况。

**确认根因**: B1-RC-05
**证据**: 1. 使用EXPLAIN ANALYZE分析问题查询，发现优化器选择了Seq Scan on t_order，而非使用现有的idx_user_time索引。计划显示Seq Scan需要扫描约1亿行，成本极高。
2. 检查索引状态：`SELECT schemaname, tablename, indexname, pg_relation_size(indexname::regclass) as index_size, (pgstatindex(indexname::regclass)).avg_leaf_density as leaf_density FROM pg_stat_user_indexes WHERE tablename='t_order';` 发现idx_user_time索引体积异常庞大（约15GB），且leaf_density（叶子页密度）低于30%，表明索引膨胀严重，内部碎片多。
3. 查询索引最后一次维护时间：`SELECT last_vacuum, last_autovacuum, last_analyze, last_autoanalyze FROM pg_stat_user_tables WHERE relname='t_order';` 结合运维记录，确认该表近半年未进行过手动REINDEX操作。Autovacuum仅清理死元组，无法重组索引结构。索引膨胀导致扫描成本估算失真，是执行计划突变的根本原因。

### 修复措施

在业务低峰期，对膨胀的索引进行重建，并考虑建立定期索引维护策略。

**修复操作**:

- 1. 评估业务影响后，在备库执行 `REINDEX INDEX CONCURRENTLY idx_user_time;` 在线重建索引（openGauss 5.0支持）。
- 2. 重建后，主库索引切换，再次执行问题查询，执行计划恢复为高效的Index Scan，响应时间恢复至毫秒级。
- 3. 观察主节点CPU使用率在索引重建完成后迅速回落至正常水平（20%-30%）。
- 4. 制定计划，将核心表索引的定期REINDEX纳入月度维护窗口。
