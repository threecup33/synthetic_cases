# 归档失败引发WAL堆积与备份异常，最终导致数据盘空间告警

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `E2-RC-05_EP-DSK_L3` |
| 生成模式 | direct |
| 根因 | E2-RC-05 — WAL归档失败致备份不完整 |
| 表象入口 | OB-024 — 磁盘使用率超过阈值 |
| 入口组 | EP-DSK |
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
  - `archive_command` = `'cp %p /nfs/archive_gaussdb/%f'`
  - `wal_keep_segments` = `64`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| E2-RC-05 | RC | WAL归档失败致备份不完整 | root_cause |
| OB-037 | OB | 归档命令执行失败 | intermediate |
| OB-025 | OB | WAL目录大小异常增长 | intermediate |
| OB-053 | OB | 备份文件大小异常（过小或为空） | intermediate |
| OB-050 | OB | 备份进程退出码非0 | intermediate |
| OB-024 | OB | 磁盘使用率超过阈值 | surface |

### 因果边

- **E2-RC-05** → **OB-037**: 由于归档命令配置的远程NFS挂载点权限变更，导致归档进程（archiver）执行归档脚本时因权限不足而失败，无法将已切换的WAL日志文件移动到归档目录。
- **OB-037** → **OB-025**: 归档命令持续失败，导致pg_xlog（或pg_wal）目录下已切换的WAL日志文件无法被清理，WAL文件在数据目录下不断累积，占用大量磁盘空间。
- **OB-025** → **OB-053**: 当执行gs_basebackup进行物理全量备份时，备份进程需要读取所有数据文件，并依赖归档位置来获取备份开始后产生的WAL日志以确保备份一致性。由于归档位置不可用，备份进程无法获取必要的WAL日志，导致备份提前终止，生成的备份文件不完整且大小远小于正常值。
- **OB-053** → **OB-050**: 备份进程（gs_basebackup）在尝试从配置的archive_command获取WAL日志失败后，会因无法保证备份的一致性而报错退出，返回非零的退出码。
- **OB-050** → **OB-024**: 备份任务失败后，运维人员通常会重试备份。每次重试的gs_basebackup进程都会在临时目录生成部分数据文件，这些临时文件在进程异常退出后可能未被完全清理。同时，WAL目录（pg_xlog）因归档失败持续膨胀。两者共同作用，导致数据库主节点数据盘使用率快速达到告警阈值。

## 误导假设

### 假设 1: E2-RC-01 — 备份目标路径磁盘空间不足

- 支持该假设的 OB: OB-050, OB-053
- 排除证据: DBA检查了gs_basebackup命令中指定的备份目标路径（/backup/gaussdb/），使用`df -h`命令发现该路径所在磁盘剩余空间超过500GB，远大于数据库预估大小200GB。同时，查看备份日志未发现与‘No space left on device’相关的错误信息，排除了备份目标磁盘满的可能性。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发告警，显示生产环境GaussDB主节点（IP: 10.0.0.1）的根分区磁盘使用率超过90%阈值。

**观察到的现象**: OB-024

### 排查过程 [T+10m]

DBA登录主节点，首先使用`df -h`确认根分区使用率达92%。然后定位大文件目录，发现`/gaussdb/data/pg_xlog`目录异常巨大。同时，收到应用团队反馈，凌晨的定时全量备份任务连续失败。

**观察到的现象**: OB-025, OB-050

**执行的命令**:

```sql
df -h /
```

```sql
du -sh /gaussdb/data/*
```

```sql
tail -20 /gaussdb/data/pg_log/postgresql-*.log
```

**关键发现**: 1. 根分区使用率92%。2. `/gaussdb/data/pg_xlog`目录占用180GB空间。3. 日志中有大量‘archive command failed’错误。4. 凌晨的备份任务日志显示备份进程异常退出。

**考虑的假设**: E2-RC-01, E2-RC-05
**排除的假设**: E2-RC-01 (通过检查备份目标路径磁盘空间充足且无相关错误日志排除)

### 根因确认 [T+30m]

深入检查归档配置和备份日志。手动测试归档命令，并检查备份文件的完整性。

**确认根因**: E2-RC-05
**证据**: 1. 使用gsql连接数据库，执行`SELECT * FROM pg_catalog.pg_stat_archiver;`，发现`last_failed_wal`和`last_failed_time`持续有值，而`last_archived_wal`已停滞。2. 在OS层面手动执行归档命令`cp /gaussdb/data/pg_xlog/0000000100000001000000A1 /nfs/archive_gaussdb/`失败，提示‘Permission denied’。确认是归档目标NFS目录的权限在前一日变更，导致数据库运行用户无写入权限。3. 检查失败的备份文件`/backup/gaussdb/base.tar.gz`，大小仅1GB（正常应为~200GB），使用`gs_tar -tf`查看内容不完整。备份日志明确报错：‘could not get write-ahead log end position from archive: ERROR: could not find WAL file’。

### 修复措施

修复归档目录权限，清理积压WAL，重新执行备份。

**修复操作**:

- 1. 协调存储管理员修复NFS挂载点`/nfs/archive_gaussdb`的权限，确保数据库运行用户有写权限。
- 2. 在数据库主节点执行`gs_ctl archive`手动触发归档，观察pg_xlog目录大小开始下降。
- 3. 为避免WAL目录继续膨胀，临时调整参数`wal_keep_segments`并重启（非必要情况下不建议），并设置更激进的归档重试参数。
- 4. 清理旧的失败备份产生的临时文件。
- 5. 在确认归档恢复正常后，重新执行`gs_basebackup -D /backup/gaussdb/new_full_backup -h 10.0.0.1 -p 15400`进行全量备份，并验证备份文件大小和完整性。
