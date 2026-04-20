# 因WAL归档失败导致磁盘空间耗尽，进而引发物理备份任务失败

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `E2-RC-05_EP-BKP_L3` |
| 生成模式 | direct |
| 根因 | E2-RC-05 — WAL归档失败致备份不完整 |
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
  - `archive_command` = `cp %p /archive/%f`
  - `wal_keep_segments` = `1024`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| E2-RC-05 | RC | WAL归档失败致备份不完整 | root_cause |
| OB-037 | OB | 归档命令执行失败 | intermediate |
| OB-025 | OB | WAL目录大小异常增长 | intermediate |
| OB-024 | OB | 磁盘使用率超过阈值 | intermediate |
| OB-053 | OB | 备份文件大小异常（过小或为空） | intermediate |
| OB-050 | OB | 备份进程退出码非0 | surface |

### 因果边

- **E2-RC-05** → **OB-037**: 由于归档命令配置错误（目标路径权限问题），导致WAL日志无法成功归档，归档进程持续报错。
- **OB-037** → **OB-025**: 归档失败导致已写满的WAL段文件无法被移除，WAL目录下的文件持续堆积，占用空间不断增长。
- **OB-025** → **OB-024**: WAL目录位于数据库数据盘，其大小异常增长直接导致该磁盘分区的整体使用率超过告警阈值（如90%）。
- **OB-024** → **OB-053**: 当执行物理备份（gs_basebackup）时，进程需要读取WAL文件以构建一致性备份点。由于磁盘空间不足，进程在尝试写入备份文件或临时文件时失败，导致生成的备份文件不完整或为空。
- **OB-053** → **OB-050**: 备份进程（gs_basebackup）因无法完成备份文件的写入而异常退出，返回非0的退出码，触发备份任务失败告警。

## 误导假设

### 假设 1: E2-RC-01 — 备份目标路径磁盘空间不足

- 支持该假设的 OB: OB-024, OB-053, OB-050
- 排除证据: DBA检查了备份命令（gs_basebackup -D /backup/20240501）指定的目标路径`/backup`，发现其剩余空间充足（>500GB）。同时，检查备份日志发现错误并非在写入最终备份文件时发生，而是在备份进程内部处理WAL文件阶段报错，错误指向数据库主数据目录所在的磁盘。

## 诊断过程

### 告警触发 [T+0m]

凌晨定时备份任务失败告警。监控系统显示，主节点上执行的物理全量备份任务（使用gs_basebackup）退出码为1，任务失败。

**观察到的现象**: OB-050

### 排查过程 [T+5m]

DBA登录主节点，首先检查备份任务日志。发现备份进程在运行一段时间后报错退出，错误信息模糊，提示“无法完成备份”。同时，监控系统发出另一条告警：数据库主数据盘使用率超过95%。

**观察到的现象**: OB-024, OB-053

**执行的命令**:

```sql
tail -100 /var/log/gaussdb/backup_20240501.log
```

```sql
df -h /data/gaussdb/data
```

**关键发现**: 备份日志末尾显示进程在“waiting for required WAL segments to be archived”阶段卡住后失败。`df`命令显示`/data`分区使用率已达96%。

**考虑的假设**: E2-RC-01, E2-RC-05
**排除的假设**: E2-RC-01：检查备份目标路径`/backup`，其剩余空间充足，排除此原因。

### 根因确认 [T+25m]

DBA深入排查磁盘空间占用。发现WAL目录（pg_xlog）异常巨大。检查数据库日志（pg_log）和归档状态，确认归档命令已长时间失败。

**执行的命令**:

```sql
du -sh /data/gaussdb/data/pg_xlog
```

```sql
grep -i 'archive' /data/gaussdb/data/pg_log/postgresql-2024-05-01_*.log | tail -20
```

```sql
gsql -d postgres -c "SELECT * FROM pg_stat_archiver;"
```

**确认根因**: E2-RC-05
**证据**: 1. `pg_stat_archiver`视图显示`last_failed_time`为最近时间，`last_failed_wal`有值，`failed_count`持续增长。2. 数据库日志中反复出现“archive command failed with exit code 1”错误，具体错误是“cp: cannot create regular file '/archive/0000000100000001000000A1': Permission denied”。3. WAL目录大小超过200GB，远超正常范围。确认根因是归档目录`/archive`权限配置错误（属主非运行数据库的`omm`用户），导致WAL归档持续失败，WAL文件堆积占满磁盘，进而使依赖WAL一致性的gs_basebackup进程失败。

### 修复措施

修复归档配置并清理空间，重新发起备份。

**修复操作**:

- 1. 临时清理部分旧的、已确认无用的WAL文件以释放磁盘空间。
- 2. 修正归档目录`/archive`的权限：`chown omm:dbgrp /archive`。
- 3. 手动触发一次归档检查：`gsql -d postgres -c \"SELECT pg_switch_wal();\"`，并观察`pg_stat_archiver`状态恢复成功。
- 4. 重新执行备份命令`gs_basebackup -D /backup/20240501_repair -h 127.0.0.1 -p 5432`，备份成功完成。
