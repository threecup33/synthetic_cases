# 核心交易表缺少索引引发全表扫描，导致数据库CPU持续高负载

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `B1-RC-01_EP-CPU_L3` |
| 生成模式 | direct |
| 根因 | B1-RC-01 — 缺少必要索引 |
| 表象入口 | OB-016 — CPU使用率持续超过90% |
| 入口组 | EP-CPU |
| 复杂度等级 | L2 (score=7) |
| 链路深度 | 4 |
| 涉及 OB 数 | 5 |
| 误导假设数 | 1 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 主备
- 节点数: 2
- 数据库版本: openGauss 5.0.0
- 关键配置:
  - `work_mem` = `64MB`
  - `shared_buffers` = `16GB`
  - `max_connections` = `1000`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| B1-RC-01 | RC | 缺少必要索引 | root_cause |
| OB-001 | OB | 全表扫描（Seq Scan） | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | intermediate |
| OB-018 | OB | pg_stat_activity显示大量active查询 | intermediate |
| OB-017 | OB | load average超过CPU核数 | intermediate |
| OB-016 | OB | CPU使用率持续超过90% | surface |

### 因果边

- **B1-RC-01** → **OB-001**: 由于核心业务表缺少对高频查询条件字段（如`user_id`, `order_time`）的索引，优化器无法选择索引扫描，只能生成全表扫描的执行计划。
- **OB-001** → **OB-004**: 全表扫描需要顺序读取大量数据页，导致单个查询的I/O和CPU消耗显著增加，查询响应时间从毫秒级劣化到秒级甚至分钟级。
- **OB-004** → **OB-018**: 查询响应时间变长，导致每个查询在数据库连接中保持`active`状态的时间延长。在并发量不变的情况下，系统中同时处于`active`状态的会话数（`pg_stat_activity.state='active'`）显著增加。
- **OB-018** → **OB-017**: 大量长时间运行的`active`查询持续消耗CPU资源，导致操作系统进程队列长度（load average）不断累积，最终超过服务器的CPU核心数。
- **OB-017** → **OB-016**: 高负载（load average）意味着大量进程在等待或使用CPU，直接表现为操作系统监控中CPU使用率（user+sys）持续超过90%。

## 误导假设

### 假设 1: B1-RC-02 — autoanalyze被禁用或阈值过高致analyze长期未执行

- 支持该假设的 OB: OB-001, OB-004
- 排除证据: DBA通过gsql连接数据库，查询`pg_stat_all_tables`视图，发现相关业务表的`last_analyze`和`last_autoanalyze`时间均在最近几小时内，且`n_mod_since_analyze`值很小。同时，检查`postgresql.conf`确认`autovacuum`和`autoanalyze`相关参数（如`autovacuum_analyze_threshold`, `autovacuum_analyze_scale_factor`）均为默认开启状态，未发现配置异常。这排除了统计信息过时导致优化器误判的可能性。

## 诊断过程

### 告警触发 [T+0m]

运维监控平台触发CPU使用率告警，显示主库节点CPU使用率持续超过95%，load average达到32（机器为16核）。业务侧反馈核心交易查询接口响应缓慢，部分请求超时。

**观察到的现象**: OB-016, OB-017

### 排查过程 [T+5m]

DBA首先登录问题主库，使用gsql查看当前活动会话和资源消耗情况。

**观察到的现象**: OB-018, OB-004

**执行的命令**:

```sql
top -c -u omm
```

```sql
gsql -p 26000 -d postgres -c "SELECT pid, usename, application_name, state, query, query_start, now()-query_start as duration FROM pg_stat_activity WHERE state='active' ORDER BY duration DESC LIMIT 10;"
```

**关键发现**: 操作系统top命令确认GaussDB进程占用大量CPU。`pg_stat_activity`显示有大量长时间运行（duration>30s）的`active`查询，查询语句均为针对`t_order`表的条件查询，且WHERE子句包含`user_id`和`order_time`字段。

**考虑的假设**: B1-RC-01, B1-RC-02
**排除的假设**: B1-RC-02：通过检查统计信息更新时间和相关配置，排除了统计信息滞后的可能。

### 根因确认 [T+20m]

DBA进一步分析慢查询的执行计划，并检查相关表的索引定义。

**执行的命令**:

```sql
gsql -p 26000 -d postgres -c "EXPLAIN (ANALYZE, BUFFERS) SELECT * FROM t_order WHERE user_id = 12345 AND order_time > '2024-01-01';"
```

```sql
gsql -p 26000 -d postgres -c "\d+ t_order"
```

```sql
gsql -p 26000 -d postgres -c "SELECT schemaname, tablename, last_analyze, last_autoanalyze, n_mod_since_analyze FROM pg_stat_all_tables WHERE tablename = 't_order';"
```

**确认根因**: B1-RC-01
**证据**: 1. `EXPLAIN`结果显示执行计划为`Seq Scan on t_order`，过滤条件`Filter: ((user_id = 12345) AND (order_time > '2024-01-01'::date))`，计划行数估算与实际行数偏差不大，但实际执行时间长达数秒，`Buffers: shared hit=xxxxx`显示读取了大量缓冲块。
2. `\d+ t_order`命令输出显示，`t_order`表仅有主键`order_id`上的索引，在`user_id`和`order_time`字段上均无索引。
3. 结合之前已排除统计信息问题，确认根因为缺少针对高频查询条件组合（`user_id`, `order_time`）的必要索引，导致所有此类查询均进行全表扫描。

### 修复措施

为高频查询条件创建复合索引，并评估对写入性能的影响。

**修复操作**:

- 1. 在业务低峰期，使用gsql执行DDL：`CREATE INDEX CONCURRENTLY idx_order_user_time ON t_order(user_id, order_time);`。
2. 创建索引后，再次执行相同查询的`EXPLAIN ANALYZE`，确认执行计划已变为`Index Scan using idx_order_user_time`，响应时间恢复至毫秒级。
3. 观察监控，CPU使用率和load average在索引生效后半小时内逐渐回落至正常水平（<30%）。
