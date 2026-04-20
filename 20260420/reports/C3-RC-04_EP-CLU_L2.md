# 备份文件堆积致磁盘满，引发主库归档失败与集群不可用

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `C3-RC-04_EP-CLU_L2` |
| 生成模式 | direct |
| 根因 | C3-RC-04 — 备份文件未定期清理 |
| 表象入口 | OB-041 — 集群进入不可用状态 |
| 入口组 | EP-CLU |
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
  - `archive_command` = `cp %p /backup/wal_archive/%f`
  - `max_size_for_xlog_prune` = `64GB`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| C3-RC-04 | RC | 备份文件未定期清理 | root_cause |
| OB-024 | OB | 磁盘使用率超过阈值 | intermediate |
| OB-037 | OB | 归档命令执行失败 | intermediate |
| OB-041 | OB | 集群进入不可用状态 | surface |

### 因果边

- **C3-RC-04** → **OB-024**: 备份文件（物理备份、逻辑备份、WAL归档备份）未按策略清理，持续占用磁盘空间，导致数据盘使用率不断攀升直至超过告警阈值（如95%）。
- **OB-024** → **OB-037**: 数据盘空间耗尽后，数据库进程尝试执行WAL归档命令（如cp, scp）时，因目标路径或临时路径无剩余空间，导致归档命令执行失败，返回非零退出码。
- **OB-037** → **OB-041**: 在GaussDB主备模式下，WAL归档失败会阻塞主库的WAL日志回收。当未归档的WAL日志积累到`max_size_for_xlog_prune`（或类似机制）阈值时，主库为防止数据丢失，会主动停止服务，导致整个集群进入不可用状态。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发集群状态告警，显示数据库主节点状态为“不可用”（Down）。通过gs_ctl query命令确认主库进程已停止，备库处于等待恢复状态，业务连接全部中断。

**观察到的现象**: OB-041

### 排查过程 [T+5m]

登录主库服务器，首先检查数据库日志（`/gaussdb/data/pg_log/postgresql-*.log`）。发现大量`ERROR`日志，内容为“archive command failed with exit code 1”。随后日志中出现“WARNING: could not archive file... No space left on device”，紧接着是“FATAL: the xlog prune size exceeds the limit, database will be shutdown”。这表明归档失败最终导致了数据库关闭。

**观察到的现象**: OB-037, OB-041

**执行的命令**:

```sql
tail -100 /gaussdb/data/pg_log/postgresql-$(date +%Y-%m-%d).log
```

```sql
gs_ctl query -D /gaussdb/data
```

**关键发现**: 数据库日志明确显示归档命令因“No space left on device”失败，并因此触发了数据库关闭。

**考虑的假设**: C3-RC-01, C3-RC-06
**排除的假设**: C3-RC-01：检查`pg_stat_archiver`视图，发现`last_failed_time`很近，但`last_archived_time`也很近，归档进程本身并未长期阻塞，是单次命令执行失败。, C3-RC-06：检查主备复制状态`select * from pg_stat_get_wal_senders();`，备库`replay_lsn`与主库`flush_lsn`几乎一致，复制延迟极小，排除因备库延迟导致WAL堆积。

### 根因确认 [T+15m]

既然错误是磁盘空间不足，使用`df -h`命令检查备份目录所在磁盘。发现`/backup`分区使用率100%。进一步使用`du -sh /backup/*`和`ls -lht /backup/wal_archive/`排查，发现除了近期的WAL归档文件，还存在大量数月前的完整物理备份文件（由`gs_basebackup`生成）和逻辑备份文件（由`gs_dump`生成），这些文件均未被清理。检查备份策略文档，确认应有定期清理旧备份的脚本，但该脚本因crontab配置错误已停止运行超过三个月。

**执行的命令**:

```sql
df -h /backup
```

```sql
du -sh /backup/*
```

```sql
ls -lht /backup/wal_archive/ | head -20
```

```sql
crontab -l | grep -i cleanup
```

**确认根因**: C3-RC-04
**证据**: 1. `/backup`分区使用率100%。2. 目录中存在大量历史备份文件，时间戳远超过保留策略（如超过30天）。3. 用于清理旧备份的cron任务不存在或已失效。这直接证明了根因是备份文件未定期清理，耗尽了磁盘空间。

### 修复措施

紧急清理过期备份文件以释放空间，恢复数据库服务，并修复备份清理策略。

**修复操作**:

- 紧急操作：手动删除`/backup`目录下超过保留期限的备份文件（如`find /backup -name "*.tar" -mtime +30 -delete`），确保磁盘使用率降至安全水位（如80%以下）。
- 启动数据库：使用`gs_ctl start -D /gaussdb/data -M primary`启动主库。
- 验证恢复：使用`gsql`连接数据库，执行简单查询验证服务正常；检查`pg_stat_archiver`视图确认归档恢复成功。
- 根本解决：修复crontab中的备份清理脚本配置，并添加磁盘空间监控告警，确保备份目录空间使用率超过85%时及时告警。
