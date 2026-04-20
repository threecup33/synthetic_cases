# 因autovacuum配置不当导致表膨胀引发全表扫描，最终致使CPU持续高负载

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `B1-RC-03_EP-CPU_L2` |
| 生成模式 | direct |
| 根因 | B1-RC-03 — autovacuum被禁用或配置不当 |
| 表象入口 | OB-016 — CPU使用率持续超过90% |
| 入口组 | EP-CPU |
| 复杂度等级 | L1 (score=4) |
| 链路深度 | 3 |
| 涉及 OB 数 | 3 |
| 误导假设数 | 0 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 主备
- 节点数: 2
- 数据库版本: openGauss 5.0.0
- 关键配置:
  - `autovacuum` = `off`
  - `autovacuum_naptime` = `1min`
  - `autovacuum_vacuum_scale_factor` = `0.2`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| B1-RC-03 | RC | autovacuum被禁用或配置不当 | root_cause |
| OB-007 | OB | 死元组比例超过阈值 | intermediate |
| OB-001 | OB | 全表扫描（Seq Scan） | intermediate |
| OB-016 | OB | CPU使用率持续超过90% | surface |

### 因果边

- **B1-RC-03** → **OB-007**: autovacuum进程被禁用或清理间隔过长，导致无法及时清理UPDATE/DELETE操作产生的死元组，死元组在表中持续累积，比例超过阈值。
- **OB-007** → **OB-001**: 表中死元组比例过高，导致表的实际有效数据密度降低。当查询需要扫描大量数据时，优化器可能认为全表扫描（过滤掉死元组）的成本低于使用索引回表（需要访问更多膨胀的页面），从而选择低效的执行计划，频繁触发全表扫描。
- **OB-001** → **OB-016**: 大量并发查询执行全表扫描，需要顺序读取大量数据页并进行过滤计算，这种CPU密集型操作导致数据库进程的CPU使用率持续处于高位。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发告警，显示数据库主节点CPU使用率持续超过95%，持续时间超过15分钟。通过gsql连接数据库，发现查询响应普遍变慢。

**观察到的现象**: OB-016

### 排查过程 [T+5m]

首先排查当前活跃会话和资源消耗。使用gsql连接到数据库，查询当前活跃会话和资源消耗情况。

**观察到的现象**: OB-001, OB-007

**执行的命令**:

```sql
gsql -d postgres -p 5432 -c "SELECT pid, usename, application_name, state, query, now()-query_start AS duration FROM pg_stat_activity WHERE state != 'idle' ORDER BY duration DESC LIMIT 10;"
```

```sql
gsql -d postgres -p 5432 -c "SELECT * FROM dbe_perf.session_stat WHERE pid = <高CPU进程PID>;"
```

```sql
gsql -d postgres -p 5432 -c "EXPLAIN (ANALYZE, BUFFERS) <一个运行缓慢的查询语句>;"
```

**关键发现**: 发现多个长时间运行的会话，其执行计划显示对核心业务表`orders`进行了全表扫描（Seq Scan）。该表数据量约1000万行，但扫描行数显示远高于此。检查`pg_stat_user_tables`发现该表的`n_dead_tup`（死元组数）异常高，达到800万。

**考虑的假设**: B1-RC-01, B1-RC-02
**排除的假设**: B1-RC-01（缺少必要索引）：检查`orders`表，确认在常用查询条件列上存在索引。但执行计划未使用，排除此因。, B1-RC-02（autoanalyze问题）：检查`pg_stat_user_tables`，`last_autoanalyze`时间较近，且`n_mod_since_analyze`不高，统计信息并非严重滞后，排除此因。

### 根因确认 [T+25m]

聚焦于表膨胀问题，检查autovacuum相关配置和运行状态。

**确认根因**: B1-RC-03
**证据**: 执行命令`gsql -d postgres -c 'SHOW autovacuum;'`，返回结果为`off`。进一步检查`postgresql.conf`文件，发现参数`autovacuum = off`被显式设置。同时，检查`pg_stat_all_tables`视图，确认`orders`表的`last_vacuum`和`last_autovacuum`均为很久以前的时间戳，且`autovacuum_count`为0。这证实了autovacuum被全局禁用，导致死元组无法被自动清理，表持续膨胀，进而引发优化器选择全表扫描。

### 修复措施

重新启用autovacuum并对膨胀严重的表进行手动清理以快速恢复。

**修复操作**:

- 1. 在线修改autovacuum参数：`gsql -d postgres -c 'ALTER SYSTEM SET autovacuum = on;'`，并执行`gsql -d postgres -c 'SELECT pg_reload_conf();'`使配置生效。
- 2. 为避免对业务造成瞬时冲击，在业务低峰期对`orders`表执行手动VACUUM ANALYZE：`gsql -d postgres -c 'VACUUM (VERBOSE, ANALYZE) orders;'`。
- 3. 调整`postgresql.conf`中的`autovacuum_vacuum_scale_factor`和`autovacuum_vacuum_cost_limit`，针对写入频繁的表进行更积极的清理。
- 4. 监控CPU使用率和`orders`表的死元组数量，确认指标恢复正常。
