# 备份目录空间满导致物理备份任务失败

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `C3-RC-04_EP-BKP_L1` |
| 生成模式 | direct |
| 根因 | C3-RC-04 — 备份文件未定期清理 |
| 表象入口 | OB-050 — 备份进程退出码非0 |
| 入口组 | EP-BKP |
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
  - `archive_command` = `cp %p /data/archive/%f`
  - `backup_directory` = `/data/backup`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| C3-RC-04 | RC | 备份文件未定期清理 | root_cause |
| OB-024 | OB | 磁盘使用率超过阈值 | intermediate |
| OB-050 | OB | 备份进程退出码非0 | surface |

### 因果边

- **C3-RC-04** → **OB-024**: 备份策略配置了每日全量备份，但未配置备份文件清理策略。历史备份文件（包括 gs_basebackup 生成的 base.tar 和 pg_xlog.tar）在备份目录中持续累积，占用了大量磁盘空间，导致备份目标路径所在磁盘的使用率超过95%。
- **OB-024** → **OB-050**: 当执行 gs_basebackup 进行物理备份时，进程需要足够的磁盘空间来写入新的备份文件。由于目标磁盘空间已满，备份进程无法创建新文件或写入数据，导致备份操作失败，进程以非零退出码（如 28，对应 ENOSPC 错误）退出。

## 诊断过程

### 告警触发 [T+0m]

DBA 收到监控告警，显示凌晨的例行物理备份任务失败。备份脚本日志显示 gs_basebackup 命令执行失败，返回非零退出码。

**观察到的现象**: OB-050

### 排查过程 [T+5m]

登录到主数据库节点，首先检查备份进程的详细错误日志。然后检查备份目标路径的磁盘空间情况。

**观察到的现象**: OB-024

**执行的命令**:

```sql
tail -n 50 /var/log/gaussdb/gs_basebackup_$(date +%Y%m%d).log
```

```sql
df -h /data
```

```sql
du -sh /data/backup/* | sort -rh | head -20
```

**关键发现**: 1. gs_basebackup 日志最后一行显示错误：'could not write to file "/data/backup/base.tar": No space left on device'。2. `df -h` 显示 `/data` 挂载点使用率已达 99%。3. `du` 命令显示 `/data/backup` 目录下存在大量历史备份文件，最早的可以追溯到三个月前，总大小接近磁盘容量。

**考虑的假设**: C3-RC-04, C3-RC-01, C3-RC-03
**排除的假设**: C3-RC-01：检查 `pg_stat_archiver` 视图，`last_failed_time` 为 NULL，归档正常，WAL 日志未积压。, C3-RC-03：检查 `pg_database_size` 和 `dbe_perf.stat_user_tables`，数据库和主要业务表大小近期稳定，未出现异常膨胀。

### 根因确认 [T+15m]

确认根因为备份文件未定期清理，导致磁盘空间耗尽。

**确认根因**: C3-RC-04
**证据**: 1. 备份脚本和 crontab 配置中只有 `gs_basebackup -D /data/backup/$(date +%Y%m%d)` 命令，没有配套的 `find /data/backup -mtime +7 -type d -exec rm -rf {} \;` 或类似的清理命令。2. `/data/backup` 目录下存在超过 90 个以日期命名的备份子目录，远超保留策略（通常为7-30天）。3. 清理部分旧备份文件后，备份任务立即成功执行。

### 修复措施

清理磁盘空间并完善备份清理策略。

**修复操作**:

- 1. 手动清理 `/data/backup` 目录下超过 30 天的历史备份目录，释放磁盘空间。
- 2. 修改备份脚本，在备份开始前增加磁盘空间检查逻辑，并在备份成功后自动清理超过保留期限（例如30天）的旧备份。
- 3. 在监控系统中为备份目录的磁盘使用率增加告警阈值（如85%）。
