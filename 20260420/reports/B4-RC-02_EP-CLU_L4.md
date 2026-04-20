# 分布式集群因慢查询耗尽线程池导致服务不可用

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `B4-RC-02_EP-CLU_L4` |
| 生成模式 | direct |
| 根因 | B4-RC-02 — 大量慢查询长期占用线程 |
| 表象入口 | OB-041 — 集群进入不可用状态 |
| 入口组 | EP-CLU |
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
  - `thread_pool_size` = `256`
  - `max_connections` = `5000`
  - `work_mem` = `64MB`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| B4-RC-02 | RC | 大量慢查询长期占用线程 | root_cause |
| B1-RC-01 | RC | 缺少必要索引 | root_cause |
| OB-001 | OB | 全表扫描（Seq Scan） | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | intermediate |
| OB-005 | OB | 语句长时间running无进展 | intermediate |
| OB-014 | OB | 线程池队列积压 | intermediate |
| OB-015 | OB | 活跃线程数达到配置上限 | intermediate |
| OB-042 | OB | 客户端连接全部被拒绝 | intermediate |
| OB-041 | OB | 集群进入不可用状态 | surface |

### 因果边

- **B1-RC-01** → **OB-001**: 由于缺少必要的索引，优化器无法生成高效的索引扫描计划，只能选择全表扫描来执行查询。
- **OB-001** → **OB-004**: 全表扫描需要顺序读取大量数据页，导致单个查询的I/O和CPU消耗剧增，响应时间显著变长。
- **OB-004** → **B4-RC-02**: 响应时间异常升高的查询变成了慢查询，这些慢查询执行时间远超预期，长时间占用分配给它们的线程资源。
- **B4-RC-02** → **OB-015**: 大量线程被慢查询长期占用，无法释放回线程池，导致活跃线程数迅速达到线程池配置的最大值（thread_pool_size）。
- **OB-015** → **OB-014**: 当所有活跃线程都被占用后，新到达的客户端连接请求无法立即分配到线程，只能在队列中等待，形成积压。
- **OB-014** → **OB-042**: 线程池队列积压到一定程度，连接管理器（CM）或数据库本身为了保护系统，开始拒绝新的客户端连接请求。
- **OB-042** → **OB-041**: 所有客户端连接都被拒绝，业务应用完全无法访问数据库，从业务视角看，集群服务已不可用。
- **OB-004** → **OB-005**: 部分全表扫描的查询在执行过程中，由于资源争抢或数据量过大，长时间处于‘running’状态，但没有任何进展。

## 误导假设

### 假设 1: B4-RC-01 — 线程池大小配置不足

- 支持该假设的 OB: OB-014, OB-015
- 排除证据: DBA通过gsql连接数据库后，查询参数 `show thread_pool_size;` 显示值为256。同时检查系统规格，该CN节点为32核CPU，根据GaussDB最佳实践，此配置是充足的。历史监控显示，在业务高峰期的过去一周内，活跃线程数从未超过180，远低于上限，排除了静态配置不足的可能性。

### 假设 2: B4-RC-03 — 长事务持有线程不释放

- 支持该假设的 OB: OB-005, OB-015
- 排除证据: DBA查询 `pg_stat_activity` 视图，使用 `state='idle in transaction'` 过滤，未发现任何长时间处于空闲状态的事务。同时，检查 `dbe_perf.wait_events` 视图，未观察到大量事务因等待锁而挂起。大部分长时间运行的会话状态为 `active`，且对应的查询正在执行，并非单纯持锁不释放的事务。

## 诊断过程

### 告警触发 [T+0m]

监控平台触发严重告警，显示业务应用大量连接数据库失败，错误信息为'Connection refused'。集群状态看板显示，多个业务模块的可用性跌至0%。

**观察到的现象**: OB-041

### 排查过程 [T+5m]

DBA首先通过集群管理工具cm_ctl检查集群整体状态。发现所有DN节点状态正常，但其中一个CN节点的连接数异常。通过gsql尝试直连该CN，发现连接缓慢且偶尔失败。成功连接后，立即检查当前活动会话和线程池状态。

**观察到的现象**: OB-015, OB-014

**执行的命令**:

```sql
cm_ctl query -Cvid
```

```sql
gsql -h <cn_ip> -p <port> -d postgres -U sysdba -c "SELECT count(*) FROM pg_stat_activity WHERE state='active';"
```

```sql
gsql -h <cn_ip> -p <port> -d postgres -U sysdba -c "SELECT * FROM dbe_perf.thread_wait_status WHERE thread_name LIKE 'Worker%' AND status='busy';"
```

```sql
gsql -h <cn_ip> -p <port> -d postgres -U sysdba -c "show thread_pool_size;"
```

**关键发现**: 1. cm_ctl显示集群所有节点在线。2. 活跃会话数高达255，接近thread_pool_size(256)。3. 所有工作线程状态均为'busy'。4. 线程池配置为256，符合预期。初步怀疑线程池资源耗尽。

**考虑的假设**: B4-RC-01, B4-RC-03
**排除的假设**: B4-RC-01 (配置检查正常), B4-RC-03 (未发现空闲长事务)

### 排查过程 [T+15m]

排除配置和长事务问题后，聚焦于正在执行的SQL。分析占用线程的活跃会话，发现大量会话执行时间超过5分钟，且执行的是同一个报表查询的变体。进一步分析这些查询的执行计划。

**观察到的现象**: OB-005, OB-001, OB-004

**执行的命令**:

```sql
gsql -h <cn_ip> -p <port> -d postgres -U sysdba -c "SELECT pid, query_start, state, query FROM pg_stat_activity WHERE state='active' ORDER BY query_start LIMIT 10;"
```

```sql
gsql -h <cn_ip> -p <port> -d mydb -U appuser -c "EXPLAIN (ANALYZE, BUFFERS) SELECT * FROM sales_fact WHERE sale_date > '2023-01-01' AND region_id = ?;" -- 替换为实际观察到的慢SQL
```

**关键发现**: 1. 排名前10的活跃会话都在执行对`sales_fact`大表的查询，执行时间均超过300秒。2. 对其中一个查询执行EXPLAIN ANALYZE，发现其执行计划为全表扫描（Seq Scan），预计行数与实际行数相差巨大（上亿行），且没有使用`region_id`上的索引。3. 检查表结构，确认`region_id`字段有索引，但优化器未选择。

**考虑的假设**: B1-RC-01

### 根因确认 [T+25m]

深入分析优化器行为。检查`sales_fact`表的统计信息，发现由于该表近期有大量数据批量导入，但未及时更新统计信息，导致优化器对数据分布判断严重失真，低估了`region_id=特定值`的行数，从而错误地选择了全表扫描而非索引扫描。大量并发执行的此类慢查询迅速耗尽了CN节点的线程池资源。

**确认根因**: B4-RC-02
**证据**: 1. 查询 `SELECT last_analyze, n_mod_since_analyze FROM pg_stat_all_tables WHERE relname = 'sales_fact';` 显示`last_analyze`是3天前，而`n_mod_since_analyze`高达数千万，表明统计信息严重过期。2. 结合执行计划分析，确认是统计信息滞后导致索引未被使用，产生全表扫描，进而生成大量慢查询。这些慢查询长期占用工作线程，是导致线程池耗尽和集群服务不可用的直接根因。根本的索引缺失问题（B1-RC-01）是诱发慢查询的深层原因。

### 修复措施

采取紧急措施恢复服务，并进行根本性修复。

**修复操作**:

- 1. 紧急操作：通过`cm_ctl`对该CN节点执行主备切换，将流量切至备CN，快速恢复业务。
- 2. 在问题CN上，终止部分最耗时的慢查询会话以释放线程：`SELECT pg_terminate_backend(pid) FROM pg_stat_activity WHERE query LIKE '%sales_fact%' AND state='active' AND duration > INTERVAL '300 sec' LIMIT 50;`
- 3. 根本修复：在业务低峰期，对`sales_fact`表执行`ANALYZE`以更新统计信息。
- 4. 优化：考虑为`sales_fact`表创建更合适的复合索引，并评估调整`autovacuum_analyze_scale_factor`参数以更频繁地更新大表的统计信息。
