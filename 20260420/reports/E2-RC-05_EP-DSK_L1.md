# 归档配置错误导致WAL堆积与磁盘空间告警

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `E2-RC-05_EP-DSK_L1` |
| 生成模式 | direct |
| 根因 | E2-RC-05 — WAL归档失败致备份不完整 |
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
  - `archive_command` = `cp %p /backup/archivedir/%f`
  - `wal_keep_segments` = `1024`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| E2-RC-05 | RC | WAL归档失败致备份不完整 | root_cause |
| OB-037 | OB | 归档命令执行失败 | intermediate |
| OB-024 | OB | 磁盘使用率超过阈值 | surface |

### 因果边

- **E2-RC-05** → **OB-037**: 由于归档命令配置错误（目标路径权限不足），导致WAL日志无法被成功归档，pg_wal目录下的WAL文件持续累积，无法被清理。
- **OB-037** → **OB-024**: 归档失败导致pg_wal目录中的WAL日志文件无法被移除，随着数据库持续运行，WAL日志不断生成并堆积在pg_wal目录，最终占满数据盘空间，触发磁盘使用率告警。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发告警，显示数据库主节点（Primary）的数据盘使用率达到95%，超过预设的90%阈值。

**观察到的现象**: OB-024

### 排查过程 [T+5m]

DBA登录主节点，首先检查磁盘空间占用情况，发现pg_wal目录异常巨大。随后检查数据库运行状态和WAL归档情况。

**观察到的现象**: OB-025, OB-037

**执行的命令**:

```sql
df -h /data
```

```sql
du -sh /data/openGauss/data/pg_wal
```

```sql
gsql -p 26000 -d postgres -c "SELECT * FROM pg_stat_archiver;"
```

```sql
tail -100 /data/openGauss/data/pg_log/postgresql-*.log | grep -i archive
```

**关键发现**: 1. 数据盘使用率95%，其中pg_wal目录占用超过200GB。2. pg_stat_archiver视图显示last_failed_time为最近时间，last_failed_wal文件非空，且failed_count持续增长。3. 数据库日志中频繁出现类似 'archive command failed with exit code 1' 的错误信息。

**考虑的假设**: E2-RC-01, E2-RC-05
**排除的假设**: E2-RC-01 (备份目标路径磁盘空间不足)：检查备份目标路径/backup/archivedir，其剩余空间充足，超过1TB，因此排除此原因。

### 根因确认 [T+15m]

进一步检查归档命令的执行环境和配置。

**确认根因**: E2-RC-05
**证据**: 1. 手动执行归档命令测试：`cp /data/openGauss/data/pg_wal/0000000100000001000000AA /backup/archivedir/`，返回 'Permission denied' 错误。2. 检查/backup/archivedir目录权限，发现属主为root，而数据库进程（omm用户）无写入权限。3. 确认postgresql.conf中archive_command配置为 'cp %p /backup/archivedir/%f'，该命令因权限问题长期失败，导致WAL无法归档和清理。

### 修复措施

修复归档目录权限，并手动清理积压的WAL日志（在确认备库同步正常后）。

**修复操作**:

- 临时将/backup/archivedir目录权限改为omm用户可写：`chown omm:dbgrp /backup/archivedir`。
- 重启数据库归档进程（或发送SIGHUP信号）使配置生效：`gs_ctl reload -D /data/openGauss/data`。
- 观察pg_stat_archiver，确认last_archived_wal开始推进，failed_count不再增长。
- 在业务低峰期，使用`pg_archivecleanup`工具清理早于当前备库应用位置的WAL日志，释放磁盘空间。
- 将归档命令修改为更健壮的格式，例如使用`test`命令检查权限，并配置详细的错误日志。
