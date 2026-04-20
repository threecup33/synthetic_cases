# autovacuum进程CPU占用过高导致业务查询响应时间飙升

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `C1-RC-03_EP-QRY_L2` |
| 生成模式 | direct |
| 根因 | C1-RC-03 — autovacuum进程CPU占用过高 |
| 表象入口 | OB-004 — 查询响应时间异常升高 |
| 入口组 | EP-QRY |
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
  - `autovacuum_vacuum_cost_delay` = `0ms`
  - `shared_buffers` = `16GB`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| C1-RC-03 | RC | autovacuum进程CPU占用过高 | root_cause |
| OB-016 | OB | CPU使用率持续超过90% | intermediate |
| OB-018 | OB | pg_stat_activity显示大量active查询 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | surface |

### 因果边

- **C1-RC-03** → **OB-016**: autovacuum进程因配置不当（如autovacuum_vacuum_cost_delay过低）或表膨胀严重，进入高强度的清理循环，持续占用CPU资源，导致系统整体CPU使用率持续超过90%。
- **OB-016** → **OB-018**: 系统CPU资源被autovacuum进程大量占用，导致其他业务查询进程的CPU时间片被严重挤占，执行速度变慢，在pg_stat_activity视图中表现为大量查询长时间处于active状态。
- **OB-018** → **OB-004**: 大量业务查询因CPU资源不足而执行缓慢，无法在预期时间内完成，从应用端感知为查询响应时间普遍异常升高，部分查询甚至触发应用超时。

## 诊断过程

### 告警触发 [T+0m]

DBA收到应用告警，多个业务模块报告数据库查询超时，用户投诉页面加载缓慢。通过监控大盘初步观察，主库的查询平均响应时间（P95）从平时的50ms飙升至2秒以上。

**观察到的现象**: OB-004

### 排查过程 [T+5m]

DBA首先登录主库，检查当前活动会话和系统资源使用情况。

**观察到的现象**: OB-016, OB-018

**执行的命令**:

```sql
gsql -d postgres -c "SELECT pid, usename, application_name, state, query, now()-query_start as duration FROM dbe_perf.session WHERE state='active' ORDER BY duration DESC LIMIT 10;"
```

```sql
top -c -u gaussdb
```

```sql
gsql -d postgres -c "SELECT datname, pid, query, now()-query_start as duration FROM pg_stat_activity WHERE state='active' AND query NOT LIKE '%autovacuum%' ORDER BY duration DESC;"
```

**关键发现**: 1. `pg_stat_activity`显示大量业务查询处于active状态且已运行较长时间（OB-018）。2. `top`命令显示数据库进程`gaussdb`的CPU使用率高达98%（OB-016）。3. 进一步查看，发现CPU占用最高的几个进程均为`autovacuum: VACUUM`进程。

**考虑的假设**: C1-RC-01, C1-RC-02, C1-RC-03
**排除的假设**: C1-RC-01：检查`dbe_perf.statement`视图，未发现大量新增的全表扫描语句。, C1-RC-02：检查连接数和QPS，未发现异常突增，且慢查询多为原本较快的简单查询，不符合短查询特征。

### 根因确认 [T+15m]

聚焦于autovacuum进程，检查其配置和当前活动。

**确认根因**: C1-RC-03
**证据**: 执行命令 `gsql -d postgres -c "SELECT datname, relname, phase, heap_blks_total, heap_blks_scanned FROM dbe_perf.autovacuum WHERE pid IN (SELECT pid FROM pg_stat_activity WHERE backend_type LIKE 'autovacuum%') ORDER BY query_start;"` 发现多个autovacuum进程正在对几个巨大的业务表进行全表扫描式VACUUM。检查参数 `show autovacuum_vacuum_cost_delay;` 结果为 `0ms`，这意味着autovacuum进程几乎不受I/O延迟限制，会以最大速度运行，疯狂消耗CPU。同时，`show autovacuum_max_workers;` 为3，多个高CPU消耗的autovacuum worker并发，直接导致系统CPU资源耗尽。

### 修复措施

临时调整autovacuum参数以降低其CPU占用，并为问题表安排单独维护。

**修复操作**:

- 使用gsql连接数据库，动态调整参数：`ALTER SYSTEM SET autovacuum_vacuum_cost_delay TO '20ms';`
- 执行 `SELECT pg_reload_conf();` 使参数生效。
- 观察CPU使用率和autovacuum进程状态，确认CPU使用率下降至合理范围（~40%），业务查询响应时间逐步恢复正常。
- 后续计划：对频繁更新且体积巨大的表，在业务低峰期使用`VACUUM (VERBOSE, ANALYZE) <table_name>;`进行手动维护，并考虑优化`autovacuum_vacuum_scale_factor`等参数。
