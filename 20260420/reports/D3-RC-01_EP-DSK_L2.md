# 归档命令权限错误导致WAL积压与磁盘空间告警

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `D3-RC-01_EP-DSK_L2` |
| 生成模式 | direct |
| 根因 | D3-RC-01 — 权限配置错误 |
| 表象入口 | OB-024 — 磁盘使用率超过阈值 |
| 入口组 | EP-DSK |
| 复杂度等级 | L2 (score=5) |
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
  - `archive_command` = `/opt/scripts/archive_wal.sh %p %f`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| D3-RC-01 | RC | 权限配置错误 | root_cause |
| OB-037 | OB | 归档命令执行失败 | intermediate |
| OB-025 | OB | WAL目录大小异常增长 | intermediate |
| OB-024 | OB | 磁盘使用率超过阈值 | surface |

### 因果边

- **D3-RC-01** → **OB-037**: 由于归档命令（archive_command）配置的脚本或命令执行权限不足（如脚本无执行权限、目标目录无写入权限），导致归档进程（archiver）无法成功调用该命令将已写满的WAL日志文件归档到指定位置，归档进程持续报告失败。
- **OB-037** → **OB-025**: 归档命令持续失败，导致已写满的WAL日志文件（位于pg_xlog或pg_wal目录）无法被成功清理。数据库主节点（Primary）会持续产生新的WAL日志，但旧的WAL日志因归档失败而无法被删除，导致WAL目录占用的磁盘空间持续、快速地增长。
- **OB-025** → **OB-024**: WAL目录是数据库数据目录的一部分，其空间占用不受控制地增长，最终导致数据库所在文件系统的整体磁盘使用率超过告警阈值，触发磁盘空间告警。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发磁盘使用率告警，显示数据库主节点（node1）的`/data`分区使用率已达到95%，超过90%的告警阈值。告警信息显示空间增长主要来自数据库数据目录（`/data/gaussdb/data`）。

**观察到的现象**: OB-024

### 排查过程 [T+15m]

DBA登录主节点，首先检查数据目录下各子目录的空间占用情况。发现`pg_xlog`目录（WAL日志目录）大小异常巨大，远超正常水平。随后检查数据库日志（`pg_log`）和归档状态。

**观察到的现象**: OB-025, OB-037

**执行的命令**:

```sql
df -h /data
```

```sql
du -sh /data/gaussdb/data/* | sort -rh
```

```sql
gsql -p 26000 -d postgres -c "SELECT * FROM pg_stat_archiver;"
```

```sql
tail -100 /data/gaussdb/data/pg_log/postgresql-*.log | grep -E 'archive|ERROR|FATAL'
```

**关键发现**: 1. `pg_xlog`目录占用超过200GB。2. `pg_stat_archiver`视图显示`last_failed_time`和`last_failed_wal`字段有值，且`failed_count`持续增长，`last_archived_wal`长时间未更新。3. 数据库日志中频繁出现`archive command failed with exit code 1`和`archiving write-ahead log file ... failed too many times, will try again later`的错误信息。

**考虑的假设**: C3-RC-01, E1-RC-04
**排除的假设**: C3-RC-01（归档进程长期阻塞致WAL无法释放）：检查发现归档进程（archiver）状态为活跃，并未阻塞，只是命令执行失败。, E1-RC-04（归档命令长期失败）：这是观察到的现象（OB-037），但需要进一步排查其根因，例如是脚本本身错误、网络问题还是权限问题。

### 根因确认 [T+30m]

DBA手动测试归档命令，以数据库运行用户（`omm`）身份执行，发现权限错误。

**确认根因**: D3-RC-01
**证据**: 执行命令 `su - omm -c "/opt/scripts/archive_wal.sh dummy dummy"` 返回 `Permission denied`。检查归档脚本`/opt/scripts/archive_wal.sh`，发现其属主和权限为`-rw-r--r-- 1 root root`。数据库进程（属主`omm`）没有该脚本的执行权限（`x`），导致每次调用归档命令都失败。进一步检查发现，运维人员在更新归档脚本后，错误地使用`root`用户保存了文件，且未赋予`omm`用户执行权限。

### 修复措施

修正归档脚本的权限，并触发一次手动归档以验证。

**修复操作**:

- chown omm:dbgrp /opt/scripts/archive_wal.sh
- chmod 750 /opt/scripts/archive_wal.sh
- 以`omm`用户执行脚本测试：`su - omm -c \"/opt/scripts/archive_wal.sh dummy dummy\"`，确认执行成功。
- 在数据库内执行检查点并切换WAL文件以触发归档：`gsql -p 26000 -d postgres -c \"CHECKPOINT; SELECT pg_switch_xlog();\"`
- 监控`pg_stat_archiver`视图，确认`last_archived_wal`开始更新，`failed_count`停止增长。
- 安排低峰期清理积压的WAL日志（需确保备库同步正常后，可适当调整`wal_keep_segments`并重启或使用`pg_archivecleanup`）。
