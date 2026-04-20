# 归档脚本挂载点失效导致WAL堆积与主备延迟

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `E1-RC-04_EP-REP_L3` |
| 生成模式 | direct |
| 根因 | E1-RC-04 — 归档命令长期失败 |
| 表象入口 | OB-034 — 主备复制延迟持续升高 |
| 入口组 | EP-REP |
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
  - `archive_mode` = `on`
  - `archive_command` = `'scp %p /mnt/archive_nfs/%f'`
  - `wal_keep_segments` = `1024`
  - `max_size_for_xlog_prune` = `0`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| E1-RC-04 | RC | 归档命令长期失败 | root_cause |
| OB-037 | OB | 归档命令执行失败 | intermediate |
| OB-025 | OB | WAL目录大小异常增长 | intermediate |
| OB-024 | OB | 磁盘使用率超过阈值 | intermediate |
| OB-005 | OB | 语句长时间running无进展 | intermediate |
| OB-034 | OB | 主备复制延迟持续升高 | surface |

### 因果边

- **E1-RC-04** → **OB-037**: 由于归档脚本中使用的远程存储挂载点失效，导致主库的归档进程（archiver）反复尝试执行归档命令均告失败，pg_stat_archiver视图显示last_failed_time持续更新。
- **OB-037** → **OB-025**: 归档命令持续失败，导致已写满的WAL日志文件（.xlog/.wal）无法被及时清理，pg_xlog/pg_wal目录下的文件数量持续累积，目录大小不断增长。
- **OB-025** → **OB-024**: WAL日志文件在pg_xlog/pg_wal目录下大量堆积，占用了大量磁盘空间，导致数据库所在分区的磁盘使用率迅速攀升并超过告警阈值（如90%）。
- **OB-024** → **OB-005**: 磁盘空间严重不足，影响了数据库的正常I/O操作。当需要写入新的WAL日志或数据文件时，由于磁盘空间紧张，I/O操作可能被阻塞或延迟，导致正在执行的DML语句长时间处于running状态而无进展。
- **OB-005** → **OB-034**: 主库上大量DML语句因I/O问题而执行缓慢，导致WAL日志的生成和发送速度变慢。同时，备库的WAL接收和回放进程虽然正常，但由于主库的WAL发送进程（WAL sender）因主库I/O压力而效率低下，最终表现为备库的replay_lsn持续落后于主库的sent_lsn，复制延迟持续升高。

## 误导假设

### 假设 1: E1-RC-01 — 网络带宽不足致同步延迟

- 支持该假设的 OB: OB-034
- 排除证据: DBA使用`gsql -d postgres -c "SELECT pid, application_name, client_addr, sent_lsn, write_lsn, flush_lsn, replay_lsn, sync_state FROM pg_stat_replication;"`检查主备链路，发现备库连接状态正常（sync_state='sync'），且`client_addr`与备库IP一致。随后在备库使用`gsql -d postgres -c "SELECT pg_wal_lsn_diff(pg_current_wal_lsn(), replay_lsn) AS replication_lag_bytes;"`确认延迟字节数巨大。同时，使用`iftop`或`nethogs`监控主备节点间的网络流量，发现网络带宽利用率远未达到上限（例如，千兆网卡利用率不足10%），排除了网络带宽瓶颈导致延迟的可能性。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发告警，显示备库的复制延迟（replication lag）持续升高，已超过30分钟。同时，主库所在服务器的磁盘使用率告警被触发。

**观察到的现象**: OB-034, OB-024

### 排查过程 [T+10m]

DBA首先登录主库，检查主备复制状态和系统资源。初步怀疑是网络问题或备库回放能力不足。

**观察到的现象**: OB-034, OB-024

**执行的命令**:

```sql
gsql -d postgres -c "SELECT pid, application_name, client_addr, sent_lsn, write_lsn, flush_lsn, replay_lsn, sync_state FROM pg_stat_replication;"
```

```sql
gsql -d postgres -c "SELECT pg_wal_lsn_diff(sent_lsn, replay_lsn) AS lag_bytes FROM pg_stat_replication;"
```

```sql
df -h /data/gaussdb/data
```

```sql
iftop -i eth0 -P
```

**关键发现**: 主备连接正常，但延迟字节数达到数十GB。主库`/data/gaussdb/data`分区使用率达95%。网络带宽利用率很低。备库回放进程状态正常。

**考虑的假设**: E1-RC-01, E1-RC-02
**排除的假设**: E1-RC-01：网络带宽充足，流量监控未发现瓶颈。

### 排查过程 [T+25m]

聚焦主库磁盘空间问题。检查WAL日志目录和归档状态。发现大量WAL日志文件堆积。

**观察到的现象**: OB-025, OB-037, OB-005

**执行的命令**:

```sql
du -sh /data/gaussdb/data/pg_xlog
```

```sql
ls -l /data/gaussdb/data/pg_xlog | wc -l
```

```sql
gsql -d postgres -c "SELECT * FROM pg_stat_archiver;"
```

```sql
tail -100 /data/gaussdb/data/pg_log/postgresql-*.log | grep -E '(archive|failed)'
```

**关键发现**: `pg_xlog`目录大小超过200GB，文件数量远超`wal_keep_segments`。`pg_stat_archiver`视图显示`last_failed_time`为当前时间，`failed_count`持续增长。日志中频繁出现`archive command failed with exit code 1`和`could not archive file`错误。尝试手动执行归档命令`scp /data/gaussdb/data/pg_xlog/xxx /mnt/archive_nfs/xxx`也失败，提示`No such file or directory`。检查发现`/mnt/archive_nfs`挂载点丢失。

**考虑的假设**: E1-RC-04

### 根因确认 [T+40m]

确认根因为归档命令因远程存储挂载点失效而长期失败。

**确认根因**: E1-RC-04
**证据**: 1. `pg_stat_archiver`视图显示归档持续失败。2. 系统日志确认归档命令执行失败。3. 手动测试归档命令失败，原因为`/mnt/archive_nfs`目录不存在（NFS挂载丢失）。4. 由于`archive_mode=on`且归档失败，根据openGauss机制，已切换的WAL日志文件无法被删除，导致`pg_xlog`目录堆积，磁盘写满，进而影响主库事务处理与WAL发送，最终导致主备延迟。

### 修复措施

恢复归档功能并清理空间。

**修复操作**:

- 紧急联系存储管理员，恢复NFS服务并重新挂载`/mnt/archive_nfs`。
- 验证归档命令可手动执行成功：`scp /data/gaussdb/data/pg_xlog/xxx /mnt/archive_nfs/xxx`。
- 手动触发一次检查点并等待归档进程自动清理部分旧WAL日志：`gsql -d postgres -c 'CHECKPOINT;'`。
- 监控`pg_stat_archiver`，确认`last_archived_time`开始更新，`failed_count`不再增长。
- 观察`pg_xlog`目录大小和磁盘使用率开始下降。
- 观察主备复制延迟逐渐减少并恢复正常。
- 后续计划：增加归档命令失败告警；考虑使用更健壮的归档方案（如增加重试机制、使用备用归档路径）。
