# 业务高峰期间大量并发全表扫描导致数据库节点CPU持续饱和

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `C1-RC-01_EP-CPU_L1` |
| 生成模式 | direct |
| 根因 | C1-RC-01 — 大量并发全表扫描 |
| 表象入口 | OB-016 — CPU使用率持续超过90% |
| 入口组 | EP-CPU |
| 复杂度等级 | L2 (score=3) |
| 链路深度 | 2 |
| 涉及 OB 数 | 2 |
| 误导假设数 | 0 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 分布式
- 节点数: 6
- 数据库版本: GaussDB 6.0
- 关键配置:
  - `max_connections` = `1000`
  - `shared_buffers` = `32GB`
  - `work_mem` = `64MB`
  - `cpu_processor` = `16`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| C1-RC-01 | RC | 大量并发全表扫描 | root_cause |
| OB-001 | OB | 全表扫描（Seq Scan） | intermediate |
| OB-016 | OB | CPU使用率持续超过90% | surface |

### 因果边

- **C1-RC-01** → **OB-001**: 由于业务查询模式改变，多个应用实例同时发起对大型表的无索引条件查询，导致数据库优化器为这些查询生成全表扫描（Seq Scan）的执行计划。
- **OB-001** → **OB-016**: 大量并发查询同时进行全表扫描，需要从磁盘或内存中顺序读取大量数据页并进行处理，计算密集型操作（如数据过滤、行投影）导致数据库进程CPU使用率急剧上升并持续超过90%。

## 诊断过程

### 告警触发 [T+0m]

监控平台触发CPU使用率告警，显示某业务数据库的多个DN节点CPU使用率持续超过95%，告警持续10分钟未恢复。

**观察到的现象**: OB-016

### 排查过程 [T+5m]

登录问题最严重的DN节点，使用gsql连接数据库，首先检查当前活跃会话和正在执行的SQL。

**观察到的现象**: OB-001, OB-018

**执行的命令**:

```sql
gsql -d postgres -p 25308 -c "SELECT pid, usename, application_name, state, query FROM dbe_perf.session_stat_activity WHERE state='active' ORDER BY query_start;"
```

```sql
gsql -d postgres -p 25308 -c "SELECT query, calls, total_time, rows, shared_blks_hit, shared_blks_read FROM dbe_perf.statement ORDER BY total_time DESC LIMIT 10;"
```

```sql
top -c -p `head -1 /proc/`pidof gaussdb`/task/ | awk '{print $1}'`
```

**关键发现**: 发现大量活跃会话（超过50个）正在执行相似的查询语句，查询内容涉及同一张大型业务表（约5亿行），且查询条件均未使用索引列。top命令显示gaussdb进程CPU占用率接近100%，用户态（us）占比极高。

**考虑的假设**: C1-RC-02, C1-RC-04, C1-RC-01
**排除的假设**: C1-RC-02（高并发短查询CPU争抢）：检查查询语句，发现并非简单键值查询，而是涉及多列过滤和聚合的复杂查询，单次执行时间较长，不符合‘短查询’特征。, C1-RC-04（不合理并行查询配置）：检查执行计划（通过EXPLAIN ANALYZE），发现这些查询并未使用并行查询特性（max_dop=1），且系统并行度参数配置正常。

### 根因确认 [T+15m]

进一步分析查询的执行计划，确认CPU消耗的来源。

**确认根因**: C1-RC-01
**证据**: 对其中一个典型查询执行EXPLAIN (ANALYZE, BUFFERS)命令，结果显示执行计划为‘Seq Scan on large_business_table’，该步骤消耗了99%的查询时间。同时，查询dbe_perf.statement视图，发现该模式查询在过去5分钟内的调用次数（calls）激增了上百倍，且总耗时（total_time）和读取的数据块数（shared_blks_read）同步暴涨。结合应用侧确认，得知此时恰逢一个批量数据核对任务启动，该任务并发启动了数十个实例，每个实例都在无索引条件下全量扫描该大表，导致CPU资源被瞬间打满。

### 修复措施

紧急联系业务方暂停批量核对任务，并制定长期优化方案。

**修复操作**:

- 1. 通过gsql执行`SELECT pg_terminate_backend(pid) FROM dbe_perf.session_stat_activity WHERE query LIKE '%large_business_table%' AND state='active';`，紧急终止部分正在执行的全表扫描会话，快速降低CPU负载。
- 2. 与业务开发团队沟通，要求其修改批量核对任务的逻辑，避免在高峰时段进行无索引的全表扫描，改为使用时间范围分区或增量核对。
- 3. 建议业务方对`large_business_table`表上常用的过滤条件列创建合适的索引，并更新统计信息，引导优化器选择索引扫描。
