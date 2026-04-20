# 备份磁盘满导致归档失败，进而引发主备复制延迟

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `E2-RC-01_EP-REP_L1` |
| 生成模式 | direct |
| 根因 | E2-RC-01 — 备份目标路径磁盘空间不足 |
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
  - `archive_command` = `gs_basebackup -D /backup/archive/%f -h 127.0.0.1 -p 15400 --xlog-method=stream --target-gp-dbid=1 --slot=archive_slot`
  - `wal_keep_segments` = `0`
  - `max_wal_size` = `64GB`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| E2-RC-01 | RC | 备份目标路径磁盘空间不足 | root_cause |
| OB-037 | OB | 归档命令执行失败 | intermediate |
| OB-034 | OB | 主备复制延迟持续升高 | surface |

### 因果边

- **E2-RC-01** → **OB-037**: 备份目标路径磁盘空间不足，导致通过 `archive_command` 执行的归档进程（如 `gs_basebackup` 或 `cp` 命令）因无法写入文件而失败，返回非零退出码。
- **OB-037** → **OB-034**: 归档命令持续失败，导致主库无法清理已发送给备库的旧WAL日志文件。主库的 `pg_wal` 目录持续增长，当达到 `max_wal_size` 阈值时，主库会暂停新的WAL写入，等待旧的WAL被归档清理，这直接阻塞了主库向备库发送新的WAL数据，导致备库的 `replay_lsn` 与主库的 `sent_lsn` 差距持续拉大。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发告警，显示备库的复制延迟（replay lag）持续升高，已超过10分钟。同时，数据库日志中出现关于WAL归档的警告信息。

**观察到的现象**: OB-034

### 排查过程 [T+5m]

DBA登录主库，首先检查主备复制状态和WAL发送情况。

**观察到的现象**: OB-037

**执行的命令**:

```sql
gsql -p 15400 -c "SELECT pid, state, sent_lsn, write_lsn, flush_lsn, replay_lsn FROM pg_stat_get_wal_senders();"
```

```sql
gsql -p 15400 -c "SELECT * FROM pg_stat_archiver;"
```

```sql
tail -100 /gaussdb/data/db1/pg_log/postgresql-*.log | grep -E '(archive|ERROR)'
```

**关键发现**: `pg_stat_get_wal_senders` 显示备库的 `replay_lsn` 远落后于主库的 `sent_lsn`，且差距在扩大。`pg_stat_archiver` 视图显示 `last_failed_time` 和 `last_failed_wal` 字段有值，`failed_count` 在持续增加，表明归档命令最近一直在失败。数据库日志中频繁出现 "archive command failed with exit code 1" 的错误。

**考虑的假设**: E1-RC-01, E1-RC-02, E2-RC-01
**排除的假设**: E1-RC-01 (网络带宽不足致同步延迟): 检查网络监控和备库 `pg_stat_get_wal_receiver`，未发现网络带宽瓶颈或异常丢包。, E1-RC-02 (备库I/O能力不足): 检查备库的磁盘I/O监控和 `pg_stat_bgwriter`，I/O负载正常，无排队现象。归档失败发生在主库端，问题源头指向主库的归档进程。

### 根因确认 [T+15m]

聚焦于归档失败的原因。手动执行归档命令进行测试，并检查备份目标路径。

**确认根因**: E2-RC-01
**证据**: 1. 手动执行配置的 `archive_command` 中的 `gs_basebackup` 命令，命令迅速失败，报错信息为 "could not write to file \"/backup/archive/0000000100000001000000F1\": No space left on device"。
2. 执行 `df -h /backup` 命令，发现 `/backup` 文件系统使用率为100%。
3. 检查 `pg_wal` 目录大小 `du -sh /gaussdb/data/db1/pg_wal`，发现其大小已接近 `max_wal_size` 配置的64GB，因为旧的WAL文件无法被归档清理。这直接证实了根因是备份目标路径磁盘空间不足，导致归档失败，进而阻塞了WAL的循环使用和主备复制流。

### 修复措施

清理备份磁盘空间，恢复归档，使主备复制延迟恢复正常。

**修复操作**:

- 登录备份服务器，清理 `/backup/archive/` 目录下过期的备份文件或迁移至其他存储。
- 确认 `/backup` 文件系统有足够可用空间。
- 在主库执行 `gsql -p 15400 -c \"SELECT pg_switch_wal();\"`，手动触发WAL切换并观察归档命令是否成功。
- 监控 `pg_stat_archiver` 视图，确认 `last_archived_wal` 开始更新，`failed_count` 不再增加。
- 观察 `pg_stat_get_wal_senders` 视图，确认备库的 `replay_lsn` 开始追赶主库的 `sent_lsn`，复制延迟逐渐降低至零。
