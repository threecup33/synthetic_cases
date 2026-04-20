# 批量导入程序逻辑错误导致唯一键冲突重试，引发WAL日志暴增和磁盘空间告警

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `D3-RC-04_EP-DSK_L1` |
| 生成模式 | direct |
| 根因 | D3-RC-04 — 约束冲突（唯一键/外键） |
| 表象入口 | OB-024 — 磁盘使用率超过阈值 |
| 入口组 | EP-DSK |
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
  - `wal_level` = `hot_standby`
  - `max_wal_size` = `64GB`
  - `checkpoint_timeout` = `15min`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| D3-RC-04 | RC | 约束冲突（唯一键/外键） | root_cause |
| OB-025 | OB | WAL目录大小异常增长 | intermediate |
| OB-024 | OB | 磁盘使用率超过阈值 | surface |

### 因果边

- **D3-RC-04** → **OB-025**: 应用批量导入程序存在逻辑错误，在遇到唯一键冲突时未正确处理事务回滚，导致大量重复的INSERT操作持续失败并重试。每次失败的INSERT都会产生WAL日志，但由于事务未提交，这些WAL日志无法被回收，导致pg_xlog目录（WAL目录）空间被大量未提交事务的WAL日志快速占满。
- **OB-025** → **OB-024**: WAL目录（pg_xlog）位于数据盘上，其空间持续异常增长，最终耗尽数据盘可用空间，触发磁盘使用率超过阈值的告警。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发磁盘使用率告警，显示主库（Primary）数据盘使用率超过95%阈值。告警信息显示磁盘空间在过去2小时内快速下降。

**观察到的现象**: OB-024

### 排查过程 [T+15m]

DBA登录主库，首先检查数据库总体大小和表空间使用情况，未发现异常增长。随后检查WAL目录大小，发现其占用远超正常水平。同时观察到数据库中存在大量活跃事务，且pg_log中频繁出现唯一键冲突的错误日志。

**观察到的现象**: OB-025, OB-018

**执行的命令**:

```sql
df -h /data/gaussdb/data
```

```sql
gsql -d postgres -c "SELECT pg_database_size('postgres');"
```

```sql
du -sh /data/gaussdb/data/pg_xlog
```

```sql
gsql -d postgres -c "SELECT count(*) FROM pg_stat_activity WHERE state='active';"
```

```sql
tail -100 /data/gaussdb/data/pg_log/postgresql-*.log | grep -E 'duplicate key|ERROR'
```

**关键发现**: 1. 数据盘使用率96%，其中`/data/gaussdb/data/pg_xlog`目录占用超过200GB，远超配置的`max_wal_size`（64GB）。2. `pg_stat_activity`显示有数十个活跃的INSERT会话。3. 数据库日志中持续出现大量`ERROR: duplicate key value violates unique constraint "uk_user_email"`错误。

**考虑的假设**: C3-RC-03, C3-RC-06
**排除的假设**: C3-RC-03（表/索引膨胀）：检查主要业务表大小和膨胀率（`pg_relation_size`, `pgstattuple`），未发现异常膨胀。, C3-RC-06（主备复制延迟）：检查备库复制状态（`gs_ctl query -D /data/gaussdb/data`），`replay_lsn`与`sent_lsn`差距很小，复制延迟正常。

### 根因确认 [T+45m]

进一步分析应用日志和数据库会话，定位到问题根源。一个夜间批量用户数据导入程序（Java应用）存在逻辑缺陷：它在遇到唯一键冲突时，仅捕获了异常并打印日志，但未执行`ROLLBACK`或结束当前事务，而是继续在同一个事务中尝试下一条记录。这导致事务一直处于打开状态，其产生的WAL日志无法被checkpoint清理。同时，程序的重试机制导致同一批冲突数据被反复尝试插入，产生海量WAL日志，迅速填满磁盘。

**确认根因**: D3-RC-04
**证据**: 1. 通过`gsql -c "SELECT xid, query FROM pg_stat_activity WHERE query LIKE '%INSERT INTO users%';"`找到问题会话及其事务ID（xid）。2. 结合应用日志，确认该会话对应批处理作业，且日志中显示大量“数据重复，跳过”但未回滚事务的记录。3. 检查该事务的持续时间（`now() - xact_start`），发现已持续数小时，远超正常批处理时间。这证实了长事务因约束冲突而未能结束，是WAL堆积的直接原因。

### 修复措施

紧急终止问题会话，清理WAL空间，并修复应用逻辑。

**修复操作**:

- 使用`SELECT pg_terminate_backend(pid) FROM pg_stat_activity WHERE query LIKE '%INSERT INTO users%' AND state='active';`终止所有相关的批量导入会话。
- 终止会话后，等待checkpoint完成，观察`pg_xlog`目录大小开始下降。
- 联系应用开发团队，修复批量导入程序逻辑：在遇到唯一键冲突时，必须执行明确的事务回滚或提交，并确保每条记录在独立的事务中处理或使用`ON CONFLICT`子句。
- 为预防类似问题，考虑在数据库层面设置`idle_in_transaction_session_timeout`参数，自动终止长时间空闲的事务。
