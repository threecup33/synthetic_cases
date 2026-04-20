# 高并发写入与连接数激增导致死元组堆积与I/O饱和

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `B1-RC-06_EP-DIO_L4` |
| 生成模式 | direct |
| 根因 | B1-RC-06 — autovacuum清理速率追不上写入产生死元组速率 |
| 表象入口 | OB-028 — 磁盘I/O等待率高（await持续高） |
| 入口组 | EP-DIO |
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
  - `autovacuum_vacuum_cost_limit` = `200`
  - `autovacuum_vacuum_scale_factor` = `0.2`
  - `max_connections` = `1000`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| B1-RC-06 | RC | autovacuum清理速率追不上写入产生死元组速率 | root_cause |
| B1-RC-10 | RC | 连接数过高致资源争抢 | root_cause |
| OB-007 | OB | 死元组比例超过阈值 | intermediate |
| OB-009 | OB | autovacuum进程等待锁 | intermediate |
| OB-010 | OB | 锁等待出现 | intermediate |
| OB-018 | OB | pg_stat_activity显示大量active查询 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | intermediate |
| OB-001 | OB | 全表扫描（Seq Scan） | intermediate |
| OB-028 | OB | 磁盘I/O等待率高（await持续高） | surface |

### 因果边

- **B1-RC-06** → **OB-007**: 业务持续高并发写入，产生大量死元组，而autovacuum进程由于配置的清理速度（autovacuum_vacuum_cost_limit）和触发阈值（autovacuum_vacuum_scale_factor）限制，无法及时清理，导致死元组比例持续累积超过健康阈值（如20%）。
- **B1-RC-10** → **OB-018**: 应用连接池配置过大，导致大量并发连接涌入数据库，pg_stat_activity视图显示大量状态为‘active’的查询会话。
- **OB-007** → **OB-001**: 表上死元组过多，导致表的物理大小膨胀。当查询需要扫描表时，即使有索引，优化器也可能因为需要扫描的无效页面过多而错误地选择全表扫描，以期望一次性过滤掉所有死元组，导致执行计划选择Seq Scan。
- **OB-018** → **OB-010**: 大量并发活跃查询同时访问相同或相关的数据对象（如表、索引），增加了锁冲突的概率，导致会话因等待锁（如AccessShareLock, RowExclusiveLock）而阻塞。
- **OB-010** → **OB-009**: autovacuum进程在尝试清理死元组时，需要获取表级的ShareUpdateExclusiveLock。当该锁被大量并发DML事务持有的RowExclusiveLock或其他锁阻塞时，autovacuum进程自身也会进入锁等待状态，无法执行清理工作。
- **OB-009** → **OB-007**: autovacuum进程因等待锁而停滞，进一步降低了死元组的清理速率，使得死元组比例（n_dead_tup / n_live_tup）继续恶化，形成恶性循环。
- **OB-001** → **OB-004**: 全表扫描需要读取大量数据页（包括无效的死元组页面），导致单次查询的物理I/O量和CPU消耗剧增，查询响应时间显著变慢。
- **OB-004** → **OB-028**: 大量并发查询（包括全表扫描）的响应时间变慢，意味着每个查询持有I/O资源的时间变长。同时，autovacuum进程也在尝试进行I/O密集的清理工作。这些因素叠加导致磁盘队列深度增加，I/O等待时间（await）持续处于高位。

## 误导假设

### 假设 1: B1-RC-01 — 缺少必要索引

- 支持该假设的 OB: OB-001, OB-004
- 排除证据: DBA通过gsql连接数据库，使用`\d+`命令检查了响应慢的核心业务表，确认相关查询字段上已存在B-tree索引。进一步通过`EXPLAIN (ANALYZE, BUFFERS)`分析慢查询，发现执行计划中确实‘有’索引扫描选项，但优化器因估算成本过高而选择了‘Seq Scan’。成本高的原因是`pg_statistic`中该表的`n_dead_tup`估值巨大，导致优化器认为索引扫描回表成本过高。这排除了索引缺失的根本原因。

### 假设 2: B1-RC-02 — autoanalyze被禁用或阈值过高致analyze长期未执行

- 支持该假设的 OB: OB-001, OB-003
- 排除证据: DBA检查了`postgresql.conf`，确认`autovacuum`和`autoanalyze`均为开启状态。查询`pg_stat_all_tables`视图，通过`last_analyze`和`last_autoanalyze`字段确认核心表在最近1小时内都有自动分析记录。同时，`n_mod_since_analyze`的值并不高，说明自上次分析以来的数据变更量未达到触发阈值（`autovacuum_analyze_scale_factor`）。统计信息是新鲜的，因此执行计划突变并非由统计信息过时引起。

## 诊断过程

### 告警触发 [T+0m]

监控平台触发I/O延迟告警，显示数据库主节点所在服务器的磁盘await指标持续超过100ms，接近200ms阈值。同时，业务侧反馈多个关键查询界面加载超时。

**观察到的现象**: OB-028, OB-004

### 排查过程 [T+10m]

DBA首先登录数据库主节点，使用gsql连接数据库，检查当前活动会话和系统负载。

**观察到的现象**: OB-018, OB-010, OB-017

**执行的命令**:

```sql
gsql -d postgres -c "SELECT count(*), state FROM pg_stat_activity WHERE pid <> pg_backend_pid() GROUP BY state;"
```

```sql
gsql -d postgres -c "SELECT wait_event_type, wait_event, count(*) FROM pg_stat_activity WHERE state='active' GROUP BY 1,2 ORDER BY 3 DESC;"
```

```sql
top -c -u gaussdb
```

**关键发现**: 发现活跃会话数（active）接近300个，远超平日水平。大量会话的wait_event为‘relation’或‘transactionid’，表明存在锁等待。操作系统load average达到40（机器为32核）。

**考虑的假设**: B1-RC-01, B1-RC-02
**排除的假设**: B1-RC-01 (通过检查表索引和执行计划分析排除), B1-RC-02 (通过检查autovacuum配置和pg_stat_all_tables视图排除)

### 根因确认 [T+45m]

排除索引和统计信息问题后，DBA深入分析表膨胀和autovacuum状态。检查核心业务表的死元组情况和autovacuum进程。

**确认根因**: B1-RC-06, B1-RC-10
**证据**: 1. 执行 `SELECT schemaname, relname, n_live_tup, n_dead_tup, round(n_dead_tup::numeric/(n_live_tup+n_dead_tup),3) as dead_ratio FROM pg_stat_all_tables WHERE n_dead_tup > 0 ORDER BY dead_ratio DESC LIMIT 5;` 发现多张核心表的dead_ratio超过0.5（50%）。2. 执行 `SELECT schemaname, relname, last_autovacuum, last_autoanalyze FROM pg_stat_all_tables WHERE relname IN ('core_table1', 'core_table2');` 发现last_autovacuum时间在数小时前，但期间写入持续。3. 执行 `SELECT relation::regclass, pid, state, wait_event_type, wait_event FROM pg_stat_activity WHERE backend_type LIKE '%autovacuum%';` 发现多个autovacuum worker进程状态为‘active’，但wait_event为‘Lock’，证实其被阻塞。4. 结合之前发现的近300个活跃连接，远超应用正常配置，确认为连接池配置错误导致连接数激增(B1-RC-10)。高连接数下的持续写入产生了海量死元组，而被阻塞的autovacuum无法及时清理(B1-RC-06)，两者共同作用。

### 修复措施

采取紧急措施缓解I/O压力并根治问题。

**修复操作**:

- 1. 紧急联系应用团队，修正连接池配置，将最大连接数从错误配置的1000降回正常的100，并重启应用。
- 2. 在业务低峰期，对死元比例极高的核心表执行手动VACUUM FULL：`VACUUM FULL VERBOSE ANALYZE core_table1;`。
- 3. 调整autovacuum参数以加速清理：`gs_guc reload -D /gaussdb/data/db1 -c 'autovacuum_vacuum_cost_limit=1000' -c 'autovacuum_vacuum_scale_factor=0.05'`。
- 4. 建议业务侧对大批量写入作业进行分批提交，减少单事务产生的死元组量。
