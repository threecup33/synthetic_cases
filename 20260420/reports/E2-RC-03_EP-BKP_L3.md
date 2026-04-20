# gs_basebackup因路径配置错误触发归档失败，间接导致磁盘满备份失败

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `E2-RC-03_EP-BKP_L3` |
| 生成模式 | direct |
| 根因 | E2-RC-03 — 备份工具配置错误（路径/权限/参数） |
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
  - `archive_command` = `cp %p /archive_disk/archivedir/%f`
  - `data_directory` = `/data_disk/gaussdb/data`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| E2-RC-03 | RC | 备份工具配置错误（路径/权限/参数） | root_cause |
| OB-037 | OB | 归档命令执行失败 | intermediate |
| OB-025 | OB | WAL目录大小异常增长 | intermediate |
| OB-024 | OB | 磁盘使用率超过阈值 | intermediate |
| OB-051 | OB | 备份目标路径剩余空间不足 | intermediate |
| OB-050 | OB | 备份进程退出码非0 | surface |

### 因果边

- **E2-RC-03** → **OB-037**: gs_basebackup 命令中指定的 `-D` 目标目录路径格式错误（使用了相对路径 `./backup/`），导致备份进程在尝试启动流复制以获取WAL时，归档命令（archive_command）在备库上执行失败，因为路径解析错误。
- **OB-037** → **OB-025**: 由于归档命令执行失败，备库上的WAL日志无法被成功归档和清理，导致 `pg_xlog` (或 `pg_wal`) 目录下的WAL文件持续累积，目录大小异常增长。
- **OB-025** → **OB-024**: WAL目录的异常增长直接占用了大量磁盘空间，导致该数据盘的整体使用率迅速攀升并超过预设的告警阈值（例如85%）。
- **OB-024** → **OB-051**: 磁盘使用率超过阈值，意味着文件系统可用空间严重不足。当gs_basebackup尝试在同一个文件系统（或挂载点）上创建备份文件时，检测到目标路径的剩余空间不足以容纳预期的备份数据量。
- **OB-051** → **OB-050**: gs_basebackup进程在预检查或写入过程中，因目标路径空间不足而无法继续，进程异常退出，并返回一个非0的错误退出码（例如，错误码1或特定的空间不足错误）。

## 误导假设

### 假设 1: E2-RC-01 — 备份目标路径磁盘空间不足

- 支持该假设的 OB: OB-051, OB-024
- 排除证据: DBA最初怀疑是备份目标磁盘空间不足。但通过 `df -h /backup_disk` 命令检查，发现专门用于备份的 `/backup_disk` 挂载点剩余空间充足（>70%）。真正的空间告警来自数据盘 `/data_disk`，其使用率高是由于WAL堆积（OB-025）导致，而非备份目标路径本身空间不足。进一步检查 `gs_basebackup` 命令日志，发现错误发生在启动流复制阶段，早于数据文件拷贝，且错误信息指向归档命令失败，而非空间写入错误。

## 诊断过程

### 告警触发 [T+0m]

夜间定时备份任务失败告警。监控系统显示 `gs_basebackup` 进程退出码为1，备份任务状态为失败。

**观察到的现象**: OB-050

### 排查过程 [T+5m]

DBA登录备库节点，首先检查备份脚本和日志。发现脚本中使用命令 `gs_basebackup -h <primary_ip> -p 5432 -U backup_user -D ./backup/ -Ft -z -X stream`。查看备库的 `pg_log`，发现 `gs_basebackup` 日志中有错误：`archive command failed with exit code 1`。同时，监控显示备库数据盘（`/data_disk`）使用率已达92%（OB-024）。DBA初步怀疑是磁盘满导致备份失败（E2-RC-01）。

**观察到的现象**: OB-024, OB-025, OB-037

**执行的命令**:

```sql
tail -100 /var/log/gaussdb/gs_basebackup-*.log
```

```sql
df -h /data_disk /backup_disk
```

```sql
du -sh /data_disk/gaussdb/data/pg_xlog
```

**关键发现**: 1. gs_basebackup日志报错“归档命令失败”。2. 数据盘 `/data_disk` 使用率92%，WAL目录 (`pg_xlog`) 大小异常，达50GB（OB-025）。3. 专用备份盘 `/backup_disk` 剩余空间充足（>70%）。

**考虑的假设**: E2-RC-01
**排除的假设**: E2-RC-01：备份目标路径 `/backup_disk` 空间充足，非直接原因。

### 根因确认 [T+25m]

DBA深入分析归档失败原因。检查备库的 `postgresql.conf`，`archive_command` 配置正确。手动执行归档命令测试成功。回顾 `gs_basebackup` 命令，发现 `-D ./backup/` 使用了相对路径。在备库上，以操作系统备份账号执行该命令时，当前工作目录不确定。当工作目录不是预期目录时，`./backup/` 可能指向一个无写权限或空间不足的位置（如 `/` 根目录），导致备份进程在内部设置复制连接时，备库的归档进程（wal sender相关上下文）尝试向错误路径归档而失败。这解释了OB-037。归档失败导致WAL堆积（OB-025），占满数据盘（OB-024），进而使得备份进程在后续步骤中因空间不足而退出（OB-051 -> OB-050）。

**确认根因**: E2-RC-03
**证据**: 1. `gs_basebackup` 命令中使用了相对路径 `-D ./backup/`。2. 通过模拟执行环境，发现当在特定目录下执行时，`./backup/` 会指向根目录下的一个子目录，该目录权限为root，备份账号无写权限。3. 错误日志链条清晰：先是归档命令失败（OB-037），然后是WAL堆积和磁盘满，最后是备份进程退出。将 `-D` 参数改为绝对路径 `/backup_disk/full_backup/` 后，问题解决。

### 修复措施

修复备份脚本中的路径配置，并清理磁盘空间。

**修复操作**:

- 1. 修改备份脚本，将 `gs_basebackup` 的 `-D` 参数值改为绝对路径：`-D /backup_disk/full_backup/YYYYMMDD/`。
- 2. 临时清理过期的WAL日志（在确认主备同步正常后）：`gs_ctl -D /data_disk/gaussdb/data/ checkpoint;` 并手动归档。
- 3. 优化监控，对 `archive_command` 执行状态和WAL目录大小设置独立告警。
