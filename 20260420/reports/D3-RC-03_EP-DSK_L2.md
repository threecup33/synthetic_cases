# 隐式类型转换导致查询Hang与WAL堆积引发的磁盘空间告警

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `D3-RC-03_EP-DSK_L2` |
| 生成模式 | direct |
| 根因 | D3-RC-03 — 数据类型不匹配 |
| 表象入口 | OB-024 — 磁盘使用率超过阈值 |
| 入口组 | EP-DSK |
| 复杂度等级 | L2 (score=5) |
| 链路深度 | 3 |
| 涉及 OB 数 | 3 |
| 误导假设数 | 0 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 主备
- 节点数: 2
- 数据库版本: openGauss 5.0.0
- 关键配置:
  - `wal_level` = `logical`
  - `max_wal_size` = `64GB`
  - `checkpoint_timeout` = `15min`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| D3-RC-03 | RC | 数据类型不匹配 | root_cause |
| OB-005 | OB | 语句长时间running无进展 | intermediate |
| OB-025 | OB | WAL目录大小异常增长 | intermediate |
| OB-024 | OB | 磁盘使用率超过阈值 | surface |

### 因果边

- **D3-RC-03** → **OB-005**: 应用层程序错误地将一个包含大量文本数据的VARCHAR字段与一个INTEGER字段进行比较，导致查询执行计划选择了错误的嵌套循环连接，并触发了隐式类型转换。由于数据量巨大且转换效率低下，该查询陷入长时间运行状态，无法完成。
- **OB-005** → **OB-025**: 该长时间运行的查询是一个大事务的一部分，它持续产生WAL日志。由于事务未提交，其产生的WAL日志无法被回收或归档，导致pg_xlog（或pg_wal）目录下的WAL文件持续堆积，目录大小异常增长。
- **OB-025** → **OB-024**: WAL目录位于数据库数据盘上。由于WAL文件无法被清理，其占用的磁盘空间持续增加，最终触发了磁盘使用率超过预设阈值（如90%）的告警。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发告警，显示数据库主节点数据盘使用率超过90%阈值。

**观察到的现象**: OB-024

### 排查过程 [T+5m]

DBA登录主节点，首先检查磁盘空间占用明细，发现pg_xlog目录异常巨大。随后检查当前活动会话和WAL生成情况。

**观察到的现象**: OB-025, OB-005

**执行的命令**:

```sql
df -h /data/gaussdb/data
```

```sql
du -sh /data/gaussdb/data/pg_xlog
```

```sql
gsql -p 26000 -d postgres -c "SELECT pid, state, query, xact_start, now()-xact_start AS duration FROM pg_stat_activity WHERE state='active' AND xact_start IS NOT NULL ORDER BY duration DESC;"
```

```sql
gsql -p 26000 -d postgres -c "SELECT pg_current_xlog_location(), pg_xlogfile_name(pg_current_xlog_location());"
```

```sql
gsql -p 26000 -d postgres -c "SELECT slot_name, active, restart_lsn, confirmed_flush_lsn FROM pg_replication_slots;"
```

**关键发现**: 1. /data/gaussdb/data/pg_xlog目录占用超过50GB，远超正常范围。2. 发现一个会话（pid=12345）已运行超过2小时，状态为‘active’，其执行的SQL是一个涉及大表连接的复杂查询。3. 逻辑复制槽状态正常，无积压。4. 备库复制延迟正常。

**考虑的假设**: C3-RC-06, E1-RC-04
**排除的假设**: C3-RC-06（主备复制延迟致主库保留WAL无法回收）：检查备库replay_lsn与主库sent_lsn，差距很小，复制延迟正常，排除。, E1-RC-04（归档命令长期失败）：检查归档目录和日志，近期归档命令执行成功，且max_wal_size未触发，排除。

### 根因确认 [T+30m]

DBA深入分析长时间运行的查询语句，并检查其执行计划。

**确认根因**: D3-RC-03
**证据**: 使用gsql的\d+命令检查相关表结构，发现查询语句 `SELECT ... FROM large_table_a JOIN large_table_b ON a.varchar_field = b.int_field ...` 中，连接条件 `a.varchar_field = b.int_field` 存在数据类型不匹配（VARCHAR与INTEGER）。通过 `EXPLAIN (VERBOSE, COSTS OFF) ` 分析该查询，执行计划显示优化器选择了Nested Loop连接，并对`large_table_a`的每一行尝试将`varchar_field`转换为INTEGER以与`b.int_field`比较，产生了巨大的隐式转换开销，导致查询无法完成。同时，该查询位于一个未提交的事务中，持续产生WAL。

### 修复措施

终止问题会话，清理WAL空间，修正应用SQL。

**修复操作**:

- 使用 `SELECT pg_terminate_backend(12345);` 终止长时间运行的会话。
- 会话终止后，检查点完成，过期的WAL文件被自动清理，磁盘使用率下降。
- 联系应用开发团队，修正SQL语句中的连接条件，确保数据类型一致，例如使用 `a.varchar_field = b.int_field::text` 或修改表结构。
- 建议在测试环境增加SQL审核，避免隐式类型转换在连接条件中出现。
