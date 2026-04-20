# 高并发业务查询因Hint失效触发全表扫描，导致数据库节点CPU持续饱和

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `B1-RC-12_EP-CPU_L1` |
| 生成模式 | direct |
| 根因 | B1-RC-12 — Hint或Plan guide失效 |
| 表象入口 | OB-016 — CPU使用率持续超过90% |
| 入口组 | EP-CPU |
| 复杂度等级 | L2 (score=3) |
| 链路深度 | 2 |
| 涉及 OB 数 | 2 |
| 误导假设数 | 0 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 分布式
- 节点数: 3
- 数据库版本: GaussDB 6.0
- 关键配置:
  - `max_process_memory` = `32GB`
  - `shared_buffers` = `8GB`
  - `work_mem` = `64MB`
  - `max_connections` = `1000`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| B1-RC-12 | RC | Hint或Plan guide失效 | root_cause |
| OB-001 | OB | 全表扫描（Seq Scan） | intermediate |
| OB-016 | OB | CPU使用率持续超过90% | surface |

### 因果边

- **B1-RC-12** → **OB-001**: 关键业务查询中使用了/*+ indexscan(tbl idx_name) */的优化器Hint，强制使用索引扫描。但该索引因维护不当导致Bloat过高，优化器在生成执行计划时，虽然收到了Hint，但内部成本估算认为全表扫描成本更低，最终选择忽略Hint，执行了全表扫描。
- **OB-001** → **OB-016**: 该业务查询并发度高，且访问的表数据量巨大（数千万行）。原本高效的索引扫描被替换成全表扫描后，每次查询都需要顺序读取整个表的所有数据块，导致CPU需要处理的数据量激增。高并发下，大量全表扫描查询同时执行，CPU资源被密集的元组解析、条件过滤等操作耗尽，使用率持续超过90%。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发告警，显示业务访问的某个数据节点（DN）CPU使用率持续超过95%，持续时间超过10分钟。告警来源为操作系统监控。同时，业务侧反馈该节点对应的部分查询响应时间（RT）有显著升高。

**观察到的现象**: OB-016

### 排查过程 [T+5m]

DBA登录到告警的DN节点，首先确认系统负载。使用top命令确认是gaussdb进程占用了绝大部分CPU。随后通过gsql连接数据库，查询当前活跃会话。

**观察到的现象**: OB-018

**执行的命令**:

```sql
top -c -p `pidof gaussdb`
```

```sql
gsql -p 40000 -d postgres -c "SELECT datname, usename, application_name, state, query FROM pg_stat_activity WHERE state='active' ORDER BY query_start;"
```

**关键发现**: 发现大量活跃会话在执行同一条SELECT语句，状态均为‘active’。该语句来自一个核心业务应用。

**考虑的假设**: C1-RC-01, B1-RC-01, B1-RC-12
**排除的假设**: C1-RC-01：虽然现象是大量并发查询，但初步查看语句结构复杂，不像是简单的全表扫描广告。需要进一步分析执行计划。, B1-RC-01：该表已知有多个索引，理论上不应缺少索引。

### 根因确认 [T+15m]

DBA对问题查询语句进行分析。首先获取其当前执行计划，发现优化器选择了全表扫描（Seq Scan）。但检查应用代码和DBA记录，该查询明确使用了优化器Hint以强制使用某个索引（idx_order_date）。进一步检查该索引的状态。

**执行的命令**:

```sql
gsql -p 40000 -d mydb -c "EXPLAIN (ANALYZE, BUFFERS) /* 原问题SQL，带Hint */ SELECT ... FROM orders /*+ indexscan(orders idx_order_date) */ WHERE order_date > '2023-01-01' AND status='PENDING';"
```

```sql
gsql -p 40000 -d mydb -c "SELECT schemaname, tablename, indexname, avg_leaf_density FROM dbe_perf.stat_user_indexes WHERE indexname='idx_order_date';"
```

```sql
gsql -p 40000 -d mydb -c "SELECT pg_relation_size('idx_order_date') as index_size, pg_relation_size('orders') as table_size;"
```

**确认根因**: B1-RC-12
**证据**: 1. EXPLAIN输出显示执行计划为‘Seq Scan on orders’，并未使用Hint指定的‘idx_order_date’索引，证明Hint失效。2. 查询dbe_perf.stat_user_indexes发现idx_order_date索引的avg_leaf_density（平均叶子密度）仅为15%，表明索引膨胀（Bloat）极其严重。3. 计算得出该索引大小接近原表的70%。优化器在计算索引扫描成本时，会考虑索引的物理大小和预计的随机I/O成本。由于索引膨胀严重，其预估成本已远超全表扫描成本，因此优化器选择忽略Hint，采用成本更低的（但实际性能更差的）全表扫描计划。

### 修复措施

根本原因是索引膨胀导致优化器成本估算偏差，进而使Hint失效。临时解决方案是强制刷新该表的统计信息，并在线重建索引以消除Bloat。长期方案是建立索引维护巡检机制。

**修复操作**:

- 1. 在业务低峰期，对该表执行ANALYZE VERBOSE orders;以更新统计信息。
- 2. 执行在线索引重建：ALTER INDEX idx_order_date REINDEX;
- 3. 重建后，再次执行问题查询，EXPLAIN显示计划已正确使用索引扫描，CPU使用率回落至正常水平（<30%）。
- 4. 将索引膨胀检查加入日常巡检项，对膨胀率超过30%的索引制定自动重建策略。
