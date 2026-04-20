# 因备份磁盘满导致归档失败，进而引发主备复制延迟持续升高

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `E2-RC-01_EP-REP_L2` |
| 生成模式 | direct |
| 根因 | E2-RC-01 — 备份目标路径磁盘空间不足 |
| 表象入口 | OB-034 — 主备复制延迟持续升高 |
| 入口组 | EP-REP |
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

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| E2-RC-01 | RC | 备份目标路径磁盘空间不足 | root_cause |
| OB-037 | OB | 归档命令执行失败 | intermediate |
| OB-025 | OB | WAL目录大小异常增长 | intermediate |
| OB-034 | OB | 主备复制延迟持续升高 | surface |

### 因果边

- **E2-RC-01** → **OB-037**: 数据库配置的归档命令（archive_command）尝试将WAL日志复制到备份目标路径，但目标路径磁盘空间已满，导致归档命令执行失败并返回非零退出码。
- **OB-037** → **OB-025**: 归档命令持续失败，导致已切换的WAL日志文件无法被成功归档并删除。根据GaussDB的WAL管理机制，未归档的WAL日志会一直保留在pg_xlog（或pg_wal）目录下，导致该目录大小持续异常增长。
- **OB-025** → **OB-034**: 主库的WAL目录空间被未归档的日志占满，导致新的WAL日志无法写入。这阻塞了所有需要写入WAL的事务，包括主备复制所需的WAL发送进程。备库无法接收到新的WAL日志，其回放位置（replay_lsn）与主库的发送位置（sent_lsn）差距持续拉大，表现为复制延迟持续升高。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发告警，显示主备复制延迟（replay_lag）持续升高，已超过10分钟。告警级别为严重。

**观察到的现象**: OB-034

### 排查过程 [T+5m]

DBA登录主库，首先检查主备复制状态。使用gsql连接到主库，查询复制相关的系统视图。

**观察到的现象**: OB-034

**执行的命令**:

```sql
gsql -d postgres -c "SELECT pid, state, sender_sent_location, receiver_replay_location, sync_state FROM pg_stat_get_wal_senders();"
```

```sql
gsql -d postgres -c "SELECT pg_size_pretty(pg_xlog_location_diff(sender_sent_location, receiver_replay_location)) AS replication_lag FROM pg_stat_get_wal_senders();"
```

```sql
gsql -d postgres -c "SELECT * FROM dbe_perf.replication_stat;"
```

**关键发现**: 查询显示备库的replay_lsn远落后于主库的sent_lsn，延迟量持续增加。WAL发送进程状态为‘streaming’，但备库回放位置长时间未更新。

**考虑的假设**: E1-RC-01, E1-RC-02, E1-RC-03
**排除的假设**: E1-RC-01 (网络带宽不足): 检查网络监控，带宽使用率正常，无丢包。, E1-RC-02 (备库I/O能力不足): 检查备库磁盘I/O监控，await和utilization指标正常。, E1-RC-03 (大事务): 查询当前活动事务，未发现运行时间超长或产生大量WAL的事务。

### 根因确认 [T+15m]

排除备库和网络问题后，将排查重点转向主库的WAL生成与归档环节。检查主库WAL目录和归档状态。

**确认根因**: E2-RC-01
**证据**: 1. 执行命令 `df -h /backup` 发现备份目标路径使用率为100%。
2. 检查主库pg_log日志，发现大量 `‘archive command failed with exit code 1’` 错误，对应 `OB-037`。
3. 执行命令 `du -sh $PGDATA/pg_xlog` 发现WAL目录大小异常巨大（例如超过100GB），远超正常水平，对应 `OB-025`。
4. 综合判断：备份路径磁盘空间不足（E2-RC-01）导致归档命令失败（OB-037），进而导致WAL无法归档和清理，目录膨胀（OB-025），最终阻塞新WAL写入，引发主备复制延迟（OB-034）。

### 修复措施

清理备份目标路径磁盘空间，恢复归档功能，并设置磁盘空间监控告警。

**修复操作**:

- 登录备份服务器，清理/backup/wal_archive目录下的历史归档日志文件，释放磁盘空间。
- 确认磁盘空间释放后，手动触发一次WAL归档以验证功能恢复：`gsql -d postgres -c ‘SELECT pg_switch_xlog();’`。
- 观察主库pg_log，确认归档命令执行成功，不再报错。
- 观察 `pg_stat_archiver` 视图，确认 `last_failed_time` 为空，`last_archived_time` 更新。
- 监控主备复制延迟，确认延迟开始下降并最终恢复正常。
- 在备份服务器上配置磁盘使用率监控告警，阈值设置为85%。
