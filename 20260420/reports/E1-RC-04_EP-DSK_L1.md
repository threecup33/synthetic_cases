# 归档脚本权限错误导致主库WAL目录磁盘空间耗尽

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `E1-RC-04_EP-DSK_L1` |
| 生成模式 | direct |
| 根因 | E1-RC-04 — 归档命令长期失败 |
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
  - `archive_command` = `cp %p /nfs_backup/archive/%f`
  - `wal_keep_segments` = `1024`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| E1-RC-04 | RC | 归档命令长期失败 | root_cause |
| OB-037 | OB | 归档命令执行失败 | intermediate |
| OB-024 | OB | 磁盘使用率超过阈值 | surface |

### 因果边

- **E1-RC-04** → **OB-037**: 由于归档脚本中配置的远程NFS挂载点权限变更，导致数据库进程（archiver）在执行归档命令时因权限不足而持续失败，此失败状态被记录在数据库日志和系统视图中。
- **OB-037** → **OB-024**: 归档命令持续失败导致已写满的WAL日志文件无法被成功归档并清理。数据库主节点会保留所有未归档的WAL日志，以防止数据丢失。随着业务持续产生WAL日志，pg_xlog（或pg_wal）目录占用的磁盘空间持续增长，最终触发磁盘使用率告警。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发告警，显示数据库主节点（IP: 192.168.1.10）的根分区磁盘使用率超过90%阈值。

**观察到的现象**: OB-024

### 排查过程 [T+5m]

DBA登录主节点，首先检查各目录空间占用情况，发现`/gaussdb/data/db1/pg_xlog`目录异常巨大。随后检查数据库WAL归档状态。

**观察到的现象**: OB-037, OB-024

**执行的命令**:

```sql
df -h
```

```sql
du -sh /gaussdb/data/db1/*
```

```sql
gsql -p 26000 -d postgres -c "SELECT * FROM pg_stat_archiver;"
```

```sql
tail -100 /gaussdb/data/db1/pg_log/postgresql-*.log | grep -i archive
```

**关键发现**: 1. `/gaussdb/data/db1/pg_xlog`目录占用超过200GB。2. `pg_stat_archiver`视图显示`last_failed_time`为当前时间，`last_failed_wal`不断更新，`failed_count`持续增长，而`last_archived_wal`长时间未更新。3. 数据库日志中持续出现 `‘cp: cannot create regular file '/nfs_backup/archive/0000000100000001000000DE': Permission denied’` 错误。

**考虑的假设**: C3-RC-03, E1-RC-03
**排除的假设**: C3-RC-03（表/索引膨胀）：检查`pg_database_size`和主要业务表大小，未发现异常增长，与WAL目录的突增不匹配。, E1-RC-03（大事务致WAL日志量突增）：检查`pg_stat_activity`和当前事务，未发现运行时间极长或产生大量WAL的事务。WAL生成速率在正常业务范围内。

### 根因确认 [T+20m]

根据日志错误信息，定位到归档命令失败的直接原因是权限不足。进一步检查归档目标目录。

**确认根因**: E1-RC-04
**证据**: 1. 手动执行归档命令 `cp /gaussdb/data/db1/pg_xlog/0000000100000001000000DE /nfs_backup/archive/` 同样报权限错误。2. 检查NFS挂载点`/nfs_backup`的属主和权限，发现其属主近期被运维人员从`gsdba`修改为`root`，而数据库进程（属主`gsdba`）对该目录只有读权限，导致无法写入。`pg_stat_archiver`视图中的失败计数和日志中的持续错误证实了这是一个长期失败状态。

### 修复措施

修复归档目标目录权限，并触发一次手动归档以清理积压的WAL日志。

**修复操作**:

- 协调存储管理员，将NFS目录`/nfs_backup/archive`的权限修改为`gsdba`用户可写（例如 chown gsdba:gsdba /nfs_backup/archive）。
- 验证权限：`sudo -u gsdba touch /nfs_backup/archive/test_file`。
- 在数据库主节点执行命令，触发一次归档检查：`gsql -p 26000 -d postgres -c 'SELECT pg_switch_wal();'`。
- 观察`pg_stat_archiver`视图，确认`last_archived_wal`开始更新，`failed_count`停止增长。
- 监控`pg_xlog`目录大小，确认空间开始释放。
