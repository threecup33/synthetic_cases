# 核心交易表索引膨胀引发全表扫描，导致业务查询大面积超时

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `B1-RC-05_EP-QRY_L3` |
| 生成模式 | direct |
| 根因 | B1-RC-05 — 索引长期未REINDEX维护 |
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
  - `work_mem` = `64MB`
  - `shared_buffers` = `32GB`
  - `maintenance_work_mem` = `2GB`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| B1-RC-05 | RC | 索引长期未REINDEX维护 | root_cause |
| OB-008 | OB | 索引bloat ratio过高 | intermediate |
| OB-001 | OB | 全表扫描（Seq Scan） | intermediate |
| OB-028 | OB | 磁盘I/O等待率高（await持续高） | intermediate |
| OB-016 | OB | CPU使用率持续超过90% | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | surface |

### 因果边

- **B1-RC-05** → **OB-008**: 由于索引长期未进行REINDEX维护，索引页内存在大量死元组和空间碎片，导致索引物理膨胀，索引扫描效率急剧下降，索引Bloat Ratio持续升高。
- **OB-008** → **OB-001**: 优化器基于统计信息估算索引扫描成本时，由于索引物理尺寸远大于有效数据量，其估算的I/O成本会异常偏高，导致优化器错误地选择了成本更低的顺序扫描（Seq Scan）而非索引扫描。
- **OB-001** → **OB-028**: 大量并发查询执行全表扫描，产生密集的随机I/O请求，远超存储子系统的处理能力，导致磁盘I/O队列深度增加，平均等待时间（await）持续处于高位。
- **OB-001** → **OB-016**: 全表扫描需要从磁盘读取大量数据页到内存并进行处理，这消耗了大量的CPU周期用于数据解析、过滤和计算，导致数据库进程CPU使用率持续超过90%。
- **OB-028** → **OB-004**: 高磁盘I/O等待导致每个查询执行时，大量时间消耗在等待数据从磁盘加载，显著增加了查询的响应时间。
- **OB-016** → **OB-004**: CPU资源饱和，查询任务在运行队列中排队等待CPU时间片，导致查询处理延迟增加，整体响应时间升高。

## 误导假设

### 假设 1: B1-RC-01 — 缺少必要索引

- 支持该假设的 OB: OB-001
- 排除证据: DBA通过gsql连接到数据库，使用`\d+`命令检查了慢查询涉及的核心业务表，确认表上已存在针对查询条件的B-tree索引。进一步使用`EXPLAIN (ANALYZE, BUFFERS)`分析慢查询，发现执行计划中确实显示了该索引的存在，但优化器估算其成本过高而未使用，排除了索引缺失的可能性。

## 诊断过程

### 告警触发 [T+0m]

DBA收到监控告警，显示核心交易系统的多个关键查询平均响应时间从平时的50ms飙升至5秒以上，应用侧出现大量超时错误，用户投诉激增。通过gsql连接到主库，在`dbe_perf.statement_history`中确认了这些查询的执行时间异常升高。

**观察到的现象**: OB-004

### 排查过程 [T+10m]

DBA首先怀疑是索引缺失导致全表扫描。检查表结构后确认索引存在。随后分析实时执行计划，发现优化器选择了全表扫描。同时，通过`top`和`iostat`命令观察到数据库服务器CPU使用率超过95%，磁盘`await`指标持续在50ms以上。检查`pg_stat_activity`，发现大量活跃查询处于`active`状态，且其`wait_event`多为`DataFileRead`。

**观察到的现象**: OB-001, OB-016, OB-028, OB-005

**执行的命令**:

```sql
gsql -d postgres -c "\d+ core_transaction_table"
```

```sql
gsql -d postgres -c "EXPLAIN (ANALYZE, BUFFERS) SELECT * FROM core_transaction_table WHERE trade_date > '2024-01-01' AND status = 'SUCCESS';"
```

```sql
top -b -n 1 | head -20
```

```sql
iostat -x 1 5
```

```sql
gsql -d postgres -c "SELECT query, state, wait_event FROM pg_stat_activity WHERE state = 'active' AND query LIKE '%core_transaction_table%';"
```

```sql
gsql -d postgres -c "SELECT schemaname, tablename, indexname, pg_relation_size(indexrelid) as index_size FROM pg_stat_user_indexes WHERE tablename = 'core_transaction_table';"
```

```sql
gsql -d postgres -c "SELECT schemaname, tablename, pg_relation_size(relid) as table_size FROM pg_stat_user_tables WHERE tablename = 'core_transaction_table';"
```

**关键发现**: 1. 表`core_transaction_table`上存在目标索引`idx_trade_date_status`。2. 执行计划显示为`Seq Scan`。3. 服务器CPU和磁盘I/O负载极高。4. 活跃查询均在等待磁盘I/O。5. 索引`idx_trade_date_status`的物理大小（8GB）接近表本身大小（10GB），比例异常。

**考虑的假设**: B1-RC-01, B1-RC-05, C4-RC-01
**排除的假设**: B1-RC-01：确认索引已存在，非缺失问题。

### 根因确认 [T+45m]

排除索引缺失后，DBA聚焦于索引本身的有效性。通过计算索引膨胀率，确认了根本原因。

**确认根因**: B1-RC-05
**证据**: 使用GaussDB系统函数估算索引的有效空间利用率：`SELECT schemaname, tablename, indexname, pg_relation_size(indexrelid) as index_size, (pg_stat_get_numscans(indexrelid)) as index_scans FROM pg_stat_user_indexes WHERE indexname = 'idx_trade_date_status';` 发现该索引扫描次数近期骤降。进一步使用`SELECT * FROM gs_index_advise('SELECT * FROM core_transaction_table WHERE trade_date > ? AND status = ?');`（模拟）并结合历史维护记录，发现该索引自一年前创建后从未进行过`REINDEX`维护。高并发DML操作产生了大量索引死元组，导致索引Bloat Ratio超过70%，物理I/O成本估算失真，迫使优化器弃用索引。

### 修复措施

在业务低峰期，对膨胀索引进行重建，并优化维护策略。

**修复操作**:

- 1. 使用`REINDEX INDEX CONCURRENTLY idx_trade_date_status;`在线重建索引，避免锁表。
- 2. 重建后，索引大小从8GB降至2.5GB。
- 3. 将`idx_trade_date_status`加入定期维护脚本，每季度执行一次`REINDEX CONCURRENTLY`。
- 4. 监控`dbe_perf.stat_user_indexes`中的`idx_scan`和索引大小变化，设置预警阈值。
