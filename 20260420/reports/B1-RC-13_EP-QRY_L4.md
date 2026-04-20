# 绑定变量偏斜与高并发叠加导致订单查询响应时间飙升

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `B1-RC-13_EP-QRY_L4` |
| 生成模式 | direct |
| 根因 | B1-RC-13 — 绑定变量偏斜（bind peeking） |
| 表象入口 | OB-004 — 查询响应时间异常升高 |
| 入口组 | EP-QRY |
| 复杂度等级 | L3 (score=11) |
| 链路深度 | 5 |
| 涉及 OB 数 | 7 |
| 误导假设数 | 2 |
| 根因汇聚数 | 2 |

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
| B1-RC-13 | RC | 绑定变量偏斜（bind peeking） | root_cause |
| B1-RC-10 | RC | 连接数过高致资源争抢 | root_cause |
| OB-003 | OB | 执行计划发生突变 | intermediate |
| OB-001 | OB | 全表扫描（Seq Scan） | intermediate |
| OB-028 | OB | 磁盘I/O等待率高（await持续高） | intermediate |
| OB-016 | OB | CPU使用率持续超过90% | intermediate |
| OB-017 | OB | load average超过CPU核数 | intermediate |
| OB-018 | OB | pg_stat_activity显示大量active查询 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | surface |

### 因果边

- **B1-RC-13** → **OB-003**: 应用使用绑定变量查询，首次执行时参数为高选择性值（如user_id=1），优化器生成使用索引的计划并缓存。后续查询参数变为低选择性值（如status=0，匹配大量行），但计划缓存未失效，仍使用原索引计划，导致计划突变，从高效变为低效。
- **OB-003** → **OB-001**: 由于绑定变量偏斜，原本应为全表扫描更优的低选择性查询，错误地使用了索引扫描。但该索引扫描需要回表大量数据，实际执行时，优化器在内部可能退化为近似全表扫描的行为，或索引扫描本身因回表量巨大而效率极低，在系统视图（如dbe_perf.statement）中表现为大量顺序读，等同于全表扫描的负载特征。
- **OB-001** → **OB-028**: 大量并发查询执行低效的全表扫描/大量回表操作，产生密集的随机I/O和顺序I/O，导致磁盘设备队列深度增加，I/O等待时间（await）持续升高。
- **OB-028** → **OB-004**: 高I/O等待导致每个SQL语句执行过程中需要花费大量时间等待数据页从磁盘加载，整体查询响应时间因此异常升高。
- **B1-RC-10** → **OB-018**: 应用配置的连接池过大，或突发流量导致短时间内建立了大量数据库连接，每个连接都在执行查询，使得pg_stat_activity中显示大量状态为‘active’的会话。
- **OB-018** → **OB-016**: 大量活跃的并发查询（尽管单个可能低效）争抢CPU资源进行数据解析、计算和计划执行，导致整体CPU使用率被推高至90%以上。
- **OB-016** → **OB-017**: 持续的高CPU使用率意味着有大量进程处于可运行状态或在不可中断的I/O等待后返回，导致系统负载平均值（load average）持续超过CPU物理核心数。
- **OB-017** → **OB-004**: 高系统负载导致进程调度延迟增加，数据库进程获得CPU时间片的等待时间变长，进一步加剧了每个查询的响应时间，与I/O等待叠加，共同导致响应时间异常升高。

## 误导假设

### 假设 1: B1-RC-01 — 缺少必要索引

- 支持该假设的 OB: OB-001, OB-003
- 排除证据: DBA检查了慢查询语句涉及的`orders`表，发现`status`和`user_id`字段上均存在索引。通过`gsql`执行`\d+ orders`确认索引存在且有效。进一步使用`EXPLAIN (analyze, buffers) SELECT ... WHERE status=$1`手动指定不同参数，发现当参数为低选择性值时，执行计划确实使用了索引但代价极高，说明不是缺少索引，而是索引使用不当。

### 假设 2: B1-RC-02 — autoanalyze被禁用或阈值过高致analyze长期未执行

- 支持该假设的 OB: OB-003
- 排除证据: DBA查询`pg_catalog.pg_settings`确认`autovacuum`和`autoanalyze`均为开启状态。通过`SELECT schemaname, relname, last_analyze, last_autoanalyze FROM pg_catalog.pg_stat_all_tables WHERE relname = 'orders';`发现`last_autoanalyze`就在几小时前。同时检查`dbe_perf.statement`中该语句的计划生成时间，发现就在近期，排除了因统计信息陈旧导致计划突变的可能。

## 诊断过程

### 告警触发 [T+0m]

DBA收到应用告警和用户投诉，核心订单查询接口响应时间从平时的50ms左右飙升到5秒以上，大量请求超时。通过监控系统查看数据库Primary节点指标，发现平均查询响应时间曲线出现尖峰。

**观察到的现象**: OB-004

### 排查过程 [T+5m]

DBA首先登录Primary节点，使用gsql连接数据库，检查当前活动会话和资源使用情况。

**观察到的现象**: OB-016, OB-017, OB-018, OB-028

**执行的命令**:

```sql
gsql -d postgres -p 5432 -c "SELECT datname, usename, state, query, query_start FROM dbe_perf.session;"
```

```sql
top -b -n 1 | head -20
```

```sql
iostat -x 1 5
```

**关键发现**: 发现大量活跃查询都在执行同一条SQL模板（SELECT * FROM orders WHERE status=$1 AND create_time > $2）。操作系统层面CPU使用率达到95%，load average为12（机器8核）。磁盘`await`指标持续在100ms以上。

**考虑的假设**: B1-RC-01, B1-RC-02, B1-RC-10
**排除的假设**: B1-RC-01, B1-RC-02

### 根因确认 [T+25m]

在排除索引缺失和统计信息陈旧后，DBA深入分析该SQL的执行计划历史。通过查询dbe_perf.statement视图，并模拟应用传入的不同参数值进行测试，发现了绑定变量偏斜的线索。同时确认了应用连接池配置过大，在流量高峰时建立了过多连接。

**确认根因**: B1-RC-13, B1-RC-10
**证据**: 1. 查询`dbe_perf.statement`：`SELECT query, planid, query_plan, query_start FROM dbe_perf.statement WHERE query LIKE '%orders WHERE status%';` 发现同一`planid`对应了截然不同的执行时间。
2. 手动测试：`EXPLAIN (analyze, buffers) SELECT ... WHERE status=0 AND ...;` (0占99%记录) 显示低效索引扫描，耗时5s。`EXPLAIN (analyze, buffers) SELECT ... WHERE status=1 AND ...;` (1占1%记录) 显示高效索引扫描，耗时20ms。两者计划结构相同但代价天差地别，证实了计划缓存了针对`status=1`的优化计划，错误地用于`status=0`。
3. 检查连接数：`SELECT count(*) FROM dbe_perf.session WHERE state='active';` 结果超过300，接近`max_connections`的30%，且大部分在执行上述问题SQL，证实高并发争抢资源。

### 修复措施

采取短期规避和长期优化结合的措施。

**修复操作**:

- 短期：在应用侧对该SQL模板使用`/*+ no plan_cache */` Hint，强制每次重新生成计划，避免绑定变量偏斜。同时，临时缩小应用连接池以降低并发度。
- 长期：建议开发修改查询模式，对于`status=0`这种低选择性的查询，拆分为独立SQL或使用动态SQL。优化索引设计，考虑为`status`低选择性值创建条件索引或使用分区表。调整数据库参数，如适当降低`plan_cache_mode`的激进程度。
