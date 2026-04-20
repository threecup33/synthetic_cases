# Hint失效与并行配置不当叠加导致CPU持续高负载

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `B1-RC-12_EP-CPU_L4` |
| 生成模式 | direct |
| 根因 | B1-RC-12 — Hint或Plan guide失效 |
| 表象入口 | OB-016 — CPU使用率持续超过90% |
| 入口组 | EP-CPU |
| 复杂度等级 | L3 (score=11) |
| 链路深度 | 5 |
| 涉及 OB 数 | 7 |
| 误导假设数 | 2 |
| 根因汇聚数 | 2 |

## 环境信息

- 集群类型: 分布式
- 节点数: 6
- 数据库版本: GaussDB 6.0
- 关键配置:
  - `max_connections` = `1000`
  - `shared_buffers` = `32GB`
  - `max_parallel_workers_per_gather` = `8`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| B1-RC-12 | RC | Hint或Plan guide失效 | root_cause |
| C1-RC-04 | RC | 不合理并行查询配置 | root_cause |
| OB-003 | OB | 执行计划发生突变 | intermediate |
| OB-001 | OB | 全表扫描（Seq Scan） | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | intermediate |
| OB-018 | OB | pg_stat_activity显示大量active查询 | intermediate |
| OB-017 | OB | load average超过CPU核数 | intermediate |
| OB-005 | OB | 语句长时间running无进展 | intermediate |
| OB-016 | OB | CPU使用率持续超过90% | surface |

### 因果边

- **B1-RC-12** → **OB-003**: 应用层使用的/*+ indexscan(tbl idx) */ Hint因索引损坏（但未失效）导致优化器无法使用该索引，转而选择全表扫描，执行计划发生突变。
- **C1-RC-04** → **OB-003**: 全局参数max_parallel_workers_per_gather设置过高，导致优化器为大量中等规模查询生成了并行执行计划，改变了原有的串行执行路径。
- **OB-003** → **OB-001**: 执行计划突变后，原本使用索引的查询改为对大型表进行全表扫描，以获取所有数据行。
- **OB-001** → **OB-004**: 全表扫描需要读取大量数据页，导致单个查询的响应时间从毫秒级骤增至秒级。
- **OB-003** → **OB-005**: 新生成的并行执行计划在协调多个worker进程时产生额外开销，且部分worker因资源争抢而阻塞，导致语句长时间处于running状态但无实际进展。
- **OB-004** → **OB-018**: 查询响应时间变慢，导致单位时间内完成的事务减少，大量查询积压在系统中，pg_stat_activity中显示大量状态为‘active’的会话。
- **OB-005** → **OB-018**: 长时间running的语句持续占用数据库连接和后台进程，增加了活跃会话的数量。
- **OB-018** → **OB-017**: 大量活跃的数据库进程（包括并行worker）争抢CPU资源，导致操作系统进程队列长度（load average）持续超过CPU物理核数。
- **OB-017** → **OB-016**: 高负载的进程队列使得CPU始终处于繁忙状态，系统监控显示所有CPU核心的使用率持续超过90%。

## 误导假设

### 假设 1: B1-RC-01 — 缺少必要索引

- 支持该假设的 OB: OB-001, OB-004
- 排除证据: 使用gsql连接数据库，通过`\d+ tbl_order`命令确认目标表上存在复合索引`idx_order_time_user`。进一步使用`SELECT * FROM dbe_perf.statement WHERE query LIKE '%tbl_order%' ORDER BY start_time DESC LIMIT 5;`查看历史执行计划，发现故障前该查询一直使用该索引（Index Scan），排除了缺少索引的可能性。

### 假设 2: B1-RC-02 — autoanalyze被禁用或阈值过高致analyze长期未执行

- 支持该假设的 OB: OB-003
- 排除证据: 检查`postgresql.conf`，确认`autovacuum`和`autoanalyze`均为开启状态。查询`pg_catalog.pg_stat_user_tables`，确认目标表`tbl_order`的`last_analyze`和`last_autoanalyze`时间均在1小时内，且`n_mod_since_analyze`变化不大。统计信息是最新的，排除了因统计信息滞后导致计划突变的假设。

## 诊断过程

### 告警触发 [T+0m]

监控平台触发CPU使用率告警，显示业务区所有CN节点的CPU使用率持续超过95%，load average达到48（机器为16核）。业务侧反馈核心订单查询接口响应缓慢且超时率飙升。

**观察到的现象**: OB-016, OB-017

### 排查过程 [T+5m]

登录其中一个CN节点，使用gsql连接数据库，首先查看当前活动会话和慢查询。

**观察到的现象**: OB-018

**执行的命令**:

```sql
gsql -d postgres -p 25308 -c "SELECT pid, query_start, state, query FROM dbe_perf.session WHERE state='active' ORDER BY query_start LIMIT 20;"
```

```sql
top -c -u gaussdb
```

**关键发现**: `pg_stat_activity`（在GaussDB中为`dbe_perf.session`）显示大量状态为‘active’的会话，执行的SQL多为`SELECT * FROM tbl_order WHERE create_time > ? AND user_id = ?`。top命令显示多个gaussdb进程CPU占用率很高。

**考虑的假设**: B1-RC-01, B1-RC-02, B1-RC-10
**排除的假设**: B1-RC-01 (通过检查表索引排除), B1-RC-02 (通过检查统计信息时间排除), B1-RC-10 (连接数未达上限，且问题表现为单类查询慢，非全局争抢)

### 排查过程 [T+20m]

针对泛滥的订单查询，抓取一个典型会话的当前执行计划，并与历史正常计划进行对比。同时检查系统参数。

**观察到的现象**: OB-003, OB-001, OB-005

**执行的命令**:

```sql
gsql -d postgres -p 25308 -c "EXPLAIN (ANALYZE, VERBOSE) SELECT * FROM tbl_order WHERE create_time > '2024-10-14' AND user_id = '10086';"
```

```sql
gsql -d postgres -p 25308 -c "SHOW max_parallel_workers_per_gather;"
```

**关键发现**: 1. 当前执行计划显示为`Parallel Seq Scan on tbl_order`，而故障前该查询的计划（从历史视图`dbe_perf.statement`中回顾）为`Index Scan using idx_order_time_user on tbl_order`。执行计划发生突变。2. 参数`max_parallel_workers_per_gather`被设置为8。当前计划使用了6个并行worker。

**考虑的假设**: B1-RC-09, B1-RC-12, C1-RC-04

### 根因确认 [T+35m]

深入分析计划突变原因。联系应用开发人员，确认其SQL中使用了`/*+ indexscan(tbl_order idx_order_time_user) */`优化器Hint。检查索引状态，并分析为何Hint未生效。

**执行的命令**:

```sql
gsql -d postgres -p 25308 -c "SELECT * FROM pg_catalog.pg_index WHERE indexrelid = 'idx_order_time_user'::regclass;"
```

```sql
gsql -d postgres -p 25308 -c "SELECT * FROM dbe_perf.global_statement_history WHERE query LIKE '%tbl_order%' AND query LIKE '%indexscan%' ORDER BY start_time DESC LIMIT 1;"
```

**确认根因**: B1-RC-12, C1-RC-04
**证据**: 1. 索引`idx_order_time_user`的状态`indisvalid`为`t`，但`indisready`为`f`。调查发现约在告警前1小时，有运维人员对该索引执行了`REINDEX CONCURRENTLY`，但操作被意外中断，导致索引处于`INVALID`状态（在GaussDB中表现为`indisready=false`）。优化器无法使用此索引，导致Hint失效。2. 由于全局并行度参数`max_parallel_workers_per_gather`设置过高（8），在索引不可用后，优化器倾向于为这个全表扫描生成并行计划。两个因素叠加：Hint失效导致全表扫描，高并行度配置导致大量并行进程被拉起，共同引发了CPU资源的急剧消耗和系统负载飙升。

### 修复措施

分两步进行修复：首先紧急降低并行度以减少资源消耗，然后修复索引状态以根治问题。

**修复操作**:

- 1. 在业务低峰期，使用`gs_guc reload -Z coordinator -N all -I all -c 'max_parallel_workers_per_gather=2'`动态降低所有CN节点的并行度，立即缓解CPU压力。
- 2. 在维护窗口，对`idx_order_time_user`索引重新执行完整的`REINDEX INDEX CONCURRENTLY idx_order_time_user;`操作，确保索引恢复正常状态(`indisready=true`)。
- 3. 审核并规范`REINDEX CONCURRENTLY`操作流程，避免中断。
