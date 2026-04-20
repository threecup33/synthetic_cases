# 因日志文件无限增长导致磁盘满，进而引发归档失败和物理备份任务中断

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `C3-RC-05_EP-BKP_L2` |
| 生成模式 | direct |
| 根因 | C3-RC-05 — 日志文件无限增长 |
| 表象入口 | OB-050 — 备份进程退出码非0 |
| 入口组 | EP-BKP |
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
  - `log_directory` = `pg_log`
  - `archive_mode` = `on`
  - `archive_command` = `cp %p /archive/%f`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| C3-RC-05 | RC | 日志文件无限增长 | root_cause |
| OB-024 | OB | 磁盘使用率超过阈值 | intermediate |
| OB-037 | OB | 归档命令执行失败 | intermediate |
| OB-050 | OB | 备份进程退出码非0 | surface |

### 因果边

- **C3-RC-05** → **OB-024**: 由于日志文件（pg_log）无限增长，持续占用磁盘空间，导致数据库所在分区的磁盘使用率快速上升并超过告警阈值。
- **OB-024** → **OB-037**: 磁盘使用率超过阈值后，磁盘空间不足，导致数据库归档进程（archiver）尝试将WAL日志移动到归档目录时，因目标目录空间不足而执行失败。
- **OB-037** → **OB-050**: 归档命令持续失败，导致WAL日志无法被正常归档和清理。当使用gs_basebackup进行物理备份时，备份进程需要读取所有未归档的WAL日志以确保备份一致性，但磁盘空间不足导致备份进程无法完成关键文件写入，最终以非0退出码失败。

## 诊断过程

### 告警触发 [T+0m]

DBA收到备份系统告警，显示当日凌晨的例行物理备份任务失败。备份日志显示gs_basebackup命令执行失败，退出码为1，提示"could not write to output file"。

**观察到的现象**: OB-050

### 排查过程 [T+15m]

登录主数据库节点，首先检查备份命令的详细错误。然后检查数据库和系统状态，以确定备份失败的根本原因。

**观察到的现象**: OB-024, OB-037

**执行的命令**:

```sql
tail -100 /var/log/backup/gs_basebackup.log
```

```sql
df -h /data
```

```sql
gsql -p 26000 -d postgres -c "SELECT * FROM pg_stat_archiver;"
```

```sql
du -sh /data/gaussdb/data/pg_log/
```

```sql
find /data/gaussdb/data/pg_log/ -name "*.log" -mtime -1 | wc -l
```

**关键发现**: 1. 备份日志显示错误信息："could not write to output file: No space left on device"。2. 数据库数据目录所在分区(/data)使用率达到99%。3. pg_stat_archiver视图显示last_failed_time为最近时间，last_failed_wal和last_failed_reason字段显示归档命令因"No space left on device"而失败。4. pg_log目录大小异常，达到120GB，且最近一天产生了大量日志文件。

**考虑的假设**: C3-RC-01, C3-RC-03, C3-RC-05
**排除的假设**: C3-RC-01：检查pg_stat_archiver，发现归档进程状态为活跃，但命令执行失败，并非进程阻塞。, C3-RC-03：检查表空间使用情况（SELECT spcname, pg_tablespace_size(oid) FROM pg_tablespace;），未发现单个表或索引异常膨胀占用大量空间。

### 根因确认 [T+45m]

深入分析pg_log目录内容，确认日志文件无限增长是导致磁盘空间耗尽的首要原因。

**确认根因**: C3-RC-05
**证据**: 1. 执行命令 `ls -lh /data/gaussdb/data/pg_log/ | head -20` 发现大量以‘postgresql-’开头的日志文件，单个文件大小多为10MB（默认切割大小）。2. 检查postgresql.conf配置，发现log_filename设置为‘postgresql-%Y-%m-%d_%H%M%S.log’，但log_rotation_age和log_rotation_size参数被注释（使用默认值），且log_truncate_on_rotation为off。这意味着日志文件会按时间戳无限生成新文件，而不会覆盖旧文件。3. 结合归档失败和备份失败均源于磁盘空间不足，确认根因为日志文件无限增长策略配置不当。

### 修复措施

清理历史日志释放空间，并修改日志配置策略，防止问题复发。

**修复操作**:

- 1. 临时清理：将超过30天的历史日志文件移动到其他存储或删除（例如：find /data/gaussdb/data/pg_log/ -name "*.log" -mtime +30 -delete）。
- 2. 修改配置：编辑postgresql.conf，设置 log_rotation_age = '1d' 和 log_truncate_on_rotation = on，使日志按天轮转并覆盖。
- 3. 重载配置：gs_ctl reload -D /data/gaussdb/data/。
- 4. 验证：手动触发归档命令，确认成功；重新执行gs_basebackup备份任务，确认成功完成。
