# 备份文件堆积致磁盘满，引发归档失败与主备延迟

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `C3-RC-04_EP-REP_L3` |
| 生成模式 | direct |
| 根因 | C3-RC-04 — 备份文件未定期清理 |
| 表象入口 | OB-034 — 主备复制延迟持续升高 |
| 入口组 | EP-REP |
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
  - `archive_command` = `cp %p /data/archive/%f`
  - `data_directory` = `/data/openGauss/data`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| C3-RC-04 | RC | 备份文件未定期清理 | root_cause |
| OB-024 | OB | 磁盘使用率超过阈值 | intermediate |
| OB-037 | OB | 归档命令执行失败 | intermediate |
| OB-025 | OB | WAL目录大小异常增长 | intermediate |
| OB-036 | OB | 备库replay_lsn落后于sent_lsn | intermediate |
| OB-034 | OB | 主备复制延迟持续升高 | surface |

### 因果边

- **C3-RC-04** → **OB-024**: 备份脚本未配置清理策略，导致备份目录（/data/backup）下累积了大量历史全量备份文件，占用了大量磁盘空间。
- **OB-024** → **OB-037**: 磁盘使用率超过95%，导致归档进程尝试将WAL日志归档到配置的归档目录（/data/archive）时，因目标磁盘空间不足而执行失败，返回错误码28（ENOSPC）。
- **OB-037** → **OB-025**: 归档命令持续失败，导致主库的pg_xlog（或pg_wal）目录下的WAL日志文件无法被成功归档和清理，只能被保留，目录大小持续增长。
- **OB-025** → **OB-036**: 主库WAL目录空间紧张，影响了WAL sender进程向备库发送WAL日志的效率，同时备库的WAL replay进程也可能因I/O等待而变慢，导致备库的replay_lsn增长落后于主库的sent_lsn。
- **OB-036** → **OB-034**: 备库replay_lsn持续落后于主库sent_lsn，且差距（sent_lsn - replay_lsn）随时间不断扩大，表现为监控系统采集到的复制延迟时间（replay_lag）持续升高。

## 误导假设

### 假设 1: C3-RC-01 — 归档进程长期阻塞致WAL无法释放

- 支持该假设的 OB: OB-025, OB-037
- 排除证据: 通过gsql连接主库，查询`pg_stat_archiver`视图，发现`last_failed_time`和`last_failed_wal`字段有值，且`last_failed_wal`与当前WAL段名接近，但`last_archived_time`为NULL。进一步检查归档日志，发现错误信息为`could not write to file "/data/archive/xxx": No space left on device`。这表明归档失败的直接原因是磁盘空间不足，而非归档进程本身被锁或其他资源阻塞。同时，检查`pg_stat_activity`未发现长时间持有AccessExclusiveLock阻塞归档的会话。

## 诊断过程

### 告警触发 [T+0m]

监控平台触发告警，显示主备复制延迟（replay_lag）持续升高，已超过5分钟，且延迟曲线呈上升趋势。同时收到备库WAL replay延迟的告警通知。

**观察到的现象**: OB-034

### 排查过程 [T+10m]

DBA首先登录备库，使用gsql检查复制状态。发现sent_lsn与replay_lsn差距较大且replay_lsn增长缓慢。怀疑主库WAL发送或备库回放有问题。检查主库WAL发送进程状态和网络。

**观察到的现象**: OB-036, OB-025, OB-024

**执行的命令**:

```sql
gsql -p 26000 -d postgres -c "select pid, state, sent_location, write_location, flush_location, replay_location from pg_stat_get_wal_senders();"
```

```sql
gsql -p 26000 -d postgres -c "select pg_current_xlog_location();"
```

```sql
ssh primary_node 'df -h /data'
```

```sql
ssh primary_node 'du -sh /data/openGauss/data/pg_xlog'
```

**关键发现**: 备库查询显示WAL sender进程状态为`streaming`，但sent_location远大于备库的replay_location。主库`pg_xlog`目录大小异常，达到50GB（正常应小于10GB）。主库`/data`分区使用率高达98%。

**考虑的假设**: C3-RC-01, C3-RC-04, E1-RC-01
**排除的假设**: C3-RC-01：检查归档进程状态和日志后，发现失败原因为磁盘空间不足，而非进程阻塞。

### 根因确认 [T+25m]

定位到磁盘空间不足是根本诱因。进一步排查`/data`分区下占用空间最大的目录。发现`/data/backup`目录下存在大量以日期命名的`.tar.gz`备份文件，时间跨度超过半年，总大小超过300GB。检查备份脚本和计划任务，发现脚本只负责备份，没有自动清理过期备份的逻辑。

**执行的命令**:

```sql
ssh primary_node 'du -sh /data/* | sort -rh | head -10'
```

```sql
ssh primary_node 'ls -lh /data/backup | wc -l'
```

```sql
ssh primary_node 'crontab -l'
```

```sql
cat /opt/scripts/db_backup.sh
```

**确认根因**: C3-RC-04
**证据**: 1. `/data/backup`目录占用超过300GB空间，是`/data`分区使用率98%的主要原因。2. 备份脚本`/opt/scripts/db_backup.sh`中只有`gs_basebackup`命令，没有`find ... -mtime +N -delete`之类的清理命令。3. Crontab中只有备份任务，没有独立的清理任务。磁盘满导致归档失败（OB-037），进而引发WAL堆积（OB-025）和复制延迟（OB-034）。

### 修复措施

紧急清理过期备份文件以释放磁盘空间，修复备份脚本，并验证归档和复制恢复正常。

**修复操作**:

- 在主库上，手动删除`/data/backup`目录下30天前的备份文件：`find /data/backup -name "*.tar.gz" -mtime +30 -delete`。
- 磁盘使用率下降至70%后，观察归档进程：`tail -f /data/openGauss/data/pg_log/postgresql-*.log | grep archive`，确认归档命令开始成功执行。
- 修改备份脚本`db_backup.sh`，在备份命令后添加自动清理逻辑，例如保留最近30天的备份。
- 监控主备延迟，确认`replay_lag`逐渐下降并稳定在秒级。
