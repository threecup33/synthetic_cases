# 高并发写入与连接数激增导致autovacuum清理滞后引发CPU饱和

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `B1-RC-06_EP-CPU_L4` |
| 生成模式 | direct |
| 根因 | B1-RC-06 — autovacuum清理速率追不上写入产生死元组速率 |
| 表象入口 | OB-016 — CPU使用率持续超过90% |
| 入口组 | EP-CPU |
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
  - `max_connections` = `1000`
  - `autovacuum_vacuum_cost_limit` = `200`
  - `autovacuum_vacuum_cost_delay` = `20ms`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| B1-RC-06 | RC | autovacuum清理速率追不上写入产生死元组速率 | root_cause |
| B1-RC-10 | RC | 连接数过高致资源争抢 | root_cause |
| OB-007 | OB | 死元组比例超过阈值 | intermediate |
| OB-009 | OB | autovacuum进程等待锁 | intermediate |
| OB-010 | OB | 锁等待出现 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | intermediate |
| OB-018 | OB | pg_stat_activity显示大量active查询 | intermediate |
| OB-001 | OB | 全表扫描（Seq Scan） | intermediate |
| OB-016 | OB | CPU使用率持续超过90% | surface |

### 因果边

- **B1-RC-06** → **OB-007**: 业务高峰期对核心表进行大批量UPDATE/DELETE操作，产生了大量死元组。由于autovacuum的清理速度（受限于`autovacuum_vacuum_cost_limit`和`autovacuum_vacuum_cost_delay`）低于死元组的生成速度，导致死元组在表中持续累积，比例超过20%的阈值。
- **OB-007** → **OB-001**: 由于死元组比例过高，优化器认为表膨胀严重，即使存在索引，基于成本估算也可能认为全表扫描（需要扫描更多无效页面）的成本更低，导致执行计划选择全表扫描。
- **OB-001** → **OB-004**: 全表扫描需要读取大量数据页（包括无效的死元组页），导致单条查询的I/O和CPU消耗显著增加，响应时间从毫秒级上升到秒级。
- **B1-RC-10** → **OB-018**: 应用连接池配置过大，在业务高峰时段创建了超过数据库`max_connections`限制的连接，`pg_stat_activity`视图显示大量状态为`active`的会话。
- **OB-018** → **OB-010**: 大量并发连接同时执行DML操作（特别是对同一热点表的UPDATE），导致行锁（RowExclusiveLock）和事务锁（ExclusiveLock）的竞争加剧，出现锁等待。
- **OB-010** → **OB-009**: autovacuum进程尝试获取表的`ShareUpdateExclusiveLock`以清理死元组时，需要等待其他活跃事务持有的`RowExclusiveLock`或`ExclusiveLock`释放，导致autovacuum进程被阻塞在锁等待上，进一步降低了清理效率。
- **OB-009** → **OB-007**: autovacuum进程被锁等待阻塞，其清理工作无法进行或进展缓慢，死元组无法被及时回收，导致死元组比例持续恶化，形成恶性循环。
- **OB-004** → **OB-016**: 大量并发查询因执行全表扫描和陷入锁等待而长时间运行，持续占用CPU资源进行计算和I/O等待，使得整个数据库节点的CPU使用率持续超过90%。
- **OB-018** → **OB-016**: 大量活跃连接本身意味着有大量并发的查询任务需要CPU调度和执行，直接推高了CPU的使用率。

## 误导假设

### 假设 1: B1-RC-01 — 缺少必要索引

- 支持该假设的 OB: OB-001, OB-004
- 排除证据: DBA使用`\d+`命令检查了慢查询涉及的表，确认相关查询字段上已存在B-tree索引。通过`EXPLAIN (ANALYZE, BUFFERS)`分析具体慢查询，发现优化器选择了全表扫描，但并非因为无索引可用，而是因为`dbe_perf.statement`中显示的计划行估算值（`plan_rows`）与实际行数（`actual_rows`）偏差巨大，且`dbe_perf.stat_all_tables`中显示该表的`n_dead_tup`异常高，`n_live_tup`占比很低，表明是死元组过多导致优化器成本计算失真。

### 假设 2: B1-RC-02 — autoanalyze被禁用或阈值过高致analyze长期未执行

- 支持该假设的 OB: OB-001, OB-004
- 排除证据: DBA通过`gsql -c "SHOW autovacuum;"`确认`autovacuum`参数为`on`。查询`pg_catalog.pg_stat_all_tables`，发现问题表的`last_autoanalyze`时间就在几小时前，且`autoanalyze_count`近期有增长。进一步检查`autovacuum_analyze_threshold`和`autovacuum_analyze_scale_factor`配置均为默认值，未发现异常。统计信息是最新的，因此排除因统计信息滞后导致的执行计划问题。

## 诊断过程

### 告警触发 [T+0m]

监控平台触发CPU使用率告警，显示数据库主节点CPU使用率持续超过95%，持续15分钟。同时，业务侧反馈多个核心交易接口响应缓慢，部分请求超时。

**观察到的现象**: OB-016

### 排查过程 [T+5m]

DBA通过gsql连接到主库，首先查看当前活动会话和资源消耗情况。

**观察到的现象**: OB-018, OB-010

**执行的命令**:

```sql
gsql -d postgres -c "SELECT count(*), state FROM dbe_perf.session group by state;"
```

```sql
gsql -d postgres -c "SELECT query, state, wait_event_type, wait_event FROM dbe_perf.session WHERE state = 'active' ORDER BY query_start LIMIT 10;"
```

```sql
top -H -p `head -1 /proc/`pidof gaussdb`/task/*/comm | grep -v comm | awk -F'/' '{print $5}'`
```

**关键发现**: 发现活跃会话数（`active`状态）高达180个，远超平时水平。大量会话的`wait_event_type`为`Lock`。操作系统层面显示，多个gaussdb后端进程CPU占用率很高。

**考虑的假设**: B1-RC-01, B1-RC-10
**排除的假设**: B1-RC-01 (此时尚未完全排除，需进一步检查)

### 排查过程 [T+20m]

DBA分析慢查询，并检查相关表的索引和统计信息状态。同时，检查表膨胀情况。

**观察到的现象**: OB-007, OB-009

**执行的命令**:

```sql
gsql -d postgres -c "SELECT schemaname, relname, n_live_tup, n_dead_tup, round(n_dead_tup::numeric/(n_live_tup+n_dead_tup),2) as dead_ratio, last_autovacuum, last_autoanalyze FROM dbe_perf.stat_all_tables WHERE n_dead_tup > 1000 ORDER BY dead_ratio DESC LIMIT 5;"
```

```sql
gsql -d postgres -c "SELECT relname, pid, wait_event_type, wait_event, query FROM dbe_perf.session s JOIN pg_catalog.pg_locks l ON s.pid = l.pid WHERE s.query LIKE '%autovacuum%' AND l.granted = false;"
```

**关键发现**: 发现核心交易表`t_order`的`n_dead_tup`达到450万，`n_live_tup`为50万，死元组比例高达90%。`last_autovacuum`时间停留在2小时前。同时，发现autovacuum worker进程正在等待`ShareUpdateExclusiveLock`锁。

**考虑的假设**: B1-RC-02, B1-RC-06, B3-RC-01
**排除的假设**: B1-RC-02 (统计信息最新，autoanalyze正常), B1-RC-01 (确认有索引，但执行计划显示Seq Scan)

### 根因确认 [T+35m]

综合所有线索，确认根本原因。检查应用日志和数据库连接数配置。

**确认根因**: B1-RC-06, B1-RC-10
**证据**: 1. 业务日志显示，在告警前1小时启动了一个批量历史订单状态更新任务，以极高并发持续更新`t_order`表，产生了海量死元组。2. `autovacuum_vacuum_cost_limit`设置过低(200)，`autovacuum_vacuum_cost_delay`为20ms，限制了单个autovacuum进程的清理I/O速率，无法追上业务写入速度。3. 应用连接池在批量任务期间将连接数峰值调至800，接近`max_connections`，导致锁竞争异常激烈，进一步阻塞了autovacuum进程。4. 死元组堆积导致全表扫描，高并发全表扫描与锁竞争共同将CPU消耗推到极限。

### 修复措施

采取紧急措施缓解问题，并制定长期优化方案。

**修复操作**:

- 1. 紧急联系业务方暂停批量更新任务。
- 2. 在业务低峰期，手动执行`VACUUM (VERBOSE, ANALYZE) t_order;`以加速清理死元组。
- 3. 临时调整参数：`gs_guc reload -D /gaussdb/data/db1 -c 'autovacuum_vacuum_cost_limit=2000'`，提高autovacuum清理效率。
- 4. 与开发团队评审，将批量更新任务改为分批次、低峰期执行，并每批次后提交事务。
- 5. 优化应用连接池配置，避免非必要的高并发连接冲击数据库。
- 6. 对`t_order`表建立定期巡检机制，监控死元组比例和autovacuum状态。
