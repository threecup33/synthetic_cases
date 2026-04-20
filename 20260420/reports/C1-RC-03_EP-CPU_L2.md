# autovacuum进程高CPU占用引发业务查询计划劣化及系统CPU饱和

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `C1-RC-03_EP-CPU_L2` |
| 生成模式 | direct |
| 根因 | C1-RC-03 — autovacuum进程CPU占用过高 |
| 表象入口 | OB-016 — CPU使用率持续超过90% |
| 入口组 | EP-CPU |
| 复杂度等级 | L2 (score=4) |
| 链路深度 | 3 |
| 涉及 OB 数 | 3 |
| 误导假设数 | 0 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 主备
- 节点数: 2
- 数据库版本: openGauss 5.0.0
- 关键配置:
  - `autovacuum` = `on`
  - `autovacuum_max_workers` = `3`
  - `autovacuum_vacuum_cost_limit` = `200`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| C1-RC-03 | RC | autovacuum进程CPU占用过高 | root_cause |
| OB-003 | OB | 执行计划发生突变 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | intermediate |
| OB-016 | OB | CPU使用率持续超过90% | surface |

### 因果边

- **C1-RC-03** → **OB-003**: autovacuum进程持续高CPU占用，导致其与业务查询激烈争抢CPU资源。当业务查询获得CPU时间片时，其执行计划生成阶段（planning）可能因CPU资源不足而无法进行充分的代价计算和优化，从而产生非最优的执行计划。
- **OB-003** → **OB-004**: 执行计划发生突变，例如从高效的索引扫描退化为低效的全表扫描，导致单个查询需要扫描和处理的数据量剧增，执行时间显著延长，表现为查询响应时间异常升高。
- **OB-004** → **OB-016**: 大量查询响应时间升高，意味着这些查询在数据库内部执行时间变长，持续占用CPU进行计算（如全表扫描、过滤、聚合等），导致数据库进程整体CPU使用率持续处于高位。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发CPU使用率告警，显示数据库主节点CPU使用率持续超过95%，持续时间超过15分钟。同时，业务侧反馈部分关键查询响应变慢。

**观察到的现象**: OB-016

### 排查过程 [T+5m]

DBA登录主节点，首先使用top命令确认是数据库进程（gaussdb）导致CPU高。随后通过gsql连接数据库，检查当前活动会话和慢查询。

**观察到的现象**: OB-016, OB-004

**执行的命令**:

```sql
top -c -p `head -1 /proc/`pidof gaussdb`/stat | awk '{print $4}'`
```

```sql
gsql -p 5432 -d postgres -c "SELECT pid, query_start, state, query FROM pg_stat_activity WHERE state != 'idle' ORDER BY query_start;"
```

```sql
gsql -p 5432 -d postgres -c "SELECT query, calls, total_time, mean_time, rows FROM dbe_perf.statement_history WHERE dbname='myapp' AND mean_time > 1000 ORDER BY total_time DESC LIMIT 10;"
```

**关键发现**: 1. top显示多个gaussdb子进程CPU占用率很高，进程名包含‘autovacuum’。2. pg_stat_activity显示多个autovacuum worker进程状态为‘active’。3. statement_history显示多个原本快速的查询（过去平均<10ms）当前平均耗时超过1秒。

**考虑的假设**: C1-RC-01, C1-RC-02, C1-RC-03
**排除的假设**: C1-RC-01: 检查dbe_perf.statement_history，高耗时查询并非都是全表扫描，且并发数未显著增加。, C1-RC-02: 检查活跃会话，高CPU的进程主要是autovacuum worker，而非大量短查询客户端连接。

### 根因确认 [T+20m]

深入分析autovacuum活动和业务查询计划。通过查询系统视图确认autovacuum正在处理一张近期有大量删除操作的大表，且其清理工作异常缓慢，持续占用高CPU。同时，对比历史执行计划，发现受影响的业务查询计划确实发生了变化。

**确认根因**: C1-RC-03
**证据**: 1. 查询确认autovacuum进程高CPU：`gsql -c "SELECT pid, datname, usename, query, query_start FROM pg_stat_activity WHERE query LIKE 'autovacuum%' AND state='active';"` 显示多个长时间运行的autovacuum worker。2. 查询特定表vacuum状态：`gsql -c "SELECT schemaname, relname, n_dead_tup, last_autovacuum FROM pg_stat_all_tables WHERE relname='problem_table';"` 显示该表死元组数量巨大且last_autovacuum正在进行中。3. 使用`EXPLAIN (ANALYZE, BUFFERS)`对比分析变慢的查询，发现其执行计划从‘Index Scan’变为了‘Seq Scan’，且Planning Time异常波动，与CPU争抢现象吻合。

### 修复措施

临时降低autovacuum对CPU的争抢，并为问题表安排手动维护。

**修复操作**:

- 1. 动态调整autovacuum参数，降低其工作强度，为业务查询释放CPU资源：`gsql -c 'ALTER SYSTEM SET autovacuum_vacuum_cost_delay = 50; SELECT pg_reload_conf();'`
- 2. 在业务低峰期，对`problem_table`执行手动VACUUM ANALYZE，并考虑调整该表的autovacuum相关参数（如`autovacuum_vacuum_scale_factor`）。
- 3. 建议应用侧优化，避免对同一张表进行高频率的随机删除操作，或考虑使用分区表。
