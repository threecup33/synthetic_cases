# 因gs_basebackup配置错误导致归档失败，进而引发WAL积压与主备延迟

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `E2-RC-03_EP-REP_L2` |
| 生成模式 | direct |
| 根因 | E2-RC-03 — 备份工具配置错误（路径/权限/参数） |
| 表象入口 | OB-034 — 主备复制延迟持续升高 |
| 入口组 | EP-REP |
| 复杂度等级 | L2 (score=4) |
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
  - `archive_command` = `cp %p /backup/archivedir/%f`
  - `wal_keep_segments` = `1024`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| E2-RC-03 | RC | 备份工具配置错误（路径/权限/参数） | root_cause |
| OB-037 | OB | 归档命令执行失败 | intermediate |
| OB-025 | OB | WAL目录大小异常增长 | intermediate |
| OB-034 | OB | 主备复制延迟持续升高 | surface |

### 因果边

- **E2-RC-03** → **OB-037**: 在配置物理备份工具 gs_basebackup 时，错误地将归档命令 `archive_command` 指向了一个不存在的本地目录（如 `/backup/archivedir/`），导致 WAL 日志归档进程无法成功执行归档命令，每次尝试都返回失败。
- **OB-037** → **OB-025**: 由于归档命令持续失败，已切换的 WAL 日志文件无法被成功归档并清理。根据 GaussDB/openGauss 的 WAL 保留策略，未成功归档的 WAL 日志会一直保留在 `pg_xlog`（或 `pg_wal`）目录下，导致该目录占用的磁盘空间持续快速增长。
- **OB-025** → **OB-034**: WAL 目录空间被大量未清理的旧日志占满，导致主库生成的新 WAL 日志写入缓慢甚至出现 I/O 等待。WAL sender 进程向备库发送 WAL 数据的速度因此下降，而备库的 WAL receiver 和 replay 进程由于接收数据流变慢，导致备库的 replay LSN 持续落后于主库的 sent LSN，复制延迟持续升高。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发告警，显示备库的复制延迟（replay lag）持续升高，已超过10分钟，且延迟曲线无收敛趋势。

**观察到的现象**: OB-034

### 排查过程 [T+5m]

DBA 登录主库，首先检查主备复制状态和网络连通性。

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

**关键发现**: `pg_stat_replication` 显示 WAL sender 进程状态为 `streaming`，但 `sender_sent_location` 与 `replay_location` 差距持续拉大。复制槽无积压。网络 ping 测试正常。初步排除网络中断和逻辑复制槽问题。

**考虑的假设**: E1-RC-01, E1-RC-02
**排除的假设**: E1-RC-01: 网络带宽不足。证据：网络 ping 延迟正常，且历史带宽监控未显示异常峰值。, E1-RC-02: 备库I/O能力不足。证据：登录备库检查 `dbe_perf.session_iostat` 和 OS `iostat`，未发现持续高I/O等待。

### 根因确认 [T+20m]

DBA 将排查重点转向主库的 WAL 生成与归档环节。检查主库 WAL 目录和归档状态时发现异常。

**确认根因**: E2-RC-03
**证据**: 1. 执行 `du -sh $PGDATA/pg_xlog` 发现 WAL 目录大小异常巨大，远超 `wal_keep_segments` 配置应保留的量。
2. 检查数据库日志 `$GAUSSLOG/pg_log/postgresql-*.log`，发现大量错误日志：`'archive command failed with exit code 1'`, `'archiving write-ahead log file ... failed too many times, will try again later'`。
3. 检查 `postgresql.conf` 中的 `archive_command` 配置为 `'cp %p /backup/archivedir/%f'`。
4. 在操作系统层面执行 `ls -ld /backup/archivedir/`，发现该目录不存在。进一步调查得知，该目录是在之前配置 `gs_basebackup` 备份策略时，被错误地写入配置文件的预期归档路径，但实际并未创建。

### 修复措施

修正归档命令配置，清理积压的WAL日志，恢复主备同步。

**修复操作**:

- 1. 创建正确的归档目录并设置权限：`mkdir -p /data/archive && chown omm:dbgrp /data/archive`。
- 2. 使用 `gs_guc reload` 动态修改主库的 `archive_command` 为正确路径：`gs_guc reload -D $PGDATA -c "archive_command='cp %p /data/archive/%f'"`。
- 3. 手动触发一次归档，验证命令是否成功：`gsql -d postgres -c "SELECT pg_switch_xlog();"` 并观察日志中是否出现 `'archive command completed successfully'`。
- 4. 确认归档成功后，使用 `pg_archivecleanup` 工具（或 GaussDB 对应工具）清理 `pg_xlog` 目录中已归档的旧 WAL 文件，释放磁盘空间。
- 5. 观察 `pg_stat_replication` 视图，确认 `replay_location` 开始追赶 `sent_location`，复制延迟逐渐降低至零。
