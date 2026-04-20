# 归档路径配置错误引发磁盘空间耗尽，导致备份失败与主备延迟

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `E2-RC-05_EP-REP_L4` |
| 生成模式 | direct |
| 根因 | E2-RC-05 — WAL归档失败致备份不完整 |
| 表象入口 | OB-034 — 主备复制延迟持续升高 |
| 入口组 | EP-REP |
| 复杂度等级 | L3 (score=11) |
| 链路深度 | 5 |
| 涉及 OB 数 | 7 |
| 误导假设数 | 2 |
| 根因汇聚数 | 2 |

## 环境信息

- 集群类型: 主备
- 节点数: 2
- 数据库版本: openGauss 5.0.0
- 关键配置:
  - `archive_mode` = `on`
  - `archive_command` = `cp %p /wrong/archive/path/%f`
  - `wal_keep_segments` = `1024`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| E2-RC-05 | RC | WAL归档失败致备份不完整 | root_cause |
| C3-RC-05 | RC | 日志文件无限增长 | root_cause |
| OB-037 | OB | 归档命令执行失败 | intermediate |
| OB-025 | OB | WAL目录大小异常增长 | intermediate |
| OB-024 | OB | 磁盘使用率超过阈值 | intermediate |
| OB-050 | OB | 备份进程退出码非0 | intermediate |
| OB-053 | OB | 备份文件大小异常（过小或为空） | intermediate |
| OB-035 | OB | WAL sender进程断开 | intermediate |
| OB-034 | OB | 主备复制延迟持续升高 | surface |

### 因果边

- **E2-RC-05** → **OB-037**: 归档脚本中使用了错误的归档路径，导致归档进程执行命令时因路径不存在而失败，返回非零退出码。
- **C3-RC-05** → **OB-025**: 由于归档失败，WAL日志无法被清理，新的WAL日志持续生成，导致pg_xlog目录占用空间持续增长。
- **OB-037** → **OB-025**: 归档命令执行失败，导致WAL日志无法被成功移动到归档目录，旧WAL日志在pg_xlog目录中堆积，目录大小异常增长。
- **OB-025** → **OB-024**: WAL目录（pg_xlog）位于数据盘，其大小异常增长直接导致数据盘的使用率快速上升并超过告警阈值。
- **OB-024** → **OB-050**: 磁盘空间不足导致gs_basebackup进程在尝试写入备份文件时发生I/O错误，进程异常退出并返回非零退出码。
- **OB-050** → **OB-053**: 备份进程因磁盘空间不足提前异常退出，导致生成的备份文件不完整，文件大小远小于预期或为空。
- **OB-024** → **OB-035**: 主库数据盘空间耗尽，导致WAL sender进程无法将新的WAL日志写入磁盘，进程因I/O错误而断开与备库的连接。
- **OB-035** → **OB-034**: WAL sender进程断开导致主库无法向备库发送WAL日志流，备库的replay_lsn停止追赶，复制延迟持续升高。
- **OB-053** → **OB-034**: 备份文件异常触发了监控告警，DBA在排查备份问题时，通过检查主备状态发现了复制延迟升高的表象。

## 误导假设

### 假设 1: E2-RC-01 — 备份目标路径磁盘空间不足

- 支持该假设的 OB: OB-050, OB-053
- 排除证据: 使用 `df -h` 命令检查备份目标挂载点，发现其剩余空间充足（>500GB）。同时检查 `gs_basebackup` 的日志，错误信息明确指向数据目录所在的磁盘I/O错误，而非备份目标路径。

### 假设 2: E2-RC-02 — 备份期间长事务阻塞备份进程

- 支持该假设的 OB: OB-050
- 排除证据: 查询 `dbe_perf.session_stat_activity` 视图，未发现运行时间超过备份时长的长事务。检查 `pg_locks` 视图，也未发现 `gs_basebackup` 进程在等待 `AccessShareLock`。备份日志显示进程失败原因为磁盘空间错误，而非锁等待超时。

## 诊断过程

### 告警触发 [T+0m]

监控系统同时触发两条告警：1) 主备复制延迟持续升高，已超过10分钟；2) 凌晨的定时物理备份任务失败。

**观察到的现象**: OB-034, OB-050

### 排查过程 [T+10m]

DBA首先登录主库，检查备份失败原因和主备状态。

**观察到的现象**: OB-050, OB-034, OB-035, OB-024

**执行的命令**:

```sql
tail -100 /var/log/gaussdb/gs_basebackup-xxx.log
```

```sql
gsql -d postgres -c "select pid, application_name, client_addr, state, sync_state, sent_lsn, write_lsn, replay_lsn from pg_stat_replication;"
```

```sql
df -h /data /backup
```

**关键发现**: 1) gs_basebackup日志显示进程退出码为1，错误信息为 'could not write to file \"base/...\": No space left on device'。2) pg_stat_replication显示备库的replay_lsn严重落后于sent_lsn，且state从'streaming'变为'catchup'后断开。3) 数据盘(/data)使用率100%，备份盘(/backup)使用率30%。

**考虑的假设**: E2-RC-01, E2-RC-02
**排除的假设**: E2-RC-01 (备份目标盘空间充足), E2-RC-02 (未发现阻塞备份的长事务)

### 根因确认 [T+25m]

DBA聚焦于数据盘空间耗尽的原因。检查WAL目录和归档配置。

**确认根因**: E2-RC-05, C3-RC-05
**证据**: 1) 执行 `du -sh /data/gaussdb/data/pg_xlog` 发现该目录占用巨大（OB-025）。2) 检查 `pg_log` 发现大量 'archive command failed' 错误（OB-037）。3) 检查 `postgresql.conf`，发现 `archive_command` 配置的路径 '/wrong/archive/path' 不存在（E2-RC-05）。4) 由于归档失败，`wal_keep_segments` 参数保留的旧WAL日志无法被清理，加上新日志持续生成，最终耗尽磁盘空间（C3-RC-05）。磁盘空间耗尽直接导致了备份进程I/O错误和WAL sender进程断开。

### 修复措施

紧急清理磁盘空间并修正归档配置。

**修复操作**:

- 紧急联系业务方，确认后清理部分非核心历史数据，临时释放部分磁盘空间。
- 使用 `gs_ctl` 命令手动清理部分已过期的WAL日志：`gs_ctl -D /data/gaussdb/data archive_clean`。
- 修正 `postgresql.conf` 中的 `archive_command` 为正确的可访问路径：`archive_command = 'cp %p /correct/archive/path/%f'`。
- 执行 `gs_ctl reload` 使配置生效。
- 监控归档进程日志，确认WAL日志开始被成功归档，pg_xlog目录大小恢复正常。
- 重新执行失败的备份任务并验证备份文件完整性。
