# 归档进程阻塞导致主库磁盘空间耗尽

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `C3-RC-01_EP-DSK_L1` |
| 生成模式 | direct |
| 根因 | C3-RC-01 — 归档进程长期阻塞致WAL无法释放 |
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
  - `archive_command` = `cp %p /backup/archive/%f`
  - `wal_keep_segments` = `1024`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| C3-RC-01 | RC | 归档进程长期阻塞致WAL无法释放 | root_cause |
| OB-025 | OB | WAL目录大小异常增长 | intermediate |
| OB-024 | OB | 磁盘使用率超过阈值 | surface |

### 因果边

- **C3-RC-01** → **OB-025**: 归档进程（archiver）因目标存储空间不足或网络中断而长期阻塞，无法成功执行归档命令。这导致主库的WAL日志文件（pg_xlog目录）无法被及时清理，因为GaussDB/openGauss的WAL日志回收依赖于成功的归档（如果配置了归档）。
- **OB-025** → **OB-024**: WAL目录（pg_xlog）持续积累未归档的日志文件，其大小快速增长，最终占用了数据库主数据盘的大量空间，导致磁盘使用率超过告警阈值。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发告警，显示数据库主节点（Primary）的数据盘使用率已达到95%，超过设定的90%阈值。

**观察到的现象**: OB-024

### 排查过程 [T+5m]

DBA登录主节点，首先检查数据库整体和各目录的空间使用情况，以定位空间增长最快的源头。

**观察到的现象**: OB-025

**执行的命令**:

```sql
df -h /data
```

```sql
du -sh /data/gaussdb/data/pg_xlog
```

```sql
du -sh /data/gaussdb/data/base/* | sort -rh | head -10
```

**关键发现**: 发现 /data/gaussdb/data/pg_xlog 目录占用超过200GB，而数据库总大小（pg_database_size）增长正常。这表明WAL日志文件异常堆积。

**考虑的假设**: C3-RC-03, C3-RC-06, C3-RC-01
**排除的假设**: C3-RC-03：检查pg_stat_user_tables的n_dead_tup和n_live_tup比例，未发现异常膨胀的表。C3-RC-06：检查主备复制状态，备库同步正常，replay_lsn与sent_lsn差距很小，排除因复制延迟导致的WAL保留。

### 根因确认 [T+15m]

深入检查WAL归档状态和归档进程。

**确认根因**: C3-RC-01
**证据**: 1. 使用gsql连接数据库，查询归档状态：`SELECT * FROM pg_stat_archiver;`。发现last_failed_time为当前时间，last_failed_wal文件存在，且failed_count持续增加，last_archived_wal时间戳远落后于当前时间。
2. 检查归档目标目录 `/backup/archive`，发现该目录所在分区已满（100%）。
3. 检查postgresql.conf，确认archive_command配置为 `cp %p /backup/archive/%f`。由于目标目录无空间，cp命令执行失败，导致归档进程阻塞，WAL日志无法被清理。

### 修复措施

清理归档目标目录空间，恢复归档进程，并清理积压的WAL日志。

**修复操作**:

- 1. 清理或扩容 `/backup/archive` 目录所在分区的空间。
- 2. 手动执行一次归档命令测试：`cp $(pg_xlogdump --latest) /backup/archive/test` 确认成功。
- 3. 重启gaussdb进程（或发送SIGUSR1信号给archiver进程）以重新触发归档。观察到pg_stat_archiver中的last_archived_wal开始推进。
- 4. 观察pg_xlog目录，确认旧的WAL日志文件被逐步清理，磁盘使用率下降。
- 5. 长期措施：优化归档策略，增加归档目录空间监控，或配置多个归档路径。
