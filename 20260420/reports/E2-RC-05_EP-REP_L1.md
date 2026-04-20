# 归档目标磁盘满导致备份失败并引发主备复制延迟

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `E2-RC-05_EP-REP_L1` |
| 生成模式 | direct |
| 根因 | E2-RC-05 — WAL归档失败致备份不完整 |
| 表象入口 | OB-034 — 主备复制延迟持续升高 |
| 入口组 | EP-REP |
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
  - `archive_command` = `cp %p /backup/archive_wal/%f`
  - `wal_keep_segments` = `1024`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| E2-RC-05 | RC | WAL归档失败致备份不完整 | root_cause |
| OB-037 | OB | 归档命令执行失败 | intermediate |
| OB-034 | OB | 主备复制延迟持续升高 | surface |

### 因果边

- **E2-RC-05** → **OB-037**: 由于归档目标存储空间不足，配置的归档命令（例如 `archive_command = 'cp %p /archive/%f'`）在尝试复制WAL段文件时因磁盘满而执行失败，返回非零退出码。
- **OB-037** → **OB-034**: 归档命令持续失败导致主库无法清理旧的WAL日志文件。主库的`pg_wal`目录空间被占满，WAL发送进程（WAL sender）因无法写入新的WAL位置信息而阻塞，进而中断了向备库的WAL流传输，导致备库的`replay_lsn`持续落后于主库的`sent_lsn`，复制延迟不断升高。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发告警，显示备库的复制延迟（replay lag）持续升高，已超过10分钟。同时，备份任务执行失败告警被触发。

**观察到的现象**: OB-034

### 排查过程 [T+5m]

DBA首先登录主库，检查主备复制状态和WAL归档情况。

**观察到的现象**: OB-034, OB-037, OB-024

**执行的命令**:

```sql
gsql -d postgres -c "SELECT pid, state, sent_location, write_location, replay_location, sync_state FROM pg_stat_replication;"
```

```sql
gsql -d postgres -c "SELECT * FROM pg_stat_archiver;"
```

```sql
du -sh /backup/archive_wal/
```

```sql
df -h /backup
```

**关键发现**: 1. `pg_stat_replication`显示备库的`replay_location`远落后于`sent_location`，且`sent_location`长时间未更新。2. `pg_stat_archiver`视图显示`last_failed_wal`和`last_failed_time`字段有值，`last_archived_wal`的LSN位置已停滞。3. `/backup`分区使用率为100%。4. `/backup/archive_wal/`目录下WAL文件数量远超`wal_keep_segments`配置。

**考虑的假设**: E1-RC-01, E1-RC-02, E2-RC-05
**排除的假设**: E1-RC-01 (网络带宽不足致同步延迟)：通过`ping`和`iftop`检查主备网络，未发现带宽瓶颈或丢包。, E1-RC-02 (备库I/O能力不足)：检查备库`iostat`，磁盘util和await值正常，排除备库自身I/O问题。

### 根因确认 [T+15m]

结合归档失败和磁盘满的观察，确认根因。进一步检查主库`pg_wal`目录和数据库日志。

**确认根因**: E2-RC-05
**证据**: 1. 主库`pg_log`日志中持续出现错误：`‘cp’ command failed with exit code 1`，对应归档命令执行失败。2. 执行`gs_basebackup`进行物理备份时也因无法归档必要的WAL日志而失败，报错提示需要LSN xxx的WAL文件，但该文件因归档失败已被覆盖。3. 清理`/backup/archive_wal/`目录释放空间后，手动执行归档命令成功，随后观察到`pg_stat_archiver`状态恢复，主备复制延迟开始下降。这证实了归档失败是初始原因，并连锁导致了备份失败和复制延迟。

### 修复措施

清理归档目录，恢复归档功能，并设置归档目录空间监控。

**修复操作**:

- 清理`/backup/archive_wal/`目录下过期的WAL归档文件，释放磁盘空间。
- 检查并确认归档命令恢复执行成功：`pg_stat_archiver.last_failed_wal`变为空。
- 观察主备复制延迟逐渐降为0。
- 重新执行`gs_basebackup -D /backup/full_backup_$(date +%Y%m%d) -h primary_host -p 5432`，备份成功完成。
- 为归档目录`/backup`添加磁盘使用率监控告警，阈值设置为85%。
