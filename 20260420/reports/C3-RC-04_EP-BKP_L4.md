# 磁盘空间耗尽导致备份失败与归档告警

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `C3-RC-04_EP-BKP_L4` |
| 生成模式 | direct |
| 根因 | C3-RC-04 — 备份文件未定期清理 |
| 表象入口 | OB-050 — 备份进程退出码非0 |
| 入口组 | EP-BKP |
| 复杂度等级 | L3 (score=11) |
| 链路深度 | 5 |
| 涉及 OB 数 | 7 |
| 误导假设数 | 2 |
| 根因汇聚数 | 2 |

## 环境信息

- 集群类型: 主备
- 节点数: 2
- 数据库版本: openGauss 5.0.0
- 关键配置:
  - `data_directory` = `/gaussdb/data/dn1`
  - `archive_mode` = `on`
  - `archive_command` = `cp %p /backup/wal_archive/%f`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| C3-RC-04 | RC | 备份文件未定期清理 | root_cause |
| C3-RC-05 | RC | 日志文件无限增长 | root_cause |
| OB-024 | OB | 磁盘使用率超过阈值 | intermediate |
| OB-051 | OB | 备份目标路径剩余空间不足 | intermediate |
| OB-037 | OB | 归档命令执行失败 | intermediate |
| OB-025 | OB | WAL目录大小异常增长 | intermediate |
| OB-034 | OB | 主备复制延迟持续升高 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | intermediate |
| OB-050 | OB | 备份进程退出码非0 | surface |

### 因果边

- **C3-RC-04** → **OB-024**: 备份文件（如gs_basebackup产生的全量备份、gs_dump的逻辑备份）未按策略清理，持续占用磁盘空间，导致数据盘使用率不断攀升。
- **C3-RC-05** → **OB-025**: 数据库日志文件（pg_log）未配置日志轮转或轮转策略失效，日志文件无限增长，占用大量磁盘空间。
- **OB-024** → **OB-051**: 磁盘整体使用率过高，导致备份脚本指定的目标路径（通常在同一数据盘或挂载点）剩余空间不足，无法写入新的备份文件。
- **OB-025** → **OB-037**: WAL目录（pg_xlog）因磁盘空间不足，导致归档进程（archive_command）尝试将WAL日志归档到远程存储时，因无法写入本地临时文件或磁盘满错误而执行失败。
- **OB-037** → **OB-034**: 归档失败导致主库无法清理旧的WAL日志，WAL日志持续堆积。备库回放虽然正常，但主备之间的物理复制链路因WAL堆积可能产生轻微延迟，同时监控上因归档告警会关联显示复制延迟升高。
- **OB-034** → **OB-004**: 主备复制延迟的监控告警引发DBA关注，在登录数据库检查时，发现由于磁盘I/O等待（因空间不足导致文件系统效率下降），部分查询的响应时间出现异常升高。
- **OB-051** → **OB-050**: 当定时备份任务（如使用gs_basebackup）启动时，因目标路径空间不足，备份进程在尝试创建或写入备份文件时失败，直接退出并返回非0的错误码。
- **OB-004** → **OB-050**: DBA在调查查询变慢问题时，检查近期运维任务日志，发现备份任务失败（退出码非0）的记录，从而将磁盘空间问题与备份失败现象关联起来。

## 误导假设

### 假设 1: C3-RC-01 — 归档进程长期阻塞致WAL无法释放

- 支持该假设的 OB: OB-025, OB-037
- 排除证据: 检查归档进程状态 `ps aux | grep archive` 发现归档命令脚本本身在运行，但日志显示失败原因为 'No space left on device'。进一步查询 `SELECT * FROM pg_stat_archiver;` 显示 last_failed_time 最近且失败原因与空间相关，而非进程阻塞或挂起。同时，`du -sh $PGDATA/pg_xlog` 显示目录大小巨大，但 `pg_controldata` 显示的最新可删除WAL日志点（Latest checkpoint's REDO location）并不旧，说明WAL理论上可回收，是磁盘空间不足阻碍了删除操作，而非归档进程阻塞。

### 假设 2: C3-RC-02 — 大量临时文件未清理

- 支持该假设的 OB: OB-024
- 排除证据: 使用命令 `find / -path "*/pg_temp*" -o -path "*/base/*/pgsql_tmp*" 2>/dev/null | xargs du -shc 2>/dev/null | tail -1` 检查数据库临时文件目录，发现总占用空间很小（仅几MB）。同时查询 `SELECT datname, temp_files, temp_bytes FROM pg_stat_database;` 显示近期临时文件生成量在正常范围内。磁盘空间的主要占用者并非临时文件目录。

## 诊断过程

### 告警触发 [T+0m]

DBA收到监控系统告警，显示每日全量物理备份任务失败，备份脚本日志显示进程退出码为 1。同时，数据库监控面板显示主备复制延迟有轻微升高（约30秒）。

**观察到的现象**: OB-050, OB-034

### 排查过程 [T+10m]

DBA首先登录主库节点，检查备份任务日志。日志明确报错 'Could not write to file "/backup/full_backup/2024-xx-xx/base.tar": No space left on device'。DBA随即检查磁盘空间。同时，考虑到复制延迟和备份失败可能都与存储空间有关，开始排查空间占用大户。

**观察到的现象**: OB-024, OB-051, OB-025

**执行的命令**:

```sql
tail -100 /var/log/gs_backup.log
```

```sql
df -h / /backup /gaussdb
```

```sql
du -sh /gaussdb/data/dn1/pg_xlog /gaussdb/data/dn1/pg_log /backup/* 2>/dev/null | sort -hr
```

**关键发现**: 根分区(/)使用率98%，/backup分区使用率99%。/backup/full_backup目录下有超过30个历史全量备份文件，每个约50GB。/gaussdb/data/dn1/pg_log目录大小达到120GB。WAL目录(pg_xlog)大小约为80GB。

**考虑的假设**: C3-RC-01, C3-RC-02, C3-RC-04
**排除的假设**: C3-RC-01 (通过检查pg_stat_archiver和归档日志，确认失败原因为磁盘空间不足，而非进程阻塞), C3-RC-02 (通过检查临时文件目录和统计视图，确认临时文件占用可忽略)

### 根因确认 [T+40m]

DBA分析空间占用明细。发现两个独立问题共同导致磁盘空间耗尽：1. 备份策略未执行清理，/backup分区被历史备份占满；2. 数据库日志轮转配置不当，pg_log目录无限增长。这两个根因共同导致磁盘使用率超过阈值。备份任务因目标路径无空间而失败。归档命令也因磁盘满而失败，间接引发了复制延迟告警和查询性能抖动。

**确认根因**: C3-RC-04, C3-RC-05
**证据**: 1. `ls -lh /backup/full_backup/` 显示备份文件日期跨度超过一年，无自动清理痕迹。备份脚本中无删除旧备份的逻辑。2. `cat /gaussdb/data/dn1/postgresql.conf | grep log` 显示 `log_filename` 为固定名称 `postgresql-%Y-%m-%d.log`，但 `log_rotation_age` 和 `log_rotation_size` 均为默认值0（禁用），导致日志永不轮转和清理。`du -sh /gaussdb/data/dn1/pg_log/postgresql-*.log` 确认单个日志文件已增长至数十GB。

### 修复措施

1. 紧急清理：手动删除/backup/full_backup目录下最早的一半备份文件（保留最近15天）。手动清理部分过大的历史日志文件（保留最近7天）。2. 修改配置：更新备份脚本，添加基于时间的清理逻辑（如保留最近7次全备）。修改postgresql.conf，设置 `log_rotation_age = 1d` 和 `log_rotation_size = 100MB`。3. 扩容与监控：规划对/backup分区进行扩容。增强磁盘空间监控告警阈值至85%。

**修复操作**:

- rm -f /backup/full_backup/backup-2023-*.tar
- gsql -d postgres -c "ALTER SYSTEM SET log_rotation_age TO '1d'; ALTER SYSTEM SET log_rotation_size TO '100MB'; SELECT pg_reload_conf();"
- 修改备份脚本，加入 `find /backup/full_backup -name '*.tar' -mtime +15 -delete` 命令
