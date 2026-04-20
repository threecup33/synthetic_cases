# 高并发业务时段autovacuum进程CPU争抢导致查询响应时间飙升

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `C1-RC-03_EP-QRY_L1` |
| 生成模式 | direct |
| 根因 | C1-RC-03 — autovacuum进程CPU占用过高 |
| 表象入口 | OB-004 — 查询响应时间异常升高 |
| 入口组 | EP-QRY |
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
  - `autovacuum_max_workers` = `10`
  - `autovacuum_vacuum_cost_limit` = `2000`
  - `autovacuum_vacuum_scale_factor` = `0.2`
  - `autovacuum_analyze_scale_factor` = `0.1`
  - `maintenance_work_mem` = `1GB`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| C1-RC-03 | RC | autovacuum进程CPU占用过高 | root_cause |
| OB-016 | OB | CPU使用率持续超过90% | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | surface |

### 因果边

- **C1-RC-03** → **OB-016**: 多个autovacuum worker进程被触发，对多个大表进行全表扫描以清理死元组，这些进程持续占用高CPU资源，导致系统整体CPU使用率持续超过90%。
- **OB-016** → **OB-004**: 系统CPU资源被autovacuum进程大量占用，导致用户查询进程无法获得足够的CPU时间片，查询执行速度变慢，响应时间从毫秒级上升至秒级甚至分钟级。

## 诊断过程

### 告警触发 [T+0m]

上午业务高峰时段，DBA收到应用告警，多个核心业务查询响应时间从平时的100ms左右飙升至5-10秒，部分查询超时，用户投诉系统卡顿。

**观察到的现象**: OB-004

### 排查过程 [T+5m]

DBA首先登录主库，检查当前活动会话和系统资源使用情况。

**观察到的现象**: OB-016, OB-018

**执行的命令**:

```sql
gsql -d postgres -c "SELECT pid, query, state, wait_event_type, wait_event FROM dbe_perf.session_stat WHERE state='active' ORDER BY query_start LIMIT 20;"
```

```sql
top -c -u gaussdb
```

```sql
gsql -d postgres -c "SELECT datname, pid, usename, application_name, client_addr, backend_start, xact_start, query_start, state, wait_event_type, wait_event, query FROM dbe_perf.session_stat WHERE state='active' AND query NOT LIKE '%autovacuum%' ORDER BY query_start;"
```

**关键发现**: 1. `pg_stat_activity`显示大量用户查询处于‘active’状态，但执行时间远超预期。2. `top`命令显示数据库进程（gaussdb）的CPU使用率持续在95%以上。3. 用户查询的`wait_event_type`多为‘CPU’，表明在等待CPU资源。

**考虑的假设**: C1-RC-01, C1-RC-02, C1-RC-03
**排除的假设**: C1-RC-01：检查慢查询执行计划，未发现大量新增的全表扫描，排除此原因。, C1-RC-02：检查并发连接数和查询模式，与平日高峰时段相似，但CPU占用率远高于历史同期，排除单纯的高并发短查询争抢。

### 根因确认 [T+15m]

DBA进一步排查高CPU占用的具体进程，聚焦于数据库维护进程。

**确认根因**: C1-RC-03
**证据**: 执行命令 `gsql -d postgres -c "SELECT pid, datname, usename, query, query_start FROM dbe_perf.session_stat WHERE query LIKE '%autovacuum%' AND state='active';"` 发现同时有8个autovacuum worker进程在运行。结合 `top` 命令查看具体进程，确认这些autovacuum进程的CPU占用率合计超过70%。进一步查询 `SELECT schemaname, relname, n_dead_tup, last_autovacuum FROM dbe_perf.stat_all_tables WHERE n_dead_tup > 10000 ORDER BY n_dead_tup DESC LIMIT 10;` 发现多个核心业务表死元组数量激增（超过百万），触发了autovacuum。由于`autovacuum_max_workers`设置为10且`autovacuum_vacuum_cost_limit`较高，多个worker同时进行全表扫描清理，消耗了大量CPU资源。

### 修复措施

临时降低autovacuum进程的CPU占用，并优化相关表维护策略。

**修复操作**:

- 1. 动态调整参数，降低autovacuum对系统的影响：`gsql -d postgres -c 'ALTER SYSTEM SET autovacuum_vacuum_cost_limit = 200;'` 并执行 `gsql -d postgres -c 'SELECT pg_reload_conf();'`。此举旨在降低单个autovacuum worker的I/O（进而CPU）消耗速率。
- 2. 对于死元组最多的两个超大表，在业务低峰期手动执行VACUUM ANALYZE：`gsql -d postgres -c 'VACUUM (VERBOSE, ANALYZE) schema_name.table_name;'`
- 3. 评估并调整`autovacuum_vacuum_scale_factor`和`autovacuum_analyze_scale_factor`，对写入频繁的大表使用更低的scale factor或设置基于行数的阈值（`autovacuum_vacuum_threshold`），使其更频繁但更轻量地触发清理。
- 4. 建议业务侧评估批量更新/删除逻辑，减少单次事务产生死元组的数量。
