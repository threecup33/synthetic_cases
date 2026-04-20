# 长事务阻塞autovacuum致CPU持续高负载

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `A6-RC-02_EP-CPU_L1` |
| 生成模式 | direct |
| 根因 | A6-RC-02 — 长事务未提交持续占用资源 |
| 表象入口 | OB-016 — CPU使用率持续超过90% |
| 入口组 | EP-CPU |
| 复杂度等级 | L2 (score=3) |
| 链路深度 | 2 |
| 涉及 OB 数 | 2 |
| 误导假设数 | 0 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 主备
- 节点数: 2
- 数据库版本: openGauss 5.0.0
- 关键配置:
  - `autovacuum` = `on`
  - `autovacuum_vacuum_cost_delay` = `20ms`
  - `autovacuum_vacuum_cost_limit` = `-1`
  - `statement_timeout` = `0`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| A6-RC-02 | RC | 长事务未提交持续占用资源 | root_cause |
| OB-018 | OB | pg_stat_activity显示大量active查询 | intermediate |
| OB-016 | OB | CPU使用率持续超过90% | surface |

### 因果边

- **A6-RC-02** → **OB-018**: 一个未提交的长事务（例如批量数据处理）持续持有数据库连接和会话资源，并在pg_stat_activity视图中显示为长时间active状态，阻塞了后续的autovacuum等维护操作。
- **OB-018** → **OB-016**: 由于长事务未提交，其产生的死元组无法被autovacuum清理，导致后续查询访问该表时，需要扫描大量无效数据（死元组），查询计划被迫选择低效的全表扫描或产生大量临时文件，CPU消耗急剧上升。

## 诊断过程

### 告警触发 [T+0m]

监控平台触发CPU使用率告警，显示数据库主节点CPU使用率持续超过95%，持续15分钟。系统load average（1分钟）达到32，远超CPU核心数（16核）。

**观察到的现象**: OB-016, OB-017

### 排查过程 [T+5m]

登录主节点，使用gsql连接数据库，首先检查当前活跃会话和查询状态。

**观察到的现象**: OB-018, OB-007

**执行的命令**:

```sql
gsql -d postgres -p 5432 -c "SELECT pid, usename, application_name, client_addr, state, query_start, query, xact_start FROM pg_stat_activity WHERE state != 'idle' ORDER BY xact_start;"
```

```sql
gsql -d postgres -p 5432 -c "SELECT schemaname, relname, n_live_tup, n_dead_tup, last_autovacuum, last_autoanalyze FROM pg_stat_all_tables WHERE n_dead_tup > 1000 ORDER BY n_dead_tup DESC LIMIT 5;"
```

```sql
top -c -u omm
```

**关键发现**: 1. pg_stat_activity显示一个来自应用服务器（client_addr: 10.0.1.100）的会话，其事务开始时间（xact_start）为2小时前，状态为‘active’，正在执行一个复杂的UPDATE ... FROM ... WHERE ... 语句。该语句已运行2小时。2. pg_stat_all_tables显示业务核心表‘order_items’的死元组数量（n_dead_tup）高达1.2亿，且last_autovacuum时间为3小时前（即长事务开始前）。3. top命令显示多个gsql后端进程CPU占用率很高。

**考虑的假设**: C1-RC-01, C1-RC-05
**排除的假设**: C1-RC-01（大量并发全表扫描）, C1-RC-05（大量复杂排序/聚合）】。排查时未发现大量并发全表扫描或复杂聚合的查询，高CPU进程主要与访问‘order_items’表的查询相关。

### 根因确认 [T+25m]

进一步分析长事务与表膨胀、CPU高消耗的关联。检查长事务是否持有锁阻塞了autovacuum。

**确认根因**: A6-RC-02
**证据**: 执行命令 `gsql -d postgres -p 5432 -c "SELECT pid, mode, granted, pg_blocking_pids(pid) FROM pg_locks WHERE relation = 'order_items'::regclass;"` 发现，长事务的pid持有着‘order_items’表上的AccessShareLock。同时，查询 `gsql -d postgres -p 5432 -c "SELECT pid, query FROM pg_stat_activity WHERE backend_type = 'autovacuum worker' AND query LIKE '%order_items%';"` 显示autovacuum worker进程处于‘active’但无进展。结合之前发现的死元组堆积，确认长事务持有的锁阻止了autovacuum对该表进行清理。后续业务查询访问该膨胀表时，产生大量I/O和CPU计算，导致CPU持续高位。

### 修复措施

与业务方沟通后，决定终止该长事务，并手动触发对该表的vacuum操作。

**修复操作**:

- 1. 使用 `SELECT pg_terminate_backend(pid);` 终止长事务进程（pid从pg_stat_activity获取）。
- 2. 在业务低峰期，使用 `VACUUM (VERBOSE, ANALYZE) order_items;` 手动清理该表的死元组并更新统计信息。
- 3. 建议业务方将大批量更新操作拆分为小批次并及时提交，或设置合理的statement_timeout。
- 4. 复查并优化autovacuum相关参数（autovacuum_vacuum_scale_factor等），确保能及时处理类似的数据变更。
