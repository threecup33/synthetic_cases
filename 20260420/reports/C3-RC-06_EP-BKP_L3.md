# 主备复制延迟引发WAL堆积，最终导致磁盘满和备份失败

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `C3-RC-06_EP-BKP_L3` |
| 生成模式 | direct |
| 根因 | C3-RC-06 — 主备复制延迟致主库保留WAL无法回收 |
| 表象入口 | OB-050 — 备份进程退出码非0 |
| 入口组 | EP-BKP |
| 复杂度等级 | L2 (score=7) |
| 链路深度 | 4 |
| 涉及 OB 数 | 5 |
| 误导假设数 | 1 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 主备
- 节点数: 2
- 数据库版本: GaussDB 6.0
- 关键配置:
  - `archive_mode` = `on`
  - `wal_keep_segments` = `1024`
  - `max_connections` = `500`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| C3-RC-06 | RC | 主备复制延迟致主库保留WAL无法回收 | root_cause |
| OB-034 | OB | 主备复制延迟持续升高 | intermediate |
| OB-025 | OB | WAL目录大小异常增长 | intermediate |
| OB-024 | OB | 磁盘使用率超过阈值 | intermediate |
| OB-051 | OB | 备份目标路径剩余空间不足 | intermediate |
| OB-050 | OB | 备份进程退出码非0 | surface |

### 因果边

- **C3-RC-06** → **OB-034**: 由于备库硬件性能不足或网络带宽瓶颈，导致备库回放WAL日志的速度远慢于主库产生WAL的速度，sent_lsn与replay_lsn的差距持续拉大。
- **OB-034** → **OB-025**: GaussDB主库需要保留所有尚未被备库应用（replay）的WAL日志，以保证主备数据一致性。复制延迟越严重，主库需要保留的WAL日志文件就越多，导致pg_xlog（或pg_wal）目录占用空间持续异常增长。
- **OB-025** → **OB-024**: WAL目录位于数据盘上，其空间的无限制增长最终导致整个数据盘的使用率超过预设的告警阈值（如85%）。
- **OB-024** → **OB-051**: 当数据盘空间不足时，备份进程（如gs_basebackup）在创建备份文件时，会因为目标路径（即数据盘上的临时工作目录）剩余空间不足而无法写入完整的备份数据。
- **OB-051** → **OB-050**: 备份进程在写入过程中检测到磁盘空间不足的错误（如ENOSPC），会立即终止并返回一个非零的退出码，表示备份任务失败。

## 误导假设

### 假设 1: C3-RC-01 — 归档进程长期阻塞致WAL无法释放

- 支持该假设的 OB: OB-025, OB-024
- 排除证据: DBA检查了归档配置和日志。首先，通过`gsql -c "SELECT name, setting FROM pg_settings WHERE name LIKE 'archive%';"`确认archive_mode为on且archive_command配置正确。其次，查询`pg_catalog.pg_stat_archiver`视图，发现`last_archived_time`与当前时间接近，`failed_count`为0，`last_failed_time`为空，表明归档进程运行正常，WAL日志已成功归档。最后，检查`pg_xlog`目录，发现大量状态为`ready`的WAL文件，这些是已归档但未被删除的文件，进一步证明阻塞点在于备库复制延迟（`pg_stat_replication`中`replay_lag`巨大），而非归档失败。

## 诊断过程

### 告警触发 [T+0m]

凌晨定时备份任务失败告警。监控系统显示备份脚本返回退出码1，备份日志中提示“No space left on device”。

**观察到的现象**: OB-050

### 排查过程 [T+5m]

DBA登录主库节点，首先检查磁盘空间和数据库状态。

**观察到的现象**: OB-024, OB-025, OB-034

**执行的命令**:

```sql
df -h /data
```

```sql
du -sh /data/gaussdb/data/pg_xlog
```

```sql
gsql -c "SELECT slot_name, active, pg_wal_lsn_diff(pg_current_wal_lsn(), restart_lsn) AS replication_lag_bytes FROM pg_replication_slots;"
```

```sql
gsql -c "SELECT pid, application_name, client_addr, state, sent_lsn, write_lsn, flush_lsn, replay_lsn, pg_wal_lsn_diff(sent_lsn, replay_lsn) AS replay_lag_bytes FROM pg_stat_replication;"
```

**关键发现**: 1. 数据盘`/data`使用率达到98%。2. `pg_xlog`目录占用超过300GB，远超正常范围。3. `pg_stat_replication`显示备库的`replay_lsn`严重落后于`sent_lsn`，延迟超过200GB。备库状态为`streaming`，但复制延迟极高。

**考虑的假设**: C3-RC-01, C3-RC-06
**排除的假设**: C3-RC-01 (证据见red_herrings部分)

### 根因确认 [T+20m]

排除归档问题后，深入调查备库延迟原因。登录备库检查性能。

**确认根因**: C3-RC-06
**证据**: 在备库执行`top`和`iostat`命令，发现备库数据磁盘的`util`持续在100%，`await`高达数百毫秒。进一步检查发现备库的磁盘是性能较低的SATA盘，而主库是高性能SSD。近期业务有一个大批量历史数据更新作业，产生了海量WAL日志。备库低性能磁盘无法跟上主库WAL的产生速率，导致回放严重延迟。主库因`wal_keep_segments`和复制槽机制，必须保留所有未应用的WAL，最终撑满磁盘。

### 修复措施

临时清理空间并解决复制延迟，长期优化备库存储。

**修复操作**:

- 1. 紧急措施：在业务低峰期，于主库执行`SELECT pg_switch_wal();`并手动清理部分已归档的旧WAL文件（在确认备库不再需要后），暂时释放磁盘空间。
- 2. 加速追平：临时调大备库的`wal_receiver_timeout`和`max_standby_streaming_delay`，并暂停备库上的非关键读查询，全力追延迟。
- 3. 根本解决：规划将备库数据盘升级为与主库同级别的SSD，并评估调整`wal_keep_segments`参数。
- 4. 监控加固：增加对`pg_stat_replication.replay_lag`和`pg_xlog`目录大小的专项监控告警。
