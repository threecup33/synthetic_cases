# 归档命令配置错误致WAL堆积，引发备份异常与磁盘空间告警

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `E2-RC-03_EP-DSK_L3` |
| 生成模式 | direct |
| 根因 | E2-RC-03 — 备份工具配置错误（路径/权限/参数） |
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
  - `archive_command` = `cp %p /data/backup/wal_archive/%f`
  - `data_directory` = `/data/gaussdb/data`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| E2-RC-03 | RC | 备份工具配置错误（路径/权限/参数） | root_cause |
| OB-037 | OB | 归档命令执行失败 | intermediate |
| OB-025 | OB | WAL目录大小异常增长 | intermediate |
| OB-053 | OB | 备份文件大小异常（过小或为空） | intermediate |
| OB-050 | OB | 备份进程退出码非0 | intermediate |
| OB-024 | OB | 磁盘使用率超过阈值 | surface |

### 因果边

- **E2-RC-03** → **OB-037**: 备份脚本中配置的归档命令（archive_command）使用了错误的路径和权限，导致每次尝试归档WAL日志时都执行失败，返回非零退出码。
- **OB-037** → **OB-025**: 由于归档命令持续失败，数据库无法将已写满的WAL日志文件（.xlog）归档并清理，导致pg_xlog（或pg_wal）目录下的文件不断累积，目录大小持续异常增长。
- **OB-025** → **OB-053**: 当执行gs_basebackup进行物理全量备份时，备份进程会尝试复制所有数据文件，包括因归档失败而堆积在pg_xlog目录中的大量WAL日志文件。这导致备份文件总大小异常巨大，远超正常数据量。
- **OB-053** → **OB-050**: 备份进程（gs_basebackup）在复制巨大文件的过程中，可能因超时、内存不足或内部错误而异常退出，返回非零退出码，备份任务失败。
- **OB-050** → **OB-024**: 尽管备份进程失败，但在其运行期间，已经向备份目标路径（位于同一数据盘）写入了部分巨大的备份文件，占用了大量磁盘空间。由于备份失败，后续的清理脚本也未执行，导致磁盘使用率最终超过告警阈值。

## 误导假设

### 假设 1: E2-RC-01 — 备份目标路径磁盘空间不足

- 支持该假设的 OB: OB-024, OB-053
- 排除证据: DBA检查备份目标路径（/data/backup）的初始空间为500GB，而正常数据库大小约为50GB。即使备份文件异常巨大（如200GB），理论上仍有足够空间。通过命令 `df -h /data/backup` 和 `du -sh /data/backup/*` 确认，在备份开始前，目标路径可用空间超过400GB，排除了初始空间不足的假设。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发告警，显示数据库主节点（IP: 192.168.1.10）的 `/data` 分区磁盘使用率达到95%，超过90%的告警阈值。

**观察到的现象**: OB-024

### 排查过程 [T+15m]

DBA登录主节点，首先排查空间占用大户。发现 `/data/gaussdb/data/pg_xlog` 目录异常巨大，同时 `/data/backup` 目录下有一个当天生成但大小异常（约200GB）的备份文件，而正常全备应小于60GB。检查备份日志发现备份进程异常退出。

**观察到的现象**: OB-025, OB-053, OB-050, OB-037

**执行的命令**:

```sql
df -h /data
```

```sql
du -sh /data/gaussdb/data/pg_xlog
```

```sql
du -sh /data/backup/*
```

```sql
tail -50 /data/gaussdb/data/pg_log/postgresql-2024-11-05_*.log
```

```sql
grep -i 'basebackup' /data/gaussdb/data/pg_log/postgresql-2024-11-05_*.log
```

**关键发现**: 1. `/data/gaussdb/data/pg_xlog` 目录占用180GB。2. `/data/backup/full_20241105.tar` 文件大小为200GB。3. 日志显示 `gs_basebackup` 进程以退出码1结束。4. 日志中频繁出现 `archive command failed` 警告。

**考虑的假设**: E2-RC-01, E2-RC-03
**排除的假设**: E2-RC-01：备份前检查目标路径空间充足（>400GB），非初始空间不足。

### 根因确认 [T+45m]

聚焦于归档失败和WAL堆积。检查归档命令配置并手动测试，发现根本原因。

**确认根因**: E2-RC-03
**证据**: 1. 使用 `gsql -d postgres -c "SHOW archive_command;"` 查询，显示配置为 `cp %p /data/backup/wal_archive/%f`。2. 手动执行归档命令模拟：`cp /data/gaussdb/data/pg_xlog/0000000100000001000000AA /data/backup/wal_archive/`，提示 `cp: cannot create directory '/data/backup/wal_archive': Permission denied`。3. 检查发现 `/data/backup/wal_archive` 目录不存在，且 `/data/backup` 目录属主为root，而数据库进程以 `omm` 用户运行，`omm` 用户对该目录无写权限。因此，archive_command 因路径权限问题始终失败，导致WAL堆积。

### 修复措施

修复归档命令配置并清理空间。

**修复操作**:

- 1. 以root身份创建目录并授权：`mkdir -p /data/backup/wal_archive && chown omm:dbgrp /data/backup/wal_archive`。
- 2. 手动执行一次成功的归档：`sudo -u omm cp /data/gaussdb/data/pg_xlog/0000000100000001000000AA /data/backup/wal_archive/`。
- 3. 连接数据库，触发WAL切换并检查归档：`gsql -d postgres -c \"SELECT pg_switch_xlog();\"` 和 `gsql -d postgres -c \"SELECT * FROM pg_stat_archiver;\"`。
- 4. 删除失败的巨大备份文件释放空间：`rm -f /data/backup/full_20241105.tar`。
- 5. 计划在业务低峰期，在归档恢复后，使用 `pg_clean_xlog` 工具清理过期的WAL文件。
