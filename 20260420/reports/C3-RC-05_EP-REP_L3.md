# 日志无限增长耗尽磁盘空间导致主备复制延迟

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `C3-RC-05_EP-REP_L3` |
| 生成模式 | direct |
| 根因 | C3-RC-05 — 日志文件无限增长 |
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
  - `log_directory` = `./pg_log`
  - `log_filename` = `postgresql-%Y-%m-%d_%H%M%S.log`
  - `log_rotation_age` = `0`
  - `archive_mode` = `on`
  - `archive_command` = `cp %p /archive/%f`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| C3-RC-05 | RC | 日志文件无限增长 | root_cause |
| OB-025 | OB | WAL目录大小异常增长 | intermediate |
| OB-024 | OB | 磁盘使用率超过阈值 | intermediate |
| OB-037 | OB | 归档命令执行失败 | intermediate |
| OB-035 | OB | WAL sender进程断开 | intermediate |
| OB-034 | OB | 主备复制延迟持续升高 | surface |

### 因果边

- **C3-RC-05** → **OB-025**: 数据库日志文件（如 pg_log, gs_profile）因配置不当（如 log_filename 包含时间戳但未设置 log_rotation_age）而无限增长，持续占用 WAL 目录所在分区的磁盘空间。
- **OB-025** → **OB-024**: WAL 目录（pg_xlog）与日志目录通常位于同一数据盘分区。日志文件的无限增长导致该分区的可用空间持续减少，最终触发磁盘使用率告警阈值。
- **OB-024** → **OB-037**: 磁盘空间不足导致归档进程（archiver）尝试将 WAL 段文件移动到归档目录时，因目标目录空间不足或无法创建新文件而执行失败，归档状态变为 FAILED。
- **OB-037** → **OB-035**: 归档失败后，主库会保留未归档的 WAL 文件。当备库请求这些 WAL 文件时，若主库因磁盘 I/O 压力或内部状态异常无法正常发送，可能导致 WAL sender 进程异常断开连接。
- **OB-035** → **OB-034**: WAL sender 进程的频繁断开与重连，以及因归档失败导致的 WAL 文件管理异常，中断了主备之间稳定的 WAL 流复制，使得备库的 replay_lsn 持续落后于主库的 sent_lsn，复制延迟不断升高。

## 误导假设

### 假设 1: C3-RC-01 — 归档进程长期阻塞致WAL无法释放

- 支持该假设的 OB: OB-037, OB-025
- 排除证据: 通过查询 `pg_catalog.pg_stat_archiver` 视图，发现 `last_failed_time` 不为空且 `last_failed_msg` 显示 'No space left on device' 错误，表明归档失败的直接原因是磁盘空间不足，而非进程被锁阻塞。同时，检查 `pg_catalog.pg_locks` 视图，未发现长时间等待 `AccessExclusiveLock` 的归档相关进程。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发告警，显示备库的复制延迟（replay_lag）持续升高，已超过10分钟。同时收到磁盘使用率超过85%的告警。

**观察到的现象**: OB-034, OB-024

### 排查过程 [T+15m]

DBA 首先登录备库，使用 gsql 检查复制状态。发现 sent_lsn 与 replay_lsn 差距持续扩大。随后登录主库，检查 WAL sender 进程状态和归档状态。

**观察到的现象**: OB-037, OB-025

**执行的命令**:

```sql
gsql -d postgres -c "SELECT pid, state, sent_lsn, write_lsn, flush_lsn, replay_lsn FROM pg_stat_replication;"
```

```sql
gsql -d postgres -c "SELECT * FROM pg_catalog.pg_stat_archiver;"
```

```sql
df -h /gaussdb/data
```

```sql
du -sh /gaussdb/data/pg_xlog /gaussdb/data/pg_log
```

**关键发现**: 1. 备库 replay_lsn 严重落后。2. 主库 `pg_stat_archiver` 显示 `last_failed_time` 为最近时间，`last_failed_msg` 包含 'No space left on device'。3. 数据盘使用率达 98%。4. `pg_xlog` 目录大小正常（约20GB），但 `pg_log` 目录异常巨大（超过300GB）。

**考虑的假设**: C3-RC-01, C3-RC-05
**排除的假设**: C3-RC-01 (归档进程长期阻塞致WAL无法释放) — 通过检查 pg_stat_archiver 的错误信息和 pg_locks 视图，确认失败原因为磁盘空间不足，而非进程阻塞。

### 根因确认 [T+45m]

深入检查日志配置和日志文件。发现日志文件命名包含精确到秒的时间戳，且未设置自动清理（log_rotation_age=0），导致每天产生大量永不覆盖的日志文件，长期积累占满磁盘。

**确认根因**: C3-RC-05
**证据**: 执行 `ls -lh /gaussdb/data/pg_log/` 显示有数万个以时间戳命名的日志文件，最早的文件可追溯到一年前。检查 `postgresql.conf` 确认 `log_filename = 'postgresql-%Y-%m-%d_%H%M%S.log'` 且 `log_rotation_age = 0`。磁盘空间被这些日志文件完全占满，导致归档失败，进而影响主备复制。

### 修复措施

清理历史日志文件，调整日志配置，恢复归档和复制。

**修复操作**:

- 临时清理：使用 `find /gaussdb/data/pg_log -name '*.log' -mtime +30 -delete` 删除30天前的日志文件，释放磁盘空间。
- 配置修改：在 `postgresql.conf` 中设置 `log_rotation_age = 1d` 和 `log_rotation_size = 100MB`，并重启数据库使配置生效。
- 监控恢复：观察 `pg_stat_archiver` 状态恢复为 `last_archived_time` 更新，且备库复制延迟逐渐减少至0。
- 长期措施：部署日志轮转和清理脚本，或配置将日志输出到外部日志管理系统。
