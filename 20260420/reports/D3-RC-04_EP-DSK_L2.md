# 应用循环重试违反唯一键约束导致WAL堆积与磁盘空间告警

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `D3-RC-04_EP-DSK_L2` |
| 生成模式 | direct |
| 根因 | D3-RC-04 — 约束冲突（唯一键/外键） |
| 表象入口 | OB-024 — 磁盘使用率超过阈值 |
| 入口组 | EP-DSK |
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
  - `wal_level` = `logical`
  - `archive_mode` = `on`
  - `archive_command` = `cp %p /archive/%f`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| D3-RC-04 | RC | 约束冲突（唯一键/外键） | root_cause |
| OB-005 | OB | 语句长时间running无进展 | intermediate |
| OB-025 | OB | WAL目录大小异常增长 | intermediate |
| OB-024 | OB | 磁盘使用率超过阈值 | surface |

### 因果边

- **D3-RC-04** → **OB-005**: 一个批量导入数据的应用事务，因违反目标表的唯一键约束而失败回滚。由于应用未正确处理异常，该事务在回滚后立即重试，再次因相同约束冲突而失败，陷入‘执行-冲突-回滚-重试’的循环。在GaussDB中，回滚操作本身会产生WAL日志，且每次重试都会生成新的WAL记录，导致该会话持续处于活动状态，表现为一个长时间运行且无进展的查询。
- **OB-005** → **OB-025**: 该循环重试的事务持续生成回滚WAL记录，但由于事务未最终提交或终止，其产生的WAL日志无法被checkpoint进程回收。同时，主库需要将这些WAL日志持续发送给备库，导致WAL发送进程（WAL Sender）也保持活跃。这导致pg_xlog（或pg_wal）目录下的WAL段文件无法被归档和删除，目录大小持续异常增长。
- **OB-025** → **OB-024**: WAL目录位于数据库数据盘上。由于WAL日志文件无法被清理，其占用的磁盘空间持续累积，最终导致数据盘使用率超过告警阈值（例如90%），触发磁盘空间告警。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发告警，显示数据库主节点（IP: 192.168.1.10）的数据盘使用率达到92%，超过85%的告警阈值。告警信息包含磁盘挂载点 `/data/gaussdb`。

**观察到的现象**: OB-024

### 排查过程 [T+10m]

DBA登录主节点，首先检查磁盘空间占用分布，发现 `/data/gaussdb/pg_xlog` 目录异常巨大。随后检查数据库活动会话和WAL生成情况。

**观察到的现象**: OB-005, OB-025

**执行的命令**:

```sql
df -h /data/gaussdb
```

```sql
du -sh /data/gaussdb/pg_xlog/* | sort -rh | head -20
```

```sql
gsql -p 26000 -d postgres -c "SELECT pid, application_name, state, query_start, query, xact_start FROM pg_stat_activity WHERE state = 'active' AND backend_type = 'client backend' ORDER BY query_start;"
```

```sql
gsql -p 26000 -d postgres -c "SELECT * FROM dbe_perf.stat_bgwriter;"
```

```sql
gsql -p 26000 -d postgres -c "SELECT sent_lsn, write_lsn, flush_lsn, replay_lsn FROM pg_stat_get_wal_senders();"
```

```sql
gsql -p 26000 -d postgres -c "SELECT pg_current_xlog_location(), pg_xlog_location_diff(pg_current_xlog_location(), restart_lsn) AS wal_retained_bytes FROM pg_control_checkpoint();"
```

**关键发现**: 1. `/data/gaussdb/pg_xlog` 目录占用超过100GB。2. 发现一个来自应用服务器（app_user）的会话，其 `query` 字段显示为 `INSERT INTO target_table SELECT * FROM source_staging_table;`，状态为 `active`，`query_start` 时间在2小时前。3. `pg_stat_get_wal_senders` 显示WAL发送正常，但 `pg_xlog_location_diff` 计算显示有大量WAL日志未被回收（约100GB），与目录大小吻合。4. 备库回放正常，无显著延迟。

**考虑的假设**: C3-RC-03, C3-RC-06, E1-RC-04
**排除的假设**: C3-RC-03（表膨胀）：检查主要业务表大小未发现异常突增。, C3-RC-06（主备延迟致WAL无法回收）：备库回放LSN与主库发送LSN基本一致，延迟很小，排除。, E1-RC-04（归档失败）：检查归档目录 `/archive` 发现文件齐全，`archive_command` 执行记录无失败，排除。

### 根因确认 [T+45m]

聚焦于那个长时间运行的INSERT会话。检查该会话的等待事件和锁信息，并分析目标表结构。

**确认根因**: D3-RC-04
**证据**: 1. 查询该会话的等待事件：`SELECT * FROM dbe_perf.wait_events WHERE pid = <pid>;` 显示为 `ClientRead`，表明会话在等待客户端（应用）指令。2. 检查 `target_table` 的表结构：`\d target_table` 发现其有唯一键约束 `UNIQUE (business_key)`。3. 检查应用日志（与开发团队协作），发现该批量导入任务在遇到 `unique constraint violation` 错误后，会记录错误并立即重试整个事务，而未清理 `source_staging_table` 中已导致冲突的数据。4. 在数据库日志 `pg_log/postgresql-*.log` 中，通过该会话的PID过滤，发现大量重复出现的错误日志：`ERROR: duplicate key value violates unique constraint \"target_table_business_key_key\"`。这证实了应用陷入‘冲突-回滚-重试’的死循环，每次循环都产生回滚WAL，但事务未结束，导致WAL无法回收并堆积。

### 修复措施

终止问题会话，清理WAL空间，并修复应用逻辑。

**修复操作**:

- 使用 `SELECT pg_terminate_backend(<pid>);` 终止陷入循环的应用会话。
- 会话终止后，等待并观察checkpoint完成，触发WAL回收：`CHECKPOINT;`。
- 监控 `pg_xlog` 目录大小，确认空间已释放。
- 与开发团队协作，修复数据导入应用逻辑：在重试前，必须先排查并解决导致唯一键冲突的源数据问题，或使用 `ON CONFLICT DO NOTHING/UPDATE` 子句。
- 建议对批量操作增加更细粒度的监控和告警，如长时间运行的INSERT/UPDATE语句。
