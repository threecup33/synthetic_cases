# 归档脚本权限错误导致主库WAL目录爆满

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `E1-RC-04_EP-DSK_L2` |
| 生成模式 | direct |
| 根因 | E1-RC-04 — 归档命令长期失败 |
| 表象入口 | OB-024 — 磁盘使用率超过阈值 |
| 入口组 | EP-DSK |
| 复杂度等级 | L1 (score=4) |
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
  - `archive_command` = `'/opt/scripts/archive_wal.sh %p %f'`
  - `wal_keep_segments` = `1024`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| E1-RC-04 | RC | 归档命令长期失败 | root_cause |
| OB-037 | OB | 归档命令执行失败 | intermediate |
| OB-025 | OB | WAL目录大小异常增长 | intermediate |
| OB-024 | OB | 磁盘使用率超过阈值 | surface |

### 因果边

- **E1-RC-04** → **OB-037**: 由于归档脚本中配置的远程NFS挂载点权限变更，导致归档进程（archiver）在执行归档命令（archive_command）时持续返回非零退出码，归档状态持续为失败。
- **OB-037** → **OB-025**: 归档命令持续失败，导致已生成的WAL段文件（位于pg_xlog目录）无法被成功归档并清理。根据GaussDB的WAL保留策略，未归档的WAL文件会一直保留在pg_xlog目录下，导致该目录占用的磁盘空间持续线性增长。
- **OB-025** → **OB-024**: pg_xlog目录所在的文件系统（通常与数据目录共享）因WAL文件无法清理而不断累积，最终导致该文件系统的磁盘使用率超过告警阈值（例如90%）。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发告警，显示数据库主节点（Primary）的 `/data` 分区磁盘使用率达到95%，超过设定的90%阈值。

**观察到的现象**: OB-024

### 排查过程 [T+5m]

DBA登录主节点，首先使用 `df -h` 确认 `/data` 分区使用率确实为95%。然后定位到占用空间最大的目录。发现 `/data/gaussdb/data/pg_xlog` 目录异常巨大。检查数据库当前状态和WAL归档情况。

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
gsql -p 26000 -d postgres -c "SELECT pg_current_xlog_location();"
```

```sql
ls -l /data/gaussdb/data/pg_xlog | wc -l
```

**关键发现**: 1. `/data/gaussdb/data/pg_xlog` 目录占用超过200GB空间，远超正常范围。2. 查询 `pg_stat_archiver` 视图显示 `last_failed_time` 为最近时间，`last_failed_wal` 有值，且 `failed_count` 持续增长，`last_archived_wal` 和 `last_archived_time` 停留在数天前。这表明归档已长时间失败。3. `pg_xlog` 目录下WAL文件数量远超 `wal_keep_segments` 配置。

**考虑的假设**: C3-RC-03, E1-RC-03
**排除的假设**: C3-RC-03: 表/索引膨胀致空间持续增长。通过 `SELECT pg_database_size('业务库名');` 检查数据库大小，发现增长平缓，与WAL目录的爆炸式增长不匹配。, E1-RC-03: 大事务致WAL日志量突增。检查 `pg_stat_activity` 和近期业务，未发现异常大的事务。且WAL积压是持续数天的线性增长，非突发。

### 根因确认 [T+20m]

手动执行归档脚本，检查失败原因。

**确认根因**: E1-RC-04
**证据**: 执行命令 `/opt/scripts/archive_wal.sh dummy_path dummy_file` 测试归档脚本，返回错误 `Permission denied`。检查脚本内容，发现其尝试将WAL文件复制到远程NFS挂载点 `/mnt/backup_wal`。检查该挂载点，发现其权限近期被修改，数据库运行用户 `omm` 对该目录已无写权限。因此，归档命令因权限不足长期执行失败，导致WAL无法清理。

### 修复措施

修复归档命令的权限问题，并清理积压的WAL文件。

**修复操作**:

- 1. 协调存储管理员，恢复 `/mnt/backup_wal` 目录对 `omm` 用户的写权限。
- 2. 手动执行归档脚本测试，确认成功。
- 3. 数据库归档进程会自动开始清理旧的WAL文件。为快速释放空间，在确认备库同步正常后，可执行 `gs_ctl checkpoint` 强制创建检查点并推进WAL清理点。
- 4. 监控 `pg_stat_archiver` 视图，确认 `failed_count` 不再增长，`last_archived_time` 更新为当前时间。
- 5. 设置更严格的归档失败监控告警。
