# 因gs_basebackup参数配置错误导致生成空备份文件并引发磁盘空间告警

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `E2-RC-03_EP-DSK_L1` |
| 生成模式 | direct |
| 根因 | E2-RC-03 — 备份工具配置错误（路径/权限/参数） |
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
  - `archive_command` = `cp %p /archive/%f`
  - `enable_auto_clean` = `on`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| E2-RC-03 | RC | 备份工具配置错误（路径/权限/参数） | root_cause |
| OB-053 | OB | 备份文件大小异常（过小或为空） | intermediate |
| OB-024 | OB | 磁盘使用率超过阈值 | surface |

### 因果边

- **E2-RC-03** → **OB-053**: 在配置 gs_basebackup 进行物理备份时，错误地将 `--format=plain` 与 `--compress` 参数组合使用，导致备份进程在尝试压缩纯文本格式的备份时发生内部错误，最终生成了一个大小为0字节的空备份文件，而非预期的完整备份文件。
- **OB-053** → **OB-024**: 由于备份文件为空，备份任务被判定为失败，导致自动化运维脚本中的后续清理步骤（如删除旧备份）被跳过。同时，脚本继续按计划执行下一次备份，生成另一个空文件。经过多个备份周期后，大量无效的备份文件（0字节）累积在备份目录中，占用了大量 inode 和少量磁盘块，最终导致磁盘使用率（特别是 inode 使用率）超过告警阈值。

## 诊断过程

### 告警触发 [T+0m]

DBA收到监控系统告警，提示数据库主节点（Primary）的 `/backup` 分区磁盘使用率达到95%，超过设定的90%阈值。告警信息显示空间占用主要来自 `/backup/gsdb_full_backup/` 目录。

**观察到的现象**: OB-024

### 排查过程 [T+5m]

DBA登录主节点，首先检查磁盘空间使用详情，确认告警。然后进入备份目录，发现大量以时间戳命名的备份文件，但文件大小异常。初步怀疑是备份失败导致旧文件未被清理，或者备份进程异常产生了大量小文件。

**观察到的现象**: OB-053, OB-024

**执行的命令**:

```sql
df -h /backup
```

```sql
df -i /backup
```

```sql
ls -lh /backup/gsdb_full_backup/ | head -20
```

```sql
du -sh /backup/gsdb_full_backup/* | sort -rh | head -10
```

**关键发现**: `df -i` 显示 inode 使用率高达98%。`ls -lh` 显示最近几天的备份文件大小均为 0 字节。`du -sh` 确认这些文件不占用实际数据块，但大量0字节文件耗尽了 inode。

**考虑的假设**: E2-RC-01, E2-RC-03, C3-RC-04
**排除的假设**: E2-RC-01 (备份目标路径磁盘空间不足)：检查发现 `/backup` 分区在首次生成0字节文件时空间充足，且文件大小为0，与空间不足导致备份中断的特征不符。, C3-RC-04 (备份文件未定期清理)：检查自动化脚本逻辑，发现清理旧备份的条件是 `gs_basebackup` 命令返回码为0。本次问题根源是命令本身执行异常，导致清理步骤被跳过。

### 根因确认 [T+25m]

DBA检查自动化备份脚本和日志，定位到具体的 gs_basebackup 命令参数配置错误。

**确认根因**: E2-RC-03
**证据**: 在备份脚本 `/opt/scripts/backup.sh` 中，发现用于物理备份的命令行为：`gs_basebackup -D /backup/gsdb_full_backup/backup_$(date +%Y%m%d_%H%M%S) -h 127.0.0.1 -p 15400 --format=plain --compress --progress`。查阅 openGauss 5.0.0 官方文档确认，`--format=plain` 格式（纯文本格式）不支持与 `--compress`（流压缩）参数联用。执行该命令时，进程会立即退出并生成空目录和0字节的 `backup_label` 文件，但脚本错误地捕获了退出码（在某些shell环境下异常），导致判断备份“成功”，从而未触发错误处理流程。查看 `/pg_log/postgresql-$(date +%Y-%m-%d)_*.log`，找到了对应的错误日志：`ERROR:  cannot compress in plain format`。

### 修复措施

修正备份脚本参数，清理无效备份文件，恢复磁盘空间。

**修复操作**:

- 1. 立即停止定时备份任务。
- 2. 修正备份脚本中的 gs_basebackup 命令参数：将 `--format=plain --compress` 改为 `--format=tar`（tar格式支持流压缩）或移除 `--compress` 参数（如果不需要压缩）。
- 3. 手动清理 `/backup/gsdb_full_backup/` 目录下所有大小为0的无效备份文件：`find /backup/gsdb_full_backup/ -type f -size 0 -delete`。
- 4. 验证修正后的备份脚本能成功生成完整备份文件。
- 5. 重新启用定时备份任务，并加强备份完成后的完整性检查（如检查备份文件大小、验证 restore 等）。
