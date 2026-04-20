# 备份任务因磁盘空间不足失败，根因为历史备份文件未清理

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `C3-RC-04_EP-BKP_L3` |
| 生成模式 | direct |
| 根因 | C3-RC-04 — 备份文件未定期清理 |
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
  - `archive_command` = `cp %p /data/backup/wal_archive/%f`
  - `backup_directory` = `/data/backup/full`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| C3-RC-04 | RC | 备份文件未定期清理 | root_cause |
| OB-024 | OB | 磁盘使用率超过阈值 | intermediate |
| OB-051 | OB | 备份目标路径剩余空间不足 | intermediate |
| OB-053 | OB | 备份文件大小异常（过小或为空） | intermediate |
| OB-037 | OB | 归档命令执行失败 | intermediate |
| OB-050 | OB | 备份进程退出码非0 | surface |

### 因果边

- **C3-RC-04** → **OB-024**: 备份文件（如 gs_basebackup 产生的全量备份、gs_dump 的逻辑备份）在备份目标目录（/data/backup）中长期累积，占用了大量磁盘空间，导致该分区的使用率持续上升并超过告警阈值（如 90%）。
- **OB-024** → **OB-051**: 备份目标目录所在磁盘分区使用率过高，导致剩余可用空间不足以容纳新一次备份任务所需的空间。gs_basebackup 等工具在启动时会检查目标路径的可用空间。
- **OB-051** → **OB-053**: 由于目标路径空间不足，备份进程（如 gs_basebackup）在写入备份文件时因磁盘空间耗尽而提前终止，导致生成的备份文件不完整，文件大小远小于预期或为空文件。
- **OB-053** → **OB-050**: 备份进程（如 gs_basebackup）因磁盘空间不足而写入失败，进程异常退出，返回非零的退出码（例如，gs_basebackup 返回错误码 1）。

## 误导假设

### 假设 1: C3-RC-01 — 归档进程长期阻塞致WAL无法释放

- 支持该假设的 OB: OB-037
- 排除证据: 检查 pg_stat_archiver 视图，发现 last_failed_time 为 NULL，且 archived_count 持续增长，表明归档进程近期并未失败。同时，检查 pg_xlog（或 pg_wal）目录大小正常，未发现因归档失败导致的WAL日志堆积。归档命令失败日志（OB-037）是由于备份进程失败后，清理临时WAL文件的步骤触发了归档检查，但归档本身功能正常。

## 诊断过程

### 告警触发 [T+0m]

凌晨定时备份任务失败告警。监控系统显示，在 /data/backup/full 目录下执行 gs_basebackup 的脚本返回退出码 1，备份任务失败。

**观察到的现象**: OB-050

### 排查过程 [T+5m]

登录主节点，首先检查备份日志。发现 gs_basebackup 日志末尾报错 'could not write to file "/data/backup/full/backup_20250101/base.tar": No space left on device'。同时，日志中有一条关于归档命令检查的警告信息。

**观察到的现象**: OB-051, OB-037

**执行的命令**:

```sql
tail -100 /var/log/gaussdb/backup.log
```

```sql
gs_basebackup --version
```

**关键发现**: 备份日志明确提示目标路径磁盘空间不足。同时发现一条关于归档的警告，需要进一步排查是否归档问题导致了空间不足。

**考虑的假设**: C3-RC-01, C3-RC-04
**排除的假设**: C3-RC-01 (归档阻塞) - 初步怀疑归档失败导致WAL堆积占用了空间。

### 根因确认 [T+20m]

深入排查磁盘空间占用和归档状态。首先检查磁盘使用情况，发现 /data 分区使用率已达 98%。然后分析空间占用明细，发现 /data/backup/full 目录下存在大量历史全量备份文件，时间跨度超过一年。接着验证归档功能，确认其运行正常，WAL目录大小合理。

**确认根因**: C3-RC-04
**证据**: 1. 执行 `df -h /data` 确认使用率 98%（OB-024）。2. 执行 `du -sh /data/backup/full/* | sort -rh | head -10` 发现多个超过 100GB 的历史备份文件，总大小占用了 /data 分区大部分空间。3. 执行 `gsql -c "SELECT * FROM pg_stat_archiver;"` 显示 last_failed_time 为 NULL，归档成功。4. 检查备份策略文档，确认没有设置自动清理过期备份文件的机制。

### 修复措施

清理过期备份文件以释放磁盘空间，并建立定期清理机制。

**修复操作**:

- 1. 根据备份保留策略（例如保留最近30天），手动删除 /data/backup/full/ 目录下过期的备份文件：`find /data/backup/full -name 'backup_*' -mtime +30 -exec rm -rf {} \;`。
- 2. 验证磁盘空间释放：`df -h /data` 显示使用率下降至 65%。
- 3. 重新执行失败的备份任务 `gs_basebackup -D /data/backup/full/backup_new -h 127.0.0.1 -p 5432`，成功完成。
- 4. 将备份文件清理命令加入备份脚本或配置独立的定时清理任务（crontab）。
