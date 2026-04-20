# 归档进程权限错误导致WAL堆积与磁盘空间告警

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `D3-RC-01_EP-DSK_L1` |
| 生成模式 | direct |
| 根因 | D3-RC-01 — 权限配置错误 |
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
  - `archive_command` = `cp %p /archive_path/%f`
  - `wal_keep_segments` = `1024`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| D3-RC-01 | RC | 权限配置错误 | root_cause |
| OB-025 | OB | WAL目录大小异常增长 | intermediate |
| OB-024 | OB | 磁盘使用率超过阈值 | surface |

### 因果边

- **D3-RC-01** → **OB-025**: 归档进程（archiver）的执行账号权限配置错误，导致其无法成功执行归档命令。WAL日志文件在pg_xlog目录下持续堆积，无法被及时清理，导致WAL目录大小异常增长。
- **OB-025** → **OB-024**: 由于WAL日志文件无法被归档和清理，pg_xlog目录占用的磁盘空间持续快速增加，最终导致数据库所在分区的磁盘使用率超过告警阈值（如90%）。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发告警，显示数据库主节点（Primary）所在数据盘的使用率已达到95%，超过预设的90%阈值。告警信息显示磁盘空间正在快速消耗。

**观察到的现象**: OB-024

### 排查过程 [T+10m]

DBA登录主节点，首先检查数据库总体大小和表空间使用情况，未发现异常增长。随后检查数据库日志目录和WAL目录。

**观察到的现象**: OB-025

**执行的命令**:

```sql
df -h /data
```

```sql
gsql -d postgres -c "SELECT pg_database_size('postgres');"
```

```sql
du -sh /data/openGauss/data/pg_xlog/
```

```sql
ls -lh /data/openGauss/data/pg_xlog/ | head -20
```

**关键发现**: 1. 数据库总大小正常。2. /data/openGauss/data/pg_xlog/ 目录占用空间巨大，超过100GB，且内部有大量未归档的WAL文件（.0000000X开头），数量远超wal_keep_segments配置。3. 检查pg_log日志，发现大量重复的归档失败警告："archive command failed with exit code 1"。

**考虑的假设**: C3-RC-01, C3-RC-06
**排除的假设**: C3-RC-01：归档进程被长事务阻塞。检查pg_stat_activity未发现异常长事务。, C3-RC-06：主备复制延迟。检查备库状态（gs_ctl query -D /data/openGauss/standby_data）显示同步流复制正常，sent_lsn与replay_lsn差距很小。

### 根因确认 [T+25m]

聚焦于归档命令执行失败的原因。尝试手动执行归档命令，并检查归档目标路径的权限。

**确认根因**: D3-RC-01
**证据**: 1. 手动以数据库运行用户（如omm）身份执行归档命令失败：`sudo -u omm cp /data/openGauss/data/pg_xlog/000000010000000000000001 /archive_path/`，提示"Permission denied"。2. 检查发现归档目标目录 /archive_path 的属主和权限为 root:root 755，数据库运行用户 omm 对该目录只有读和执行权限，没有写权限。3. 核对数据库参数文件 postgresql.conf，确认 archive_command 配置为 'cp %p /archive_path/%f'，但未考虑执行用户的权限。

### 修复措施

修正归档目标目录的权限，并清理积压的WAL日志以释放磁盘空间。

**修复操作**:

- 1. 修正归档目录权限：`chown omm:dbgrp /archive_path` 并确保有写权限。
- 2. 手动执行归档命令测试成功。
- 3. 由于WAL积压严重，暂时调大wal_keep_segments，并手动清理部分已确认可归档的旧WAL文件（需谨慎操作）。
- 4. 观察一段时间，确认归档进程恢复正常，pg_xlog目录大小稳定，磁盘使用率下降。
- 5. 将目录权限配置纳入部署规范。
