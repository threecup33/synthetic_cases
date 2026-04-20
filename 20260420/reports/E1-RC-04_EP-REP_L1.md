# 归档命令失败导致主备复制延迟持续升高

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `E1-RC-04_EP-REP_L1` |
| 生成模式 | direct |
| 根因 | E1-RC-04 — 归档命令长期失败 |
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
  - `archive_command` = `gs_tar -zcf /mnt/backup/archive/%f.gz %p`
  - `wal_keep_segments` = `1024`
  - `max_size_for_xlog_prune` = `0`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| E1-RC-04 | RC | 归档命令长期失败 | root_cause |
| OB-037 | OB | 归档命令执行失败 | intermediate |
| OB-034 | OB | 主备复制延迟持续升高 | surface |

### 因果边

- **E1-RC-04** → **OB-037**: 配置的归档命令（archive_command）因目标存储空间满或网络中断而持续执行失败，导致WAL日志无法被成功归档。
- **OB-037** → **OB-034**: 归档失败导致主库无法回收旧的WAL日志，WAL目录持续增长。当备库回放速度较慢时，主库需要保留大量WAL日志以满足备库同步需求，这会阻塞主库的检查点推进，进而影响主库向备库发送WAL的效率和稳定性，最终表现为备库的复制延迟持续升高。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发告警，显示备库的复制延迟（replay_lag）持续升高，已超过30分钟，且延迟趋势无收敛迹象。

**观察到的现象**: OB-034

### 排查过程 [T+5m]

DBA登录主库，首先检查主备复制状态和网络连通性。

**观察到的现象**: OB-034

**执行的命令**:

```sql
gsql -d postgres -c "SELECT pid, state, sender_sent_location, receiver_replay_location, sync_state FROM pg_stat_replication;"
```

```sql
gsql -d postgres -c "SELECT * FROM dbe_perf.replication_slots;"
```

```sql
ping -c 3 <standby_ip>
```

**关键发现**: pg_stat_replication显示sender_sent_location与receiver_replay_location差距持续拉大，备库状态为'streaming'。网络ping测试正常。初步排除网络中断和备库进程异常。

**考虑的假设**: E1-RC-01, E1-RC-02
**排除的假设**: E, 1, -, R, C, -, 0, 1, （, 网, 络, 带, 宽, 不, 足, ）, ：, 网, 络, 测, 试, 正, 常, ，, 且, 近, 期, 无, 大, 量, 数, 据, 迁, 移, 任, 务, 。, E, 1, -, R, C, -, 0, 2, （, 备, 库, I, /, O, 能, 力, 不, 足, ）, ：, 检, 查, 备, 库, 磁, 盘, I, /, O, 监, 控, ，, 未, 发, 现, 持, 续, 高, 负, 载, 。

### 根因确认 [T+15m]

进一步检查主库WAL日志管理和归档状态。

**确认根因**: E1-RC-04
**证据**: 1. 执行 `gsql -d postgres -c "SELECT * FROM pg_stat_archiver;"`，发现 `last_failed_time` 为最近时间，`last_failed_wal` 不为空，且 `failed_count` 数值很高，表明归档命令长期执行失败。
2. 检查归档目标目录：`df -h /mnt/backup` 显示磁盘使用率为100%。
3. 检查WAL目录大小：`du -sh /gaussdb/data/db1/pg_xlog` 发现目录异常巨大，远超正常范围。
4. 由于 `archive_command` 失败且 `wal_keep_segments` 和 `max_size_for_xlog_prune` 的配置导致主库无法主动清理未归档的WAL，主库必须保留所有WAL以备备库拉取，这加剧了WAL目录膨胀并影响了复制流效率。

### 修复措施

清理归档目标磁盘空间，恢复归档，并观察复制延迟。

**修复操作**:

- 清理/mnt/backup目录下的过期备份文件，释放磁盘空间。
- 手动执行归档命令测试：`gs_tar -zcf /mnt/backup/archive/test.gz /gaussdb/data/db1/pg_xlog/000000010000000000000001`，确认命令可成功执行。
- 系统自动重试失败的归档命令（归档进程会周期性重试）。
- 观察 `pg_stat_archiver` 视图，确认 `last_archived_time` 更新，`failed_count` 停止增长。
- 监控备库复制延迟，延迟开始下降并逐渐恢复正常。
- 后续优化：设置归档目录磁盘空间监控告警，并定期清理过期归档文件。
