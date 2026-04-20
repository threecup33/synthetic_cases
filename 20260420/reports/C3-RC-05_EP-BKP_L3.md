# 因日志文件无限增长导致磁盘满，进而引发备份失败

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `C3-RC-05_EP-BKP_L3` |
| 生成模式 | direct |
| 根因 | C3-RC-05 — 日志文件无限增长 |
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
- 数据库版本: openGauss 5.0.0
- 关键配置:
  - `log_directory` = `/gaussdb/data/pg_log`
  - `log_filename` = `postgresql-%Y-%m-%d_%H%M%S.log`
  - `log_rotation_age` = `0`
  - `log_rotation_size` = `0`
  - `logging_collector` = `on`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| C3-RC-05 | RC | 日志文件无限增长 | root_cause |
| OB-025 | OB | WAL目录大小异常增长 | intermediate |
| OB-024 | OB | 磁盘使用率超过阈值 | intermediate |
| OB-051 | OB | 备份目标路径剩余空间不足 | intermediate |
| OB-037 | OB | 归档命令执行失败 | intermediate |
| OB-050 | OB | 备份进程退出码非0 | surface |

### 因果边

- **C3-RC-05** → **OB-025**: 由于日志文件无限增长，WAL日志文件（pg_xlog/pg_wal）持续生成且未被清理，导致WAL目录占用空间持续增加。
- **OB-025** → **OB-024**: WAL目录的异常增长直接消耗了数据库所在分区的磁盘空间，导致磁盘整体使用率快速上升并超过预设的告警阈值（如90%）。
- **OB-024** → **OB-051**: 磁盘使用率过高，导致用于存放备份文件的挂载点（与数据库数据盘可能为同一物理磁盘或共享存储池）剩余空间不足，无法满足备份所需空间。
- **OB-051** → **OB-050**: gs_basebackup备份进程在尝试写入备份文件时，因目标路径磁盘空间不足而失败，进程以非0退出码退出。
- **OB-024** → **OB-037**: 磁盘空间不足导致归档进程（archive_command）在执行时，无法将WAL日志成功写入到归档存储（如NFS），命令执行失败。

## 误导假设

### 假设 1: C3-RC-01 — 归档进程长期阻塞致WAL无法释放

- 支持该假设的 OB: OB-037
- 排除证据: 通过检查归档日志（`tail -f pg_log/postgresql-*.log`）和归档命令状态，发现归档命令失败的直接原因是`No space left on device`错误，而非进程阻塞。进一步查询`pg_stat_archiver`视图，`last_failed_time`与当前时间接近，`failed_count`持续增加，但`last_archived_time`并非很久远，说明归档进程仍在尝试但失败，并非长期挂起阻塞。同时，检查`pg_xlog`目录下的WAL文件，发现大量状态为`ready`的归档文件，其生成时间跨度很大，表明是空间不足导致累积，而非单一进程阻塞。

## 诊断过程

### 告警触发 [T+0m]

夜间定时备份任务告警，提示备份失败。DBA收到通知后，查看备份脚本日志，发现gs_basebackup命令执行失败，返回码为1。

**观察到的现象**: OB-050

### 排查过程 [T+5m]

DBA首先登录主节点，检查备份进程的详细错误信息。然后检查数据库状态和磁盘空间。

**观察到的现象**: OB-051, OB-024, OB-025

**执行的命令**:

```sql
tail -100 /var/log/backup/backup.log
```

```sql
gsql -p 26000 -d postgres -c "SELECT pid, state, query FROM pg_stat_activity WHERE application_name LIKE '%gs_basebackup%';"
```

```sql
df -h /gaussdb
```

```sql
du -sh /gaussdb/data/pg_xlog /gaussdb/data/pg_log
```

**关键发现**: 备份日志显示错误信息：`could not write to file \"/backup/gs_basebackup_20241111.tar.gz\": No space left on device`。数据库活动查询中未发现备份进程。磁盘`/gaussdb`使用率已达98%。`/gaussdb/data/pg_log`目录异常巨大，占用超过200GB，且内部有大量历史日志文件。`/gaussdb/data/pg_xlog`目录大小正常。

**考虑的假设**: C3-RC-01, C3-RC-05
**排除的假设**: C3-RC-01 (归档进程长期阻塞致WAL无法释放) - 通过检查归档状态和日志，确认归档失败是结果而非原因，根因是空间不足。

### 根因确认 [T+25m]

DBA深入分析日志目录异常增长的原因。检查数据库日志相关配置，并与系统实际日志文件进行比对。

**确认根因**: C3-RC-05
**证据**: 执行命令 `gsql -p 26000 -d postgres -c 'SHOW log_filename; SHOW log_rotation_age; SHOW log_rotation_size;'`。结果显示配置为：`log_filename = 'postgresql-%Y-%m-%d_%H%M%S.log'`，`log_rotation_age = 0`，`log_rotation_size = 0`。配置表明日志文件按日期时间命名，但未设置基于时间(`log_rotation_age=0`)或大小(`log_rotation_size=0`)的滚动策略。这意味着每天会产生大量独立的日志文件（每小时/每分钟都可能产生新文件），且旧文件永远不会被自动清理。`ls -lh /gaussdb/data/pg_log` 显示存在成千上万个以日期时间命名的日志文件，时间跨度长达数月，与配置相符。磁盘空间正是被这些无限累积的日志文件耗尽。

### 修复措施

清理历史日志释放空间，并修正日志配置以防止问题复发。

**修复操作**:

- 1. 临时清理：使用 `find /gaussdb/data/pg_log -name "postgresql-*.log" -mtime +30 -delete` 删除30天前的历史日志文件，释放磁盘空间。
- 2. 验证备份：磁盘空间释放后，手动执行 `gs_basebackup -D /backup/test -h 127.0.0.1 -p 26000` 验证备份功能恢复。
- 3. 修改配置：通过 `gs_guc reload -Z datanode -N all -I all -c "log_rotation_age=1d" -c "log_rotation_size=100MB"` 重新加载配置，启用日志滚动和清理。
- 4. 设置日志清理任务：在操作系统中添加cron任务，定期清理超过保留期限（如30天）的数据库日志文件。
