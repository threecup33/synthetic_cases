# 运维账号权限不足导致归档失败，进而引发主库磁盘空间耗尽

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `E3-RC-05_EP-DSK_L1` |
| 生成模式 | direct |
| 根因 | E3-RC-05 — 运维账号权限不足 |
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
  - `wal_keep_segments` = `1024`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| E3-RC-05 | RC | 运维账号权限不足 | root_cause |
| OB-037 | OB | 归档命令执行失败 | intermediate |
| OB-024 | OB | 磁盘使用率超过阈值 | surface |

### 因果边

- **E3-RC-05** → **OB-037**: 运维人员使用权限不足的账号（如仅有数据库连接权限，无操作系统特定目录写权限）配置或执行WAL归档命令（archive_command）。当数据库尝试归档WAL日志时，操作系统因权限不足拒绝写入归档目录，导致归档命令持续失败。
- **OB-037** → **OB-024**: 归档命令持续失败导致已写满的WAL日志文件（pg_xlog或pg_wal目录下）无法被成功归档并清理。数据库主节点会持续保留这些WAL文件，以防备库需要。随着数据库持续运行产生新的WAL，WAL目录占用的磁盘空间不断增长，最终触发磁盘使用率告警。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发告警，显示数据库主节点（Primary）的 `/data` 分区磁盘使用率已达到95%，超过90%的告警阈值。告警信息显示空间增长主要来自数据库数据目录。

**观察到的现象**: OB-024

### 排查过程 [T+10m]

DBA登录主节点，首先检查数据库整体和各库表空间使用情况，发现数据库总大小正常，但WAL目录（`pg_xlog`）异常巨大。进一步检查归档状态和日志。

**观察到的现象**: OB-037, OB-024

**执行的命令**:

```sql
df -h /data
```

```sql
du -sh /data/gaussdb/data/db1/pg_xlog/
```

```sql
gsql -p 26000 -d postgres -c "SELECT * FROM pg_stat_archiver;"
```

```sql
tail -100 /data/gaussdb/data/db1/pg_log/postgresql-*.log | grep -i archive
```

```sql
ls -la /archive/
```

**关键发现**: 1. `pg_xlog` 目录占用超过200GB。2. `pg_stat_archiver` 视图显示 `last_failed_time` 持续更新，`last_failed_wal` 有值，`failed_count` 很高，而 `last_archived_wal` 和 `last_archived_time` 很久未更新。3. 数据库日志中频繁出现 `‘cp: cannot create regular file '/archive/0000000100000001000000DE': Permission denied’` 错误。4. 归档目标目录 `/archive` 存在，但目录下文件很少且最近修改时间是很久以前。

**考虑的假设**: C3-RC-01, E1-RC-04
**排除的假设**: C3-RC-01 (归档进程长期阻塞致WAL无法释放)：检查发现归档进程（archiver）本身是活跃的，但命令执行失败，并非进程阻塞。, E1-RC-04 (归档命令长期失败)：这是观察到的现象（OB-037），但需要找到其背后的根因。

### 根因确认 [T+25m]

聚焦于归档命令执行失败的原因。检查归档命令配置和执行环境。

**确认根因**: E3-RC-05
**证据**: 1. 使用 `gsql` 确认 `archive_command` 配置为 `‘cp %p /archive/%f’`。2. 切换到运行数据库的操作系统用户（例如 `omm`），手动执行归档命令模拟：`sudo -u omm cp /data/gaussdb/data/db1/pg_xlog/0000000100000001000000DE /archive/`，同样收到 ‘Permission denied’ 错误。3. 检查 `/archive` 目录权限：`ls -ld /archive` 显示属主为 `root`，属组为 `root`，权限为 `drwxr-xr-x`。数据库进程运行用户 `omm` 对该目录只有读和执行权限，没有写权限，因此无法创建文件。确认近期有运维人员使用非 `root` 账号（但具有 `sudo` 权限）修改过归档目录或配置，但未正确设置目录权限给数据库用户。

### 修复措施

修正归档目录权限，并手动清理积压的WAL日志（在确认备库同步正常后）。

**修复操作**:

- 使用 root 账号修正归档目录权限和属主：`chown omm:dbgrp /archive && chmod 750 /archive`。
- 观察数据库日志，确认归档命令开始成功执行，`pg_stat_archiver` 的 `failed_count` 停止增长，`last_archived_wal` 开始推进。
- 在确认备库 `pg_stat_replication` 中 `replay_lsn` 已追平后，使用 `gsql` 执行 `checkpoint;` 并手动使用 `pg_archivecleanup` 清理早于当前备库回放点的WAL文件（需谨慎操作）。
- 制定运维规范，要求涉及文件系统路径的配置变更，必须验证运行数据库的操作系统用户具有相应权限。
