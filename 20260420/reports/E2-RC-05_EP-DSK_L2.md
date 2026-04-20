# 归档失败致WAL堆积触发磁盘空间告警

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `E2-RC-05_EP-DSK_L2` |
| 生成模式 | direct |
| 根因 | E2-RC-05 — WAL归档失败致备份不完整 |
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
  - `archive_mode` = `on`
  - `archive_command` = `cp %p /nfs/archive/%f`
  - `wal_keep_segments` = `1024`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| E2-RC-05 | RC | WAL归档失败致备份不完整 | root_cause |
| OB-037 | OB | 归档命令执行失败 | intermediate |
| OB-025 | OB | WAL目录大小异常增长 | intermediate |
| OB-024 | OB | 磁盘使用率超过阈值 | surface |

### 因果边

- **E2-RC-05** → **OB-037**: 由于归档脚本中配置的远程NFS挂载点因网络问题变为只读，导致归档进程（archiver）执行归档命令（archive_command）时持续失败，无法将已写满的WAL段文件（.xlog）移动到归档目录。
- **OB-037** → **OB-025**: 归档命令持续失败，导致pg_xlog（或pg_wal）目录下的WAL文件无法被清理。数据库继续产生新的WAL日志，但旧的WAL文件因未归档而不能被回收，造成pg_xlog目录占用空间持续快速增长。
- **OB-025** → **OB-024**: pg_xlog目录位于数据库主数据盘上。该目录的异常增长直接消耗了数据盘的大量可用空间，最终导致整个数据分区的磁盘使用率超过告警阈值（如90%）。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发磁盘使用率告警，显示主库（Primary）节点的数据盘使用率已达到95%，超过90%的告警阈值。告警信息提示主要增长来自数据库数据目录。

**观察到的现象**: OB-024

### 排查过程 [T+10m]

DBA登录主库节点，首先检查磁盘空间占用详情，发现pg_xlog目录异常巨大。随后检查数据库状态和日志，确认归档进程状态异常。

**观察到的现象**: OB-025, OB-037

**执行的命令**:

```sql
df -h /data/gaussdb/data
```

```sql
du -sh /data/gaussdb/data/pg_xlog
```

```sql
gsql -p 26000 -d postgres -c "SELECT * FROM pg_stat_archiver;"
```

```sql
tail -100 /data/gaussdb/data/pg_log/postgresql-*.log | grep -E 'archive|ERROR'
```

**关键发现**: 1. `df`命令显示/data分区使用率95%。2. `du`命令显示pg_xlog目录占用超过200GB，远超正常范围。3. `pg_stat_archiver`视图显示last_failed_time为当前时间，last_failed_wal文件存在，且failed_count持续增加，表明归档持续失败。4. 数据库日志中频繁出现“archive command failed with exit code 1”、“could not archive file”等错误，错误原因为“Read-only file system”。

**考虑的假设**: C3-RC-03, C3-RC-05, E2-RC-05
**排除的假设**: C3-RC-03（表/索引膨胀）：检查`pg_database_size`和主要业务表大小，未发现异常增长，排除。, C3-RC-05（日志文件无限增长）：检查pg_log目录大小正常，且日志轮转配置正确，排除。

### 根因确认 [T+25m]

根据归档失败的错误信息，进一步排查归档目标存储。

**确认根因**: E2-RC-05
**证据**: 手动执行归档命令 `cp /data/gaussdb/data/pg_xlog/0000000100000001000000AA /nfs/archive/` 同样失败，报错“Read-only file system”。检查NFS挂载点 `/nfs/archive`，使用 `mount | grep nfs` 和 `touch /nfs/archive/test` 确认该NFS文件系统因后端存储网络问题被挂载为只读状态，导致数据库归档进程无法写入，WAL日志无法归档和清理。

### 修复措施

修复归档存储问题，并清理积压的WAL日志以释放空间。

**修复操作**:

- 联系存储/网络团队修复NFS存储的读写状态。
- NFS恢复后，手动执行归档命令测试成功：`cp /data/gaussdb/data/pg_xlog/0000000100000001000000AA /nfs/archive/`。
- 在gsql中执行检查点，触发WAL日志回收：`CHECKPOINT;`。
- 观察pg_stat_archiver视图，确认last_archived_wal和last_archived_time开始更新，failed_count不再增加。
- 监控磁盘空间，确认pg_xlog目录大小逐渐下降，磁盘使用率恢复正常。
- 考虑在archive_command中增加更完善的错误处理和超时机制。
