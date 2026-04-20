# 核心交易表膨胀导致磁盘I/O瓶颈与查询性能劣化

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `C3-RC-03_EP-QRY_L3` |
| 生成模式 | direct |
| 根因 | C3-RC-03 — 表/索引膨胀致空间持续增长 |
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
  - `shared_buffers` = `32GB`
  - `work_mem` = `64MB`
  - `maintenance_work_mem` = `2GB`
  - `autovacuum` = `on`
  - `autovacuum_vacuum_scale_factor` = `0.2`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| C3-RC-03 | RC | 表/索引膨胀致空间持续增长 | root_cause |
| OB-027 | OB | pg_database_size突增 | intermediate |
| OB-024 | OB | 磁盘使用率超过阈值 | intermediate |
| OB-028 | OB | 磁盘I/O等待率高（await持续高） | intermediate |
| OB-001 | OB | 全表扫描（Seq Scan） | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | surface |

### 因果边

- **C3-RC-03** → **OB-027**: 由于表及其索引因频繁的UPDATE/DELETE操作产生大量死元组，且autovacuum清理不及时，导致物理文件（表文件、索引文件）持续膨胀，数据库目录占用空间快速增长。
- **OB-027** → **OB-024**: 数据库文件（特别是数据目录）的持续膨胀，直接占用了大量磁盘空间，导致磁盘使用率快速上升并超过预设的告警阈值（如85%）。
- **OB-024** → **OB-028**: 磁盘空间接近满时，文件系统分配新空间和数据库读写操作的效率下降，I/O队列长度增加，导致磁盘I/O等待时间（await）显著升高。
- **OB-028** → **OB-001**: 高I/O等待导致所有需要访问磁盘的查询变慢。对于原本依赖索引的查询，由于索引文件膨胀且物理分散，随机I/O成本剧增，优化器可能判断全表扫描（顺序I/O）的成本更低，从而选择执行计划突变，进行全表扫描。
- **OB-001** → **OB-004**: 对大型表进行全表扫描需要读取大量膨胀的数据页，在高I/O延迟的环境下，扫描时间大幅增加，导致查询响应时间异常升高，触发应用超时告警。

## 误导假设

### 假设 1: C3-RC-01 — 归档进程长期阻塞致WAL无法释放

- 支持该假设的 OB: OB-024, OB-025
- 排除证据: DBA检查了WAL目录（`pg_xlog`或`pg_wal`）大小，发现其稳定在正常范围（`du -sh $PGDATA/pg_xlog`）。同时查询`pg_stat_archiver`视图，显示`last_archived_time`与当前时间接近，`failed_count`为0，表明归档进程运行正常，WAL日志能被及时归档和清理。磁盘空间的主要增长点在于数据文件目录（`base/`），而非WAL目录。

## 诊断过程

### 告警触发 [T+0m]

DBA收到应用监控告警，显示核心交易系统的多个查询接口响应时间（P99）从平时的50ms飙升至5秒以上，大量请求超时，用户投诉激增。通过gsql连接到数据库，在`dbe_perf.session_history`中确认了相关慢查询的存在。

**观察到的现象**: OB-004

### 排查过程 [T+15m]

DBA首先检查系统资源状态。使用`df -h`发现数据库所在数据盘使用率已达92%（阈值85%）。使用`iostat -x 1`观察磁盘I/O，发现`await`指标持续在100ms以上，远高于正常的5ms。初步怀疑磁盘空间或I/O是瓶颈。考虑到磁盘满的可能原因，DBA首先怀疑是WAL归档问题（C3-RC-01）。

**观察到的现象**: OB-024, OB-028

**执行的命令**:

```sql
gsql -d postgres -c "SELECT * FROM dbe_perf.session_history WHERE start_time > now() - interval '10 minutes' ORDER BY duration DESC LIMIT 10;"
```

```sql
df -h /data/gaussdb
```

```sql
iostat -x 1
```

```sql
du -sh /data/gaussdb/data/pg_xlog
```

```sql
gsql -d postgres -c "SELECT * FROM pg_stat_archiver;"
```

**关键发现**: 1. 磁盘使用率92%。2. 磁盘I/O等待（await）极高。3. WAL目录大小正常（约16GB），归档状态正常，`last_archived_time`为最近时间。

**考虑的假设**: C3-RC-01
**排除的假设**: C3-RC-01：WAL归档正常，目录大小稳定，不是空间增长主因。

### 根因确认 [T+45m]

排除归档问题后，DBA聚焦于数据文件本身。检查数据库总体大小和表空间使用情况，发现核心数据库尺寸在过去一周增长了约300GB。进一步分析核心交易表`t_order`及其索引。

**执行的命令**:

```sql
gsql -d mydb -c "SELECT pg_database_size('mydb');"
```

```sql
gsql -d mydb -c "SELECT schemaname, tablename, pg_relation_size(schemaname||'.'||tablename) as table_size, pg_total_relation_size(schemaname||'.'||tablename) as total_size FROM pg_tables WHERE schemaname NOT LIKE 'pg_%' AND schemaname != 'information_schema' ORDER BY total_size DESC LIMIT 5;"
```

```sql
gsql -d mydb -c "SELECT schemaname, relname, n_dead_tup, n_live_tup, last_autovacuum FROM pg_stat_all_tables WHERE relname = 't_order';"
```

```sql
gsql -d mydb -c "EXPLAIN (ANALYZE, BUFFERS) SELECT * FROM t_order WHERE user_id = 12345 AND create_time > '2024-01-01';" (模拟一个典型慢查询)
```

**确认根因**: C3-RC-03
**证据**: 1. `t_order`表的`pg_total_relation_size`高达450GB，但根据业务数据量估算，其有效数据应不超过150GB，膨胀率约200%。2. `pg_stat_all_tables`显示该表`n_dead_tup`（死元组数）超过2亿，`last_autovacuum`在24小时前，说明autovacuum清理速度跟不上业务UPDATE/DELETE产生死元组的速度。3. 对`t_order`表的查询执行计划显示，原本应走`idx_user_time`索引的查询，因索引膨胀导致估算成本过高，优化器选择了全表扫描（Seq Scan）。表与索引的物理膨胀是磁盘空间增长（OB-027 -> OB-024）和I/O性能恶化（OB-028）的根本原因，进而导致执行计划劣化（OB-001）和响应时间飙升（OB-004）。

### 修复措施

采取紧急措施释放空间并优化性能，随后制定长期维护策略。

**修复操作**:

- 1. 业务低峰期，对`t_order`表执行`VACUUM FULL`（或`ALTER TABLE t_order REORG`）以回收空间。由于表巨大，操作耗时，需提前申请维护窗口。
- 2. 对相关膨胀索引执行`REINDEX INDEX idx_user_time;`。
- 3. 临时调整`t_order`表的autovacuum参数，降低`autovacuum_vacuum_scale_factor`并提高`autovacuum_vacuum_cost_limit`，加速死元组清理。
- 4. 建议业务侧对历史数据进行归档，并考虑对核心流水表进行按时间分区，便于管理和维护。
