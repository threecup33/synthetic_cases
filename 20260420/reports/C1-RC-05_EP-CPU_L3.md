# 报表系统上线后数据库CPU持续告警

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `C1-RC-05_EP-CPU_L3` |
| 生成模式 | direct |
| 根因 | C1-RC-05 — 大量复杂排序/聚合并发执行 |
| 表象入口 | OB-016 — CPU使用率持续超过90% |
| 入口组 | EP-CPU |
| 复杂度等级 | L3 (score=7) |
| 链路深度 | 4 |
| 涉及 OB 数 | 5 |
| 误导假设数 | 1 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 分布式
- 节点数: 3
- 数据库版本: GaussDB 6.0
- 关键配置:
  - `max_active_statements` = `100`
  - `work_mem` = `64MB`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| C1-RC-05 | RC | 大量复杂排序/聚合并发执行 | root_cause |
| OB-002 | OB | 磁盘排序/Hash溢出（temp files生成） | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | intermediate |
| OB-005 | OB | 语句长时间running无进展 | intermediate |
| OB-014 | OB | 线程池队列积压 | intermediate |
| OB-016 | OB | CPU使用率持续超过90% | surface |

### 因果边

- **C1-RC-05** → **OB-002**: 大量并发执行的复杂排序/聚合操作，其内存需求（work_mem）总和远超节点可用内存，导致大量临时文件（temp files）被写入磁盘进行外部排序或hash溢出。
- **OB-002** → **OB-004**: 磁盘I/O成为瓶颈，原本应在内存中快速完成的排序/聚合操作，因需要读写大量临时文件，导致单个查询的响应时间显著增加。
- **OB-004** → **OB-005**: 查询响应时间变长，使得大量查询长时间处于‘active’状态，在应用视角表现为语句长时间running且无进展。
- **OB-005** → **OB-014**: 长时间运行的查询持续占用数据库工作线程（worker threads），新到达的查询请求因没有可用线程而进入队列等待，导致线程池队列积压。
- **OB-014** → **OB-016**: 队列中的查询请求一旦获得线程开始执行，其高CPU消耗的排序/聚合计算逻辑会立即占用CPU资源。大量此类查询并发执行，导致CPU使用率持续处于高位。

## 误导假设

### 假设 1: C1-RC-01 — 大量并发全表扫描

- 支持该假设的 OB: OB-016, OB-004
- 排除证据: 通过查询 `dbe_perf.statement` 视图，发现高CPU消耗的SQL语句执行计划中均包含 `Sort` 或 `Aggregate` 节点，且 `plan_rows` 与 `tuples_returned` 差异不大，说明是计划内的排序/聚合，而非因缺少索引导致的意外全表扫描。同时，`pg_stat_user_tables` 显示相关表的索引扫描比例正常，未出现异常的全表扫描激增。

## 诊断过程

### 告警触发 [T+0m]

监控平台触发CPU使用率告警，显示某业务数据库集群（3个DN节点）的CPU使用率持续超过95%，且Load Average达到核心数的3倍。业务侧反馈报表查询接口响应极慢，部分请求超时。

**观察到的现象**: OB-016, OB-017

### 排查过程 [T+5m]

登录问题最严重的DN节点，使用gsql连接数据库进行初步排查。首先查看当前活动会话和资源消耗情况。

**观察到的现象**: OB-018, OB-002

**执行的命令**:

```sql
gsql -d postgres -p 25308 -c "SELECT pid, usename, application_name, state, query, query_start FROM pg_stat_activity WHERE state='active' ORDER BY query_start;"
```

```sql
gsql -d postgres -p 25308 -c "SELECT datname, temp_files, temp_bytes FROM pg_stat_database WHERE datname NOT IN ('template0','template1','postgres');"
```

```sql
gsql -d postgres -p 25308 -c "SELECT * FROM dbe_perf.wait_events WHERE wait_status='waiting' AND wait_event='CPU';"
```

**关键发现**: 1. `pg_stat_activity` 显示大量活跃会话，其查询语句多为包含 `ORDER BY`、`GROUP BY` 和多表 `JOIN` 的复杂报表SQL。2. `pg_stat_database` 显示业务数据库的 `temp_files` 和 `temp_bytes` 在过去一小时内激增。3. `dbe_perf.wait_events` 中大部分等待事件为 `CPU`，说明进程确实在忙于计算。

**考虑的假设**: C1-RC-01, C1-RC-05
**排除的假设**: C1-RC-01：初步怀疑是大量全表扫描导致，但查看具体SQL和表结构后，发现相关表均有索引，且通过 `EXPLAIN` 分析慢SQL，其执行计划显示主要成本在 `Sort` 和 `HashAggregate` 节点，而非 `Seq Scan`。

### 根因确认 [T+20m]

深入分析具体SQL的执行计划和资源使用，确认根因。检查线程池状态和work_mem配置。

**确认根因**: C1-RC-05
**证据**: 1. 对典型慢SQL执行 `EXPLAIN (ANALYZE, BUFFERS) ...`，显示其执行计划中 `Sort` 节点处理了数百万行数据，且 `Work_mem wanted: 262144 kB` 远大于当前 `work_mem` 配置（64MB），触发了磁盘排序。`Buffers: shared hit` 比例高，说明数据已在缓存，瓶颈在CPU计算和磁盘临时文件I/O。2. 查询 `dbe_perf.thread_wait_status` 发现 `thread pool` 的 `pending` 队列长度很高。3. 业务确认刚上线了一个新的实时报表功能，该功能会并发发起数十个包含复杂分组排序的查询。

### 修复措施

采取临时限流和长期优化相结合的措施。

**修复操作**:

- 【临时】通过应用层或连接池限制该报表功能的并发查询数，缓解队列压力。
- 【优化】针对核心报表SQL，与开发人员评审业务逻辑，尝试减少排序/聚合的数据量（如增加时间过滤条件）。
- 【调优】在业务低峰期，适当调大该业务库的 `work_mem` 参数（例如从64MB调整至256MB），并监控内存使用，以减少磁盘临时文件生成。同时评估 `max_active_statements` 是否合理。
- 【架构】建议业务对非实时报表考虑使用物化视图定期预计算，将CPU消耗分散到非高峰时段。
