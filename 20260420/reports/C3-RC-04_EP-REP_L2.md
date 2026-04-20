# 备份文件积压致磁盘满，归档失败引发主备复制延迟

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `C3-RC-04_EP-REP_L2` |
| 生成模式 | direct |
| 根因 | C3-RC-04 — 备份文件未定期清理 |
| 表象入口 | OB-034 — 主备复制延迟持续升高 |
| 入口组 | EP-REP |
| 复杂度等级 | L2 (score=5) |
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
  - `archive_command` = `cp %p /data/backups/wal_archive/%f`
  - `wal_keep_segments` = `1024`
  - `data_directory` = `/data/openGauss/data`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| C3-RC-04 | RC | 备份文件未定期清理 | root_cause |
| OB-024 | OB | 磁盘使用率超过阈值 | intermediate |
| OB-037 | OB | 归档命令执行失败 | intermediate |
| OB-034 | OB | 主备复制延迟持续升高 | surface |

### 因果边

- **C3-RC-04** → **OB-024**: 定期物理备份（gs_basebackup）产生的全量备份文件和历史WAL归档备份文件未被清理策略覆盖，持续累积在数据盘，最终导致磁盘使用率超过90%的告警阈值。
- **OB-024** → **OB-037**: 磁盘使用率过高导致文件系统剩余空间不足。当数据库尝试执行配置的归档命令（如cp或rsync到本地目录）时，由于目标磁盘空间不足，命令执行失败并返回错误码。
- **OB-037** → **OB-034**: 归档命令持续失败，导致主库产生的WAL日志无法被成功归档。根据WAL保留策略（wal_keep_segments或replication_slot），主库必须保留这些未归档的WAL日志以备备库拉取。当备库因网络或自身I/O问题短暂落后，需要拉取较旧的WAL时，如果主库因归档失败已将其删除，备库将无法获取所需WAL，复制进程（WAL receiver）会等待主库重新发送，从而造成复制延迟持续升高且无法自动恢复。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发告警，显示备库的复制延迟（replay_lag）持续增长，已超过5分钟，并且延迟曲线无收敛趋势。同时，应用侧反馈从备库读取的数据明显滞后。

**观察到的现象**: OB-034

### 排查过程 [T+10m]

登录主库，首先检查复制状态和WAL发送情况。发现备库的`replay_lsn`明显落后于主库的`flush_lsn`。检查主库`pg_stat_replication`视图，发现WAL sender状态正常，但`sent_lsn`与`flush_lsn`的差距也在缓慢拉大。接着检查主库的归档状态和磁盘空间。

**观察到的现象**: OB-034, OB-037, OB-024

**执行的命令**:

```sql
gsql -d postgres -c "SELECT pid, application_name, client_addr, state, sent_lsn, write_lsn, flush_lsn, replay_lsn FROM pg_stat_replication;"
```

```sql
gsql -d postgres -c "SELECT pg_current_wal_lsn(), pg_wal_lsn_diff(pg_current_wal_lsn(), replay_lsn) AS replay_lag_bytes FROM pg_stat_replication;"
```

```sql
gsql -d postgres -c "SELECT name, setting FROM pg_settings WHERE name LIKE '%archive%';"
```

```sql
tail -n 20 /data/openGauss/data/pg_log/postgresql-*.log | grep -i archive
```

```sql
df -h /data
```

**关键发现**: 1. 备库`replay_lsn`落后约500MB。2. 主库`archive_command`配置为复制到`/data/backups/wal_archive/`。3. 数据库日志中出现大量“archive command failed with exit code 1”错误。4. `/data`分区使用率已达98%。

**考虑的假设**: E1-RC-01, E1-RC-02, C3-RC-06
**排除的假设**: E1-RC-01 (网络带宽不足致同步延迟)：检查主备间网络带宽使用率正常，ping延迟无异常，排除。, E1-RC-02 (备库I/O能力不足)：检查备库`dbe_perf.session_iostat`，未发现高I/O等待，且备库CPU/磁盘负载正常，排除。, C3-RC-06 (主备复制延迟致主库保留WAL无法回收)：这是当前现象的结果，而非原因。需要找到导致归档失败和WAL保留的更深层原因。

### 根因确认 [T+25m]

聚焦于`/data`分区空间满的问题。进一步分析`/data`目录下的大文件。发现除了数据库数据目录外，`/data/backups`目录体积异常庞大。该目录存放了历史全量备份和WAL归档。检查备份策略和清理记录。

**执行的命令**:

```sql
du -sh /data/* | sort -rh
```

```sql
ls -lh /data/backups/ | tail -20
```

```sql
find /data/backups -type f -name "base_backup_*" -mtime +30 | wc -l
```

```sql
crontab -l | grep -i backup
```

**确认根因**: C3-RC-04
**证据**: 1. `/data/backups`目录占用超过300GB，是空间的主要消耗者。2. 目录中存在大量超过30天的全量备份文件（`base_backup_*`）和WAL归档文件。3. 检查定时任务（crontab），发现虽然有备份脚本，但脚本中或脚本调用的策略里缺少自动清理过期备份文件的逻辑，导致文件只增不减。磁盘空间被备份文件耗尽，进而导致归档命令因目标路径空间不足而失败，最终引发复制延迟。

### 修复措施

立即清理过期备份文件以释放磁盘空间，修复备份脚本，并验证复制恢复。

**修复操作**:

- 紧急清理：评估后，手动删除30天前的全量备份文件和对应的过期WAL归档文件：`find /data/backups -type f -name 'base_backup_*' -mtime +30 -delete` 和 `find /data/backups/wal_archive -type f -mtime +15 -delete`。
- 释放空间后，观察数据库日志，归档命令自动恢复成功，不再报错。
- 监控主备复制延迟，观察到`replay_lag`开始快速下降，几分钟内恢复正常。
- 根本解决：修改自动化备份脚本，在每次执行新备份前，根据保留策略（如保留最近7次全备和14天WAL）自动清理旧文件。并添加磁盘空间监控告警，阈值设置为85%。
