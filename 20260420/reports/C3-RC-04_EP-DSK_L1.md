# 因备份文件未清理导致数据库主节点磁盘空间告警

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `C3-RC-04_EP-DSK_L1` |
| 生成模式 | direct |
| 根因 | C3-RC-04 — 备份文件未定期清理 |
| 表象入口 | OB-024 — 磁盘使用率超过阈值 |
| 入口组 | EP-DSK |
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
  - `archive_command` = `cp %p /data/backup/wal_archive/%f`
  - `backup_dir` = `/data/backup/full_backup`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| C3-RC-04 | RC | 备份文件未定期清理 | root_cause |
| OB-051 | OB | 备份目标路径剩余空间不足 | intermediate |
| OB-024 | OB | 磁盘使用率超过阈值 | surface |

### 因果边

- **C3-RC-04** → **OB-051**: 备份策略配置了每日全量备份，但未配置备份文件清理策略（如保留天数或数量），导致备份目录下的历史备份文件持续累积，占用了大量磁盘空间，最终使得备份目标路径的剩余空间低于安全阈值。
- **OB-051** → **OB-024**: 备份目标路径位于数据库主DN的数据盘上，该路径剩余空间不足导致整个数据盘的使用率持续攀升，最终触发磁盘使用率超过90%的告警。

## 诊断过程

### 告警触发 [T+0m]

DBA收到监控系统告警，提示数据库主节点（Primary）的 `/data` 分区磁盘使用率超过90%阈值。告警显示使用率在24小时内从75%快速上升至92%。

**观察到的现象**: OB-024

### 排查过程 [T+15m]

DBA登录主节点，首先检查数据库数据目录大小，排除数据表膨胀或WAL日志堆积的可能性。

**观察到的现象**: OB-027

**执行的命令**:

```sql
df -h /data
```

```sql
gsql -d postgres -c "SELECT pg_database.datname, pg_size_pretty(pg_database_size(pg_database.datname)) AS size FROM pg_database;"
```

```sql
du -sh /data/gaussdb/data/pg_xlog/
```

```sql
du -sh /data/gaussdb/data/pg_tblspc/
```

**关键发现**: `/data` 分区总容量为1TB，已使用920GB。数据库总大小约为300GB，WAL目录（pg_xlog）大小正常（约20GB），表空间无异常。发现 `/data/backup/full_backup` 目录占用空间巨大，超过500GB。

**考虑的假设**: C3-RC-03, C3-RC-01, C3-RC-04
**排除的假设**: C3-RC-03：表/索引膨胀致空间持续增长。排除原因：数据库总大小稳定，与告警前相比无明显增长。, C3-RC-01：归档进程长期阻塞致WAL无法释放。排除原因：WAL目录大小正常，归档命令执行日志无失败记录。

### 根因确认 [T+30m]

深入检查备份目录，确认根因为备份文件累积。

**确认根因**: C3-RC-04
**证据**: 执行 `ls -lh /data/backup/full_backup/ | wc -l` 发现目录下有超过60个以日期命名的全量备份文件（如 `backup_2024-12-01.tar.gz`），最早的备份文件可追溯到两个月前。检查备份脚本和定时任务（crontab），发现备份任务（使用 `gs_basebackup`）配置了每日执行，但脚本中或任务配置里均未包含删除过期备份文件的逻辑。同时，模拟执行备份命令 `gs_basebackup -D /data/backup/full_backup/test_backup -h 127.0.0.1 -p 5432` 失败，报错信息明确提示“磁盘空间不足”，这直接对应了 OB-051 现象。

### 修复措施

清理过期备份文件并优化备份策略。

**修复操作**:

- 1. 根据备份保留策略（例如保留最近30天），手动清理 `/data/backup/full_backup/` 目录下30天前的历史备份文件。
- 2. 修改备份脚本，在生成新备份前，增加删除旧备份的逻辑，例如 `find /data/backup/full_backup -name 'backup_*.tar.gz' -mtime +30 -delete`。
- 3. 验证清理后磁盘空间释放，`/data` 分区使用率下降至约45%。
- 4. 重新执行 `gs_basebackup` 命令，备份成功完成。
