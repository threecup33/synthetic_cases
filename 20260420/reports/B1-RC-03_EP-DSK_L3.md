# 因autovacuum配置不当导致死元组堆积、计划劣化与磁盘空间耗尽

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `B1-RC-03_EP-DSK_L3` |
| 生成模式 | direct |
| 根因 | B1-RC-03 — autovacuum被禁用或配置不当 |
| 表象入口 | OB-024 — 磁盘使用率超过阈值 |
| 入口组 | EP-DSK |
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
  - `autovacuum` = `off`
  - `autovacuum_vacuum_scale_factor` = `0.5`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| B1-RC-03 | RC | autovacuum被禁用或配置不当 | root_cause |
| OB-007 | OB | 死元组比例超过阈值 | intermediate |
| OB-003 | OB | 执行计划发生突变 | intermediate |
| OB-001 | OB | 全表扫描（Seq Scan） | intermediate |
| OB-028 | OB | 磁盘I/O等待率高（await持续高） | intermediate |
| OB-024 | OB | 磁盘使用率超过阈值 | surface |

### 因果边

- **B1-RC-03** → **OB-007**: autovacuum进程被禁用或配置的清理阈值过高，导致无法及时清理UPDATE/DELETE操作产生的死元组，死元组在表中持续累积。
- **OB-007** → **OB-003**: 表中死元组比例过高，导致优化器基于统计信息估算的行数严重失真，原本使用索引的计划成本估算变高，从而选择了全表扫描计划。
- **OB-003** → **OB-001**: 执行计划从高效的索引扫描（Index Scan）突变为低效的全表扫描（Seq Scan），导致需要读取的数据页数量剧增。
- **OB-001** → **OB-028**: 大量全表扫描操作需要从磁盘读取海量数据页，导致磁盘I/O请求队列积压，磁盘await时间（I/O等待时间）持续升高。
- **OB-028** → **OB-024**: 磁盘I/O等待时间高，导致数据库进程（如autovacuum、查询）执行缓慢，数据写入和清理效率降低，表空间无法及时回收，磁盘使用率持续增长直至超过阈值。

## 误导假设

### 假设 1: B1-RC-01 — 缺少必要索引

- 支持该假设的 OB: OB-001, OB-003
- 排除证据: DBA通过gsql连接到数据库，使用 `\d+` 命令检查了业务核心表，确认相关查询字段上已存在B-tree索引。进一步使用 `EXPLAIN (ANALYZE, BUFFERS) SELECT ...` 分析慢查询，发现执行计划显示‘Seq Scan on table_name’，但‘Index Cond:’部分为空，且‘Rows Removed by Filter:’数量巨大，表明优化器评估后主动放弃了索引扫描，而非索引缺失。同时查询 `dbe_perf.statement` 视图，发现同一SQL的历史执行计划曾使用过索引扫描，排除了索引不存在的可能。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发告警，显示数据库主节点数据盘使用率超过90%阈值，且仍在持续增长。

**观察到的现象**: OB-024

### 排查过程 [T+15m]

DBA登录主节点，首先检查数据库总体大小和表空间使用情况，发现业务主库大小异常。同时，业务方反馈多个核心查询响应时间从几分钟延长到数十分钟，应用出现超时。

**观察到的现象**: OB-027, OB-028, OB-004

**执行的命令**:

```sql
gsql -d postgres -c "SELECT pg_database_size('业务库名');"
```

```sql
gsql -d 业务库名 -c "SELECT schemaname, tablename, pg_total_relation_size(schemaname||'.'||tablename) as size FROM pg_tables WHERE schemaname NOT IN ('pg_catalog', 'information_schema') ORDER BY size DESC LIMIT 5;"
```

**关键发现**: 业务数据库总大小在过去一周内增长了约40%，远超业务数据增量预期。几个核心业务表物理尺寸巨大。同时，通过 `top` 和 `iostat -x 1` 命令观察到数据库进程磁盘读await时间持续在100ms以上，CPU iowait较高。

**考虑的假设**: B1-RC-01
**排除的假设**: B1-RC-01 (已通过检查索引存在性和分析历史执行计划排除)

### 根因确认 [T+45m]

排除索引缺失后，DBA开始分析表膨胀和查询计划劣化的原因。检查表的死元组情况和autovacuum状态。

**确认根因**: B1-RC-03
**证据**: 1. 执行 `gsql -d 业务库名 -c "SELECT schemaname, relname, n_live_tup, n_dead_tup, round(n_dead_tup::numeric/(n_live_tup+n_dead_tup),2) as dead_ratio FROM pg_stat_user_tables WHERE n_live_tup > 0 ORDER BY dead_ratio DESC LIMIT 5;"`，发现多个核心表的死元组比例（dead_ratio）超过30%，严重超标。
2. 执行 `gsql -d postgres -c "SHOW autovacuum; SHOW autovacuum_vacuum_scale_factor;"`，发现 `autovacuum` 参数被设置为 `off`，且 `autovacuum_vacuum_scale_factor` 为0.5（意味着死元组占比超过50%才会触发清理，阈值过高）。
3. 查询 `dbe_perf.thread_wait_status` 视图，未发现活跃的autovacuum worker进程。结合高死元组比例，确认autovacuum机制未生效。
4. 对高死元比例的表手动执行 `VACUUM ANALYZE` 后，再次执行问题SQL，执行计划恢复为索引扫描，响应时间恢复正常。这证实了死元组堆积是计划劣化和I/O压力的直接原因，而根本原因是autovacuum被禁用且阈值配置不当。

### 修复措施

启用autovacuum并调整参数，立即清理膨胀表，并设置监控。

**修复操作**:

- 1. 通过gsql执行 `ALTER SYSTEM SET autovacuum = on;` 和 `ALTER SYSTEM SET autovacuum_vacuum_scale_factor = 0.05;`（调整为5%）。
- 2. 执行 `SELECT pg_reload_conf();` 使配置生效。
- 3. 在业务低峰期，对死元组比例最高的表使用 `VACUUM FULL` 命令回收物理空间。
- 4. 将表死元组比例和autovacuum活动状态加入日常监控。
- 5. 建议开发规范，避免在事务中长时间持有大量更新/删除操作。
