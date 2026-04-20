# Autovacuum进程高CPU导致查询性能劣化

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `C1-RC-03_EP-QRY_L3` |
| 生成模式 | direct |
| 根因 | C1-RC-03 — autovacuum进程CPU占用过高 |
| 表象入口 | OB-004 — 查询响应时间异常升高 |
| 入口组 | EP-QRY |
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
  - `autovacuum` = `on`
  - `autovacuum_max_workers` = `3`
  - `autovacuum_vacuum_cost_delay` = `20ms`
  - `autovacuum_vacuum_cost_limit` = `-1`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| C1-RC-03 | RC | autovacuum进程CPU占用过高 | root_cause |
| OB-006 | OB | 统计信息严重滞后 | intermediate |
| OB-003 | OB | 执行计划发生突变 | intermediate |
| OB-001 | OB | 全表扫描（Seq Scan） | intermediate |
| OB-016 | OB | CPU使用率持续超过90% | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | surface |

### 因果边

- **C1-RC-03** → **OB-016**: autovacuum进程持续高CPU运行，消耗大量CPU资源，导致系统整体CPU使用率持续高位。
- **OB-016** → **OB-004**: 系统CPU资源被autovacuum大量占用，导致用户查询请求无法及时获得CPU时间片，整体响应时间变长。
- **C1-RC-03** → **OB-006**: autovacuum进程因CPU资源不足，其内部的analyze操作执行缓慢或超时，无法及时更新表的统计信息，导致统计信息滞后。
- **OB-006** → **OB-003**: 优化器基于过时、不准确的统计信息生成执行计划，导致计划质量下降，可能选择错误的连接顺序或扫描方式。
- **OB-003** → **OB-001**: 错误的执行计划导致原本可以使用索引的查询，错误地选择了全表扫描。
- **OB-001** → **OB-004**: 全表扫描需要读取大量数据页，I/O和CPU消耗巨大，导致单个查询的响应时间显著升高。

## 误导假设

### 假设 1: C1-RC-01 — 大量并发全表扫描

- 支持该假设的 OB: OB-001, OB-016, OB-004
- 排除证据: 通过 `gsql -d postgres -c "SELECT query, seq_scan FROM dbe_perf.statement WHERE seq_scan > 0 ORDER BY seq_scan DESC LIMIT 10;"` 查询，发现当前活跃会话中执行全表扫描的会话数并不多，且与历史基线相比无明显增长。同时，`top`命令和`gsql -d postgres -c \"SELECT pid, usename, application_name, query, state FROM pg_stat_activity WHERE state = 'active';\"` 显示，高CPU进程主要是名为`autovacuum worker`的进程，而非大量用户查询进程。

## 诊断过程

### 告警触发 [T+0m]

业务应用监控告警，多个核心交易接口响应时间（P99）从平时的200ms内飙升至5秒以上，部分前端页面加载超时。DBA收到应用团队投诉。

**观察到的现象**: OB-004

### 排查过程 [T+5m]

DBA登录主库节点，首先检查系统资源。使用top命令发现数据库服务器CPU使用率持续在95%以上，load average达到8（系统为4核）。通过gsql连接数据库，检查当前活跃会话。

**观察到的现象**: OB-016, OB-017, OB-018

**执行的命令**:

```sql
top -c -u omm
```

```sql
gsql -d postgres -c "SELECT pid, usename, application_name, query, state FROM pg_stat_activity WHERE state = 'active';"
```

```sql
gsql -d postgres -c "SELECT datname, pid, usename, application_name, client_addr, query_start, state, wait_event_type, wait_event FROM dbe_perf.session WHERE state = 'active';"
```

```sql
gsql -d postgres -c "SELECT query, seq_scan FROM dbe_perf.statement WHERE seq_scan > 0 ORDER BY seq_scan DESC LIMIT 10;"
```

**关键发现**: 1. top显示多个名为`gaussdb: autovacuum worker process`的进程CPU占用率合计超过70%。2. 活跃会话列表显示有多个autovacuum worker进程，其查询状态为`active`，执行类似`autovacuum: VACUUM public.some_large_table (to prevent wraparound)`的语句。3. 用户会话中确实存在几个执行时间较长的查询，但数量不多。4. 高频率全表扫描的语句数量与历史相比无异常突增。

**考虑的假设**: C1-RC-01, C1-RC-03
**排除的假设**: C1-RC-01：排查发现高CPU并非由大量用户查询导致，而是autovacuum进程。全表扫描是结果而非原因。

### 根因确认 [T+20m]

深入分析autovacuum高CPU的原因。检查表膨胀情况和autovacuum配置。

**确认根因**: C1-RC-03
**证据**: 1. 执行 `gsql -d postgres -c \"SELECT schemaname, relname, n_live_tup, n_dead_tup, round(n_dead_tup::numeric/(n_live_tup+n_dead_tup), 2) as dead_ratio, last_autovacuum, last_autoanalyze FROM pg_stat_user_tables WHERE n_dead_tup > 1000 ORDER BY dead_ratio DESC LIMIT 5;\"`，发现多张核心业务表的死元组比例（dead_ratio）超过30%，且`last_autovacuum`时间显示这些表正在被清理。2. 检查参数 `gs_guc check -N all -I all -c \"autovacuum_vacuum_cost_delay\"` 和 `gs_guc check -N all -I all -c \"autovacuum_vacuum_cost_limit\"`，发现`autovacuum_vacuum_cost_limit`被设置为-1（默认，即使用`vacuum_cost_limit`的值），而`vacuum_cost_limit`默认值为200，对于高速写入的表来说，这个限制过低，导致autovacuum清理速度受限。但为了追赶死元组，autovacuum worker进程持续高CPU运行，试图完成清理任务。3. 结合之前top的观察，确认是autovacuum进程因清理压力大且成本限制配置可能不匹配，导致持续高CPU占用。

### 修复措施

临时缓解与长期优化。

**修复操作**:

- 1. 临时措施：在业务低峰期，对死元组比例最高的1-2张表手动执行`VACUUM ANALYZE`，以快速释放空间并更新统计信息，减轻autovacuum压力。
- 2. 参数调整：根据表写入速率和服务器I/O能力，适当调高`autovacuum_vacuum_cost_limit`（例如从200调整到1000），并评估调整`autovacuum_max_workers`（从3调整到5），以加速清理进程。使用命令 `gs_guc set -N all -I all -c \"autovacuum_vacuum_cost_limit=1000\"` 和 `gs_guc set -N all -I all -c \"autovacuum_max_workers=5\"`，并重启数据库生效。
- 3. 监控优化：将表死元组比例和autovacuum worker的CPU使用率纳入日常监控，设置预警阈值。
- 4. 应用侧建议：审视产生大量死元组的业务逻辑（如频繁更新同一行），考虑优化。
