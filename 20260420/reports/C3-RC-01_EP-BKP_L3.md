# 归档失败引发磁盘空间耗尽导致备份任务失败

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `C3-RC-01_EP-BKP_L3` |
| 生成模式 | direct |
| 根因 | C3-RC-01 — 归档进程长期阻塞致WAL无法释放 |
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
  - `archive_mode` = `on`
  - `archive_command` = `cp %p /backup/wal_archive/%f`
  - `wal_keep_segments` = `64`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| C3-RC-01 | RC | 归档进程长期阻塞致WAL无法释放 | root_cause |
| OB-037 | OB | 归档命令执行失败 | intermediate |
| OB-025 | OB | WAL目录大小异常增长 | intermediate |
| OB-024 | OB | 磁盘使用率超过阈值 | intermediate |
| OB-051 | OB | 备份目标路径剩余空间不足 | intermediate |
| OB-050 | OB | 备份进程退出码非0 | surface |

### 因果边

- **C3-RC-01** → **OB-037**: 归档脚本因网络或权限问题执行失败，导致归档进程（archiver）持续处于等待或重试状态，无法将已写满的WAL文件（segment）移动到归档目录，从而阻塞了WAL的清理流程。
- **OB-037** → **OB-025**: 由于归档进程阻塞，旧的WAL文件无法被及时归档和删除。随着数据库持续产生新WAL日志，pg_xlog（或pg_wal）目录下的文件数量不断累积，导致该目录占用空间持续异常增长。
- **OB-025** → **OB-024**: WAL目录的异常增长直接消耗了数据库所在数据盘的空间。由于WAL是数据库运行的关键组件，其目录通常位于数据盘，其空间占用最终导致整个数据盘的使用率超过告警阈值（如90%）。
- **OB-024** → **OB-051**: 当数据盘空间不足时，数据库实例本身可能仍在运行，但任何需要额外磁盘空间的操作都会失败。备份工具（如gs_basebackup）在创建备份文件时，需要目标路径有足够的空间。由于数据盘已满，备份目标路径（通常也在同一存储上或共享存储池）的剩余空间检查失败。
- **OB-051** → **OB-050**: 备份进程（如gs_basebackup）在检测到目标路径空间不足后，无法继续写入备份数据，会抛出错误并立即退出，返回一个非0的退出码，标志着备份任务失败。

## 误导假设

### 假设 1: C3-RC-02 — 大量临时文件未清理

- 支持该假设的 OB: OB-024, OB-026
- 排除证据: DBA通过gsql连接到数据库，查询 `SELECT datname, temp_files, temp_bytes FROM pg_stat_database WHERE datname = 'myappdb';` 发现temp_files数量和temp_bytes总量在过去24小时内保持稳定，且数值不高。同时，检查操作系统临时目录 `find /opt/gaussdb/data/base/pgsql_tmp -type f -mtime +1 | wc -l` 发现旧文件数量很少。磁盘空间的主要占用者是 `pg_xlog` 目录，而非临时文件目录，因此排除了临时文件堆积导致磁盘满的假设。

## 诊断过程

### 告警触发 [T+0m]

夜间定时备份任务失败告警。运维平台显示，针对主库的物理全量备份任务执行失败，错误信息提示进程异常退出。

**观察到的现象**: OB-050

### 排查过程 [T+5m]

登录备份任务执行节点，检查备份日志。发现gs_basebackup命令在开始阶段就报错退出，退出码为1。错误信息为 'could not write to file "base.tar.gz": No space left on device'。

**观察到的现象**: OB-051, OB-024

**执行的命令**:

```sql
tail -100 /var/log/backup/gs_basebackup_$(date +%Y%m%d).log
```

```sql
echo $?
```

**关键发现**: 备份日志明确提示目标路径磁盘空间不足。检查备份目标目录 `/backup/full/` 所在分区的使用率，发现已超过95%。

**考虑的假设**: C3-RC-02, C3-RC-04, C3-RC-01
**排除的假设**: C3-RC-02：通过检查数据库临时文件统计和系统临时目录，排除了临时文件堆积的可能性。

### 根因确认 [T+25m]

进一步排查磁盘空间的具体占用者。发现数据库数据目录 `/opt/gaussdb/data/dn1/` 下的 `pg_xlog` 目录异常巨大，占用了超过80%的数据盘空间。检查WAL归档状态和数据库日志。

**执行的命令**:

```sql
du -sh /opt/gaussdb/data/dn1/pg_xlog
```

```sql
gsql -d postgres -c "SELECT * FROM pg_stat_archiver;"
```

```sql
tail -50 /opt/gaussdb/data/dn1/pg_log/postgresql-$(date +%Y-%m-%d).log
```

**确认根因**: C3-RC-01
**证据**: 1. `pg_stat_archiver` 视图显示 `last_failed_time` 为24小时前的时间戳，且 `last_failed_wal` 之后没有成功的 `last_archived_wal`，`failed_count` 数值很高。这表明归档命令已长时间失败。2. 数据库日志中持续出现 `ARCHIVE: failed to archive file "...": child process exited with exit code 1` 的错误。3. 检查归档命令配置 `archive_command = 'cp %p /backup/wal_archive/%f'`，发现目标挂载点 `/backup/wal_archive` 因网络存储故障已不可写，导致cp命令持续失败。归档进程阻塞，WAL无法清理。

### 修复措施

修复归档存储，清理空间，恢复备份。

**修复操作**:

- 1. 紧急修复网络存储，恢复 `/backup/wal_archive` 目录的可写性。
- 2. 手动执行归档命令测试：`cp $(ls -t /opt/gaussdb/data/dn1/pg_xlog/000* | head -1) /backup/wal_archive/test && echo ok`。
- 3. 观察数据库日志，确认归档进程开始正常工作，旧的WAL文件被逐步归档和清理。
- 4. 清理部分已归档的WAL文件以立即释放空间：`pg_archivecleanup /opt/gaussdb/data/dn1/pg_xlog <oldest_needed_wal_file>`。
- 5. 磁盘空间释放后，重新手动触发备份任务并成功完成。
- 6. 长期措施：为归档命令增加超时和失败重试机制，并监控归档目录的可用性。
