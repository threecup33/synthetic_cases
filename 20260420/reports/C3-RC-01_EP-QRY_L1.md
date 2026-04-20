# 归档进程阻塞致WAL目录满，引发数据库查询性能严重劣化

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `C3-RC-01_EP-QRY_L1` |
| 生成模式 | direct |
| 根因 | C3-RC-01 — 归档进程长期阻塞致WAL无法释放 |
| 表象入口 | OB-004 — 查询响应时间异常升高 |
| 入口组 | EP-QRY |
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
  - `archive_mode` = `on`
  - `archive_command` = `cp %p /mnt/archive/%f`
  - `wal_keep_segments` = `0`
  - `max_size_for_xlog_prune` = `0`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| C3-RC-01 | RC | 归档进程长期阻塞致WAL无法释放 | root_cause |
| OB-025 | OB | WAL目录大小异常增长 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | surface |

### 因果边

- **C3-RC-01** → **OB-025**: 归档进程因目标存储空间不足或网络问题而长期阻塞，无法成功将已切换的WAL段文件归档并删除，导致pg_xlog（或pg_wal）目录下WAL文件持续堆积，目录大小异常增长。
- **OB-025** → **OB-004**: WAL目录空间耗尽导致数据库无法写入新的WAL日志，所有需要生成WAL的DML操作（如INSERT、UPDATE、DELETE）均被阻塞，等待WAL写入完成。这些阻塞操作进一步导致后续依赖这些数据或锁的查询（即使是SELECT）响应时间异常升高，甚至超时。

## 诊断过程

### 告警触发 [T+0m]

上午10:15，监控系统告警显示核心业务数据库的查询平均响应时间（P95）从正常的50ms飙升至5秒以上，应用侧出现大量超时告警和用户投诉。通过gsql连接数据库执行简单查询也感觉明显卡顿。

**观察到的现象**: OB-004

### 排查过程 [T+5m]

首先检查数据库活动会话和锁等待情况，未发现大量锁争用。检查系统资源，发现数据库所在数据盘使用率已超过95%。进一步定位到是WAL目录占用空间异常。

**观察到的现象**: OB-024, OB-025

**执行的命令**:

```sql
gsql -d postgres -c "SELECT count(*), state FROM pg_stat_activity GROUP BY state;"
```

```sql
gsql -d postgres -c "SELECT locktype, relation::regclass, mode, granted FROM pg_locks WHERE NOT granted;"
```

```sql
df -h /data/gaussdb/data
```

```sql
du -sh /data/gaussdb/data/pg_xlog
```

```sql
gsql -d postgres -c "SELECT * FROM dbe_perf.checkpoint;"
```

```sql
gsql -d postgres -c "SELECT pg_current_xlog_location(), pg_xlogfile_name(pg_current_xlog_location()), pg_xlog_location_diff(pg_current_xlog_location(), pg_stat_get_wal_receiver_replay_location()) AS replication_lag;"
```

**关键发现**: 1. 活动会话数正常，无大量锁等待。2. 数据盘使用率96%。3. pg_xlog目录大小达到200GB，远超正常范围（通常几十GB）。4. 检查点正常，但WAL文件数量极多。5. 主备复制延迟很小。

**考虑的假设**: C3-RC-03, C3-RC-06
**排除的假设**: C3-RC-03：表/索引膨胀通常导致表空间文件（如`pg_tblspc`下）或数据库目录（`base`）增长，而非WAL目录。检查`pg_database_size`和表大小未发现异常突增。, C3-RC-06：主备复制延迟会导致主库保留WAL，但查询显示复制延迟很小，且`wal_keep_segments`配置为0，因此不是主要原因。

### 根因确认 [T+20m]

聚焦WAL目录异常增长的原因。检查归档状态和日志，发现归档命令长期执行失败。

**确认根因**: C3-RC-01
**证据**: 1. 执行 `gsql -d postgres -c "SELECT * FROM pg_stat_archiver;"` 发现 `last_failed_time` 为2天前的时间，`last_failed_wal` 之后没有成功的 `last_archived_wal`，且 `failed_count` 数值巨大。这表明归档进程已阻塞很久。2. 检查操作系统日志 `/var/log/messages` 和数据库日志 `pg_log/postgresql-*.log`，发现大量 `archive command failed with exit code 1` 错误，原因为归档目标路径 `/mnt/archive` 对应的NFS存储已满。3. 由于归档失败，且 `wal_keep_segments` 和 `max_size_for_xlog_prune` 均为0（依赖归档清理），导致旧的WAL文件无法被删除，持续堆积直至占满磁盘。

### 修复措施

清理归档目标存储空间，恢复归档进程，手动清理部分WAL文件（需谨慎），并设置监控告警。

**修复操作**:

- 联系存储管理员，清理NFS归档目录 `/mnt/archive` 下的过期备份文件，释放空间。
- 确认空间释放后，归档进程自动恢复。观察 `pg_stat_archiver` 视图，`last_archived_wal` 开始推进，`failed_count` 停止增长。
- 在业务低峰期，使用 `gs_ctl` 检查点并尝试清理WAL：`gs_ctl checkpoint -D /data/gaussdb/data`，观察WAL文件是否被清理。由于空间已满，此操作可能仍需等待归档。
- 紧急情况下，若业务允许，可临时修改 `wal_keep_segments` 为一个较小非零值并重启，或使用 `pg_xlogfile_name` 和 `pg_archivecleanup` 工具（需极度谨慎，确保文件已归档）手动清理最旧的WAL文件以立即释放空间。
- 修复后，监控显示WAL目录大小开始下降，磁盘使用率回落，查询响应时间恢复正常。
- 长期措施：加强归档目标存储空间的监控告警；考虑设置归档命令的超时和重试机制；定期检查 `pg_stat_archiver` 状态。
