# 核心交易表膨胀引发磁盘空间告警与查询性能劣化

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `C3-RC-03_EP-DSK_L3` |
| 生成模式 | direct |
| 根因 | C3-RC-03 — 表/索引膨胀致空间持续增长 |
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
  - `autovacuum` = `on`
  - `autovacuum_vacuum_scale_factor` = `0.2`
  - `autovacuum_analyze_scale_factor` = `0.1`
  - `maintenance_work_mem` = `64MB`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| C3-RC-03 | RC | 表/索引膨胀致空间持续增长 | root_cause |
| OB-007 | OB | 死元组比例超过阈值 | intermediate |
| OB-006 | OB | 统计信息严重滞后 | intermediate |
| OB-027 | OB | pg_database_size突增 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | intermediate |
| OB-024 | OB | 磁盘使用率超过阈值 | surface |

### 因果边

- **C3-RC-03** → **OB-007**: 由于autovacuum配置不当或清理速率不足，高并发的UPDATE/DELETE操作产生的大量死元组无法被及时清理，导致死元组比例持续超过健康阈值。
- **OB-007** → **OB-006**: 死元组比例过高会影响统计信息收集的准确性，同时autovacuum进程忙于清理死元组，可能延迟或干扰了analyze操作的执行，导致表的统计信息（如行数、数据分布）严重滞后于实际数据状态。
- **OB-006** → **OB-027**: 统计信息滞后导致优化器无法生成高效的执行计划，大量查询被迫进行低效的全表扫描或使用膨胀的索引，这些低效操作不仅消耗更多CPU和I/O，其产生的临时数据、WAL日志以及表/索引本身的物理膨胀，共同导致数据库物理文件（pg_database_size）的异常快速增长。
- **OB-027** → **OB-004**: 数据库物理文件（数据文件、索引文件）的持续膨胀，导致即使简单的查询也需要扫描更多的数据页，I/O开销显著增加，同时膨胀的索引也降低了索引查找的效率，最终表现为应用层感知的查询响应时间（RT）普遍升高。
- **OB-004** → **OB-024**: 查询响应时间升高引发业务重试或积压，系统负载维持高位，持续的低效I/O操作和物理文件的增长不断消耗磁盘空间，最终触发磁盘使用率超过预设的告警阈值（如90%）。

## 误导假设

### 假设 1: C3-RC-01 — 归档进程长期阻塞致WAL无法释放

- 支持该假设的 OB: OB-024, OB-025
- 排除证据: DBA通过gsql连接到数据库，检查WAL归档状态：`SELECT * FROM pg_stat_archiver;`。发现`last_archived_time`持续更新，`failed_count`为0，且`pg_xlog`（或`pg_wal`）目录大小稳定，未出现异常堆积。同时检查`archive_command`配置正常，归档日志目标目录空间充足。这排除了因归档失败导致WAL日志无法清理，进而占用磁盘空间的可能性。磁盘空间的主要增长点并非WAL目录。

## 诊断过程

### 告警触发 [T+0m]

监控平台触发告警，显示数据库主节点（Primary）的`/data`分区磁盘使用率已达到92%，超过90%的告警阈值。同时，业务侧反馈部分核心交易查询响应时间变慢。

**观察到的现象**: OB-024, OB-004

### 排查过程 [T+15m]

DBA首先登录服务器，使用`df -h`确认`/data`分区使用率确为92%。初步怀疑是WAL日志堆积或备份文件未清理。检查归档和WAL目录。

**观察到的现象**: OB-025

**执行的命令**:

```sql
df -h /data
```

```sql
du -sh /data/gaussdb/data/pg_xlog/
```

```sql
gsql -d postgres -c "SELECT * FROM pg_stat_archiver;"
```

**关键发现**: `/data/gaussdb/data/pg_xlog/`目录大小正常（约2GB）。`pg_stat_archiver`视图显示归档进程运行正常，`last_archived_time`为几分钟前，无失败记录。

**考虑的假设**: C3-RC-01
**排除的假设**: C3-RC-01 — 归档进程运行正常，WAL目录无异常增长，排除此原因。

### 排查过程 [T+30m]

排除WAL问题后，DBA转向分析数据库内部空间占用。检查数据库总体大小和表空间使用情况，发现业务数据库`finance_db`近一周增长异常。进一步定位到具体的表和索引。

**观察到的现象**: OB-027

**执行的命令**:

```sql
gsql -d postgres -c "SELECT datname, pg_database_size(oid) FROM pg_database ORDER BY 2 DESC;"
```

```sql
gsql -d finance_db -c "SELECT schemaname, tablename, pg_relation_size('"' || schemaname || '"."' || tablename || '"') as table_size, pg_total_relation_size('"' || schemaname || '"."' || tablename || '"') as total_size FROM pg_tables WHERE schemaname NOT LIKE 'pg_%' AND schemaname != 'information_schema' ORDER BY total_size DESC LIMIT 10;"
```

**关键发现**: 数据库`finance_db`大小在一周内从200GB增长至350GB。其中，核心交易表`t_trade_record`及其索引占用了超过180GB空间。表大小与总大小（含索引）相差不大，暗示索引可能膨胀不严重，但表本身巨大。

### 排查过程 [T+50m]

DBA怀疑表膨胀。检查`t_trade_record`表的死元组比例和最近一次分析时间。同时观察当前活跃查询，确认是否存在大量全表扫描。

**观察到的现象**: OB-007, OB-006

**执行的命令**:

```sql
gsql -d finance_db -c "SELECT schemaname, relname, n_live_tup, n_dead_tup, last_autovacuum, last_autoanalyze FROM pg_stat_all_tables WHERE relname = 't_trade_record';"
```

**关键发现**: 表`t_trade_record`的`n_dead_tup`高达4500万，`n_live_tup`约为1亿，死元组比例超过30%，远超健康水平（通常<10%）。`last_autoanalyze`是3天前，而该表每日有数百万次更新。

### 根因确认 [T+65m]

综合以上信息，确认根因。高并发的UPDATE操作（如更新订单状态）产生了海量死元组。虽然autovacuum开启，但`autovacuum_vacuum_scale_factor`为默认的0.2，触发阈值过高（需2千万死元组才触发），且单次清理的内存（`maintenance_work_mem`）可能不足，导致清理速度跟不上产生速度。死元组堆积导致表物理膨胀，统计信息滞后，查询性能下降，并最终占满磁盘空间。

**确认根因**: C3-RC-03
**证据**: 1. 表`t_trade_record`死元组比例超30%，且`last_autoanalyze`滞后。2. 该表物理文件（`pg_relation_size`）异常巨大且持续增长，是数据库总空间增长的主要贡献者。3. 排除WAL归档、临时文件、备份文件等其他常见空间占用原因。

### 修复措施

采取紧急措施释放空间并优化配置，长期进行表维护。

**修复操作**:

- 1. 紧急在业务低峰期对`t_trade_record`表执行手动VACUUM FULL：`gsql -d finance_db -c \"VACUUM FULL VERBOSE t_trade_record;\"`，此操作会重写表文件，回收死元组占用空间，但会锁表。
- 2. 调整该表的autovacuum参数，降低触发阈值，增加清理频率：`ALTER TABLE t_trade_record SET (autovacuum_vacuum_scale_factor = 0.05, autovacuum_vacuum_cost_delay = 10);`
- 3. 适当全局调大`maintenance_work_mem`，提升单次autovacuum效率。
- 4. 建立定期监控，对死元组比例和表膨胀率高的表进行预警，并规划定期的`VACUUM FULL`或使用`pg_repack`工具在线重组。
