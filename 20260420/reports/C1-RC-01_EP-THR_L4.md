# 促销活动期间因索引缺失与高并发查询导致线程池队列积压

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `C1-RC-01_EP-THR_L4` |
| 生成模式 | direct |
| 根因 | C1-RC-01 — 大量并发全表扫描 |
| 表象入口 | OB-014 — 线程池队列积压 |
| 入口组 | EP-THR |
| 复杂度等级 | L3 (score=11) |
| 链路深度 | 5 |
| 涉及 OB 数 | 7 |
| 误导假设数 | 2 |
| 根因汇聚数 | 2 |

## 环境信息

- 集群类型: 分布式
- 节点数: 3
- 数据库版本: GaussDB 6.0
- 关键配置:
  - `max_thread_num` = `200`
  - `thread_pool_attr` = `'16,200,2'`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| C1-RC-01 | RC | 大量并发全表扫描 | root_cause |
| B1-RC-01 | RC | 缺少必要索引 | root_cause |
| OB-001 | OB | 全表扫描（Seq Scan） | intermediate |
| OB-016 | OB | CPU使用率持续超过90% | intermediate |
| OB-017 | OB | load average超过CPU核数 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | intermediate |
| OB-005 | OB | 语句长时间running无进展 | intermediate |
| OB-015 | OB | 活跃线程数达到配置上限 | intermediate |
| OB-014 | OB | 线程池队列积压 | surface |

### 因果边

- **C1-RC-01** → **OB-001**: 业务应用在促销活动期间，并发执行大量针对大表的查询，这些查询由于缺少索引而触发全表扫描。
- **B1-RC-01** → **OB-001**: 核心交易表的查询条件字段上缺少索引，导致优化器无法选择索引扫描，只能选择全表扫描。
- **OB-001** → **OB-016**: 大量并发全表扫描需要顺序读取大量数据页并进行处理，导致数据库进程CPU使用率急剧上升，持续超过90%。
- **OB-016** → **OB-017**: 高CPU使用率导致大量进程处于可运行状态，等待CPU时间片，系统负载平均值（load average）因此持续超过CPU物理核心数。
- **OB-017** → **OB-004**: 系统负载过高，CPU资源成为瓶颈，导致每个查询获取CPU时间片的等待时间变长，整体查询响应时间异常升高。
- **OB-004** → **OB-005**: 查询响应时间变长，使得原本应在秒级完成的查询长时间处于'running'状态，从应用角度看就是语句长时间无进展。
- **OB-005** → **OB-015**: 大量长时间运行的查询持续占用数据库服务线程，导致活跃线程数（active_session）迅速达到线程池配置的最大值（max_thread_num）。
- **OB-015** → **OB-014**: 当活跃线程数达到上限后，新的连接请求无法立即分配到服务线程，只能进入等待队列，导致线程池队列出现积压，应用端观察到连接排队或超时。

## 误导假设

### 假设 1: C1-RC-02 — 高并发短查询CPU争抢

- 支持该假设的 OB: OB-016, OB-017
- 排除证据: 通过 `gsql -c "SELECT query, state, now()-query_start AS duration FROM dbe_perf.session WHERE state='active';"` 观察，发现大量活跃会话的查询语句是复杂的多表关联查询，且执行时间已超过10秒，并非毫秒级的短查询。同时，`pg_stat_statements` 视图显示平均执行时间（mean_time）较高的语句消耗了绝大部分DB时间，排除了大量短查询争抢CPU的可能性。

### 假设 2: C1-RC-03 — autovacuum进程CPU占用过高

- 支持该假设的 OB: OB-016
- 排除证据: 通过 `gsql -c "SELECT pid, usename, application_name, query_start, state, query FROM dbe_perf.session WHERE application_name LIKE '%autovacuum%' OR query LIKE '%vacuum%';"` 检查，发现当前没有正在运行的autovacuum进程。同时，查询 `pg_stat_activity` 和操作系统 `top` 命令，确认高CPU消耗的进程PID均为普通的业务查询后端进程，而非autovacuum worker进程。

## 诊断过程

### 告警触发 [T+0m]

业务大促开始后不久，监控平台连续告警：数据库连接池出现大量排队，应用日志显示大量数据库连接超时错误。通过CM管理界面查看，CN节点状态正常，但连接数告警。

**观察到的现象**: OB-014

### 排查过程 [T+5m]

DBA首先登录问题CN节点，检查数据库运行状态和资源使用情况。

**观察到的现象**: OB-015, OB-016, OB-017

**执行的命令**:

```sql
gsql -p 25308 -d postgres -c "SELECT count(*), state FROM dbe_perf.session GROUP BY state;"
```

```sql
gsql -p 25308 -d postgres -c "SHOW thread_pool_status;"
```

```sql
top -b -n 1 | head -20
```

**关键发现**: 1. `dbe_perf.session` 显示大量会话状态为 'active'。2. `thread_pool_status` 显示 'active_session' 计数为200（等于max_thread_num），'waiting_session' 计数持续增长。3. `top` 显示 `gaussdb` 进程CPU使用率高达95%，系统负载（load average）达到48（机器为32核）。

**考虑的假设**: C1-RC-02, C1-RC-03
**排除的假设**: C1-RC-02 (通过分析活跃会话查询特征排除), C1-RC-03 (通过确认无活跃autovacuum进程排除)

### 根因确认 [T+15m]

排除短查询和autovacuum干扰后，聚焦分析消耗CPU资源的活跃查询。通过执行计划分析和系统视图，定位到问题根源。

**确认根因**: C1-RC-01, B1-RC-01
**证据**: 1. 执行 `gsql -c "SELECT queryid, query, calls, total_time, mean_time, rows FROM dbe_perf.statement ORDER BY total_time DESC LIMIT 5;"`，发现TOP 5语句消耗了超过80%的DB时间，且均涉及同一张大表 `order_detail`。
2. 对其中一条典型语句执行 `EXPLAIN (ANALYZE, BUFFERS) SELECT ... FROM order_detail WHERE create_date > '2024-01-01' AND region='华东';`，执行计划明确显示 `Seq Scan on order_detail`，过滤大量行（rows_removed_by_filter很高）。
3. 检查表索引：`\d+ order_detail` 显示 `create_date` 和 `region` 字段上均无独立或联合索引。
4. 结合业务确认，大促活动导致针对该表的并发查询量激增，每个查询都触发全表扫描，共同导致了CPU资源耗尽和线程池饱和。

### 修复措施

采取紧急措施缓解问题，并进行根本性修复。

**修复操作**:

- 1. 紧急与业务方协调，在业务低峰期（通过CM暂时将部分流量切到备CN），在 `order_detail` 表的 `(create_date, region)` 字段上创建联合索引：`CREATE INDEX CONCURRENTLY idx_ord_detail_date_region ON order_detail(create_date, region);`。
- 2. 优化引发全表扫描的TOP SQL语句，确保其使用新索引。
- 3. 复盘监控体系，增加对 `dbe_perf.statement` 中全表扫描语句的监控告警。
- 4. 评估 `thread_pool_attr` 配置是否需根据业务峰值调整（此为长期优化）。
