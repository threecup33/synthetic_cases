# 因缺失索引引发全表扫描慢查询风暴，导致线程池耗尽与CPU饱和

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `B4-RC-02_EP-CPU_L4` |
| 生成模式 | direct |
| 根因 | B4-RC-02 — 大量慢查询长期占用线程 |
| 表象入口 | OB-016 — CPU使用率持续超过90% |
| 入口组 | EP-CPU |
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
  - `thread_pool_size` = `64`
  - `max_connections` = `1000`
  - `work_mem` = `16MB`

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
| OB-017 | OB | load average超过CPU核数 | intermediate |
| OB-016 | OB | CPU使用率持续超过90% | surface |

### 因果边

- **B1-RC-01** → **OB-001**: 由于缺少必要的索引，优化器无法选择索引扫描，只能选择代价更高的全表扫描来执行查询。
- **OB-001** → **OB-004**: 全表扫描需要读取大量数据页，I/O和CPU消耗巨大，导致单个查询的响应时间显著增加。
- **OB-004** → **OB-005**: 响应时间异常升高的查询，在监控视角下表现为长时间处于‘running’状态，执行进度缓慢。
- **OB-005** → **B4-RC-02**: 大量长时间运行的慢查询持续占用数据库工作线程，导致线程资源被长时间锁定。
- **B4-RC-02** → **OB-015**: 线程池中的工作线程被慢查询长期占用，无法释放给新请求，导致活跃线程数持续处于配置上限。
- **OB-015** → **OB-014**: 当活跃线程数达到上限后，新到达的查询请求无法立即获得工作线程，只能在队列中等待，形成积压。
- **OB-014** → **OB-017**: 线程池队列积压意味着大量处于可运行状态（R状态）的进程/线程在操作系统调度队列中等待CPU，导致系统负载平均值（load average）飙升，超过物理CPU核数。
- **OB-017** → **OB-016**: 高系统负载意味着CPU需要频繁进行上下文切换以处理大量等待的线程，同时慢查询本身也在持续消耗CPU进行全表扫描和数据处理，最终导致CPU使用率持续超过90%。

## 误导假设

### 假设 1: B4-RC-01 — 线程池大小配置不足

- 支持该假设的 OB: OB-014, OB-015
- 排除证据: 通过 `gsql -c "SHOW thread_pool_attr;"` 检查，发现 `thread_pool_size` 配置为64，与当前服务器32核的规模匹配，且历史负载下该配置运行正常。同时，查看 `dbe_perf.thread_wait_status` 历史趋势，在告警前活跃线程数很少达到上限，排除了静态配置不足的可能性。

### 假设 2: B4-RC-03 — 长事务持有线程不释放

- 支持该假设的 OB: OB-005, OB-015
- 排除证据: 通过 `gsql -c "SELECT pid, state, xact_start, query_start, query FROM pg_stat_activity WHERE state NOT LIKE 'idle' ORDER BY xact_start;"` 查询，发现大量长时间运行（`state='active'`）的会话，但其 `xact_start`（事务开始时间）与 `query_start`（查询开始时间）非常接近，且查询均为业务SELECT语句。这表明是‘长查询’而非‘长事务’（即没有未提交的写操作长时间持有锁），排除了长事务阻塞线程的假设。

## 诊断过程

### 告警触发 [T+0m]

监控平台触发CPU使用率持续超过95%的告警，告警持续10分钟未恢复。同时，业务侧反馈核心交易查询响应极慢，部分请求超时。

**观察到的现象**: OB-016

### 排查过程 [T+5m]

登录其中一个CN节点，首先检查系统负载和数据库整体状态。

**观察到的现象**: OB-017, OB-015, OB-005

**执行的命令**:

```sql
top -H -b -n 1 | head -20
```

```sql
gsql -c "SELECT count(*), state FROM pg_stat_activity GROUP BY state;"
```

**关键发现**: 系统 load average 高达 45（服务器为32核）。数据库 `pg_stat_activity` 中 `state='active'` 的会话数达到64个，且查询都已运行较长时间。大量 GaussDB 工作线程的CPU使用率很高。

**考虑的假设**: B4-RC-01, B4-RC-03
**排除的假设**: B4-RC-01 (通过检查配置和历史基线排除), B4-RC-03 (通过分析活动会话排除长事务)

### 根因确认 [T+25m]

深入分析慢查询内容及执行计划。通过线程池状态视图和语句级性能视图定位问题SQL。

**执行的命令**:

```sql
gsql -c "SELECT threadid, lwtid, cgroup, status FROM dbe_perf.thread_wait_status WHERE status != 'wait cmd';"
```

```sql
gsql -c "SELECT query, dbname, state, duration/1000 as duration_s FROM dbe_perf.session_stat_activity WHERE state = 'active' ORDER BY duration DESC LIMIT 10;"
```

```sql
gsql -c "EXPLAIN (ANALYZE, BUFFERS) <从上面找到的一条典型慢SQL>"
```

**确认根因**: B4-RC-02, B1-RC-01
**证据**: 1. `dbe_perf.thread_wait_status` 显示几乎所有工作线程状态均为 `'running'`，对应 `session_stat_activity` 中长时间运行的查询。2. 对其中几条典型慢SQL执行 `EXPLAIN`，发现关键业务表 `t_order` 在 `user_id` 和 `create_time` 条件上缺少联合索引，导致优化器选择了全表扫描（Seq Scan），扫描行数达数千万。3. 追溯发现，该表在前一日晚进行了大规模历史数据归档删除，随后 `autovacuum` 虽然运行了，但 `autoanalyze` 因 `analyze` 阈值 (`default_statistics_target`) 未调整而未及时触发更新统计信息，但更根本的原因是索引缺失。大量并发请求该SQL，每个都进行全表扫描，形成慢查询风暴，占满所有工作线程。

### 修复措施

采取紧急止血和根本解决措施。

**修复操作**:

- 【紧急】在业务低峰窗口，于 `t_order` 表上创建联合索引：`CREATE INDEX CONCURRENTLY idx_order_user_time ON t_order(user_id, create_time);`
- 【优化】调整 `autoanalyze` 相关参数（`autovacuum_analyze_threshold`, `autovacuum_analyze_scale_factor`），确保大表数据变化后能及时分析。
- 【复盘】建立索引设计评审流程，并对高频查询进行定期执行计划审查。
