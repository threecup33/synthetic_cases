# 归档脚本权限错误导致WAL积压与磁盘空间告警

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `E1-RC-04_EP-DSK_L3` |
| 生成模式 | direct |
| 根因 | E1-RC-04 — 归档命令长期失败 |
| 表象入口 | OB-024 — 磁盘使用率超过阈值 |
| 入口组 | EP-DSK |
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
  - `archive_command` = `'/opt/scripts/archive_wal.sh %p %f'`
  - `wal_keep_segments` = `1024`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| E1-RC-04 | RC | 归档命令长期失败 | root_cause |
| OB-037 | OB | 归档命令执行失败 | intermediate |
| OB-025 | OB | WAL目录大小异常增长 | intermediate |
| OB-034 | OB | 主备复制延迟持续升高 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | intermediate |
| OB-024 | OB | 磁盘使用率超过阈值 | surface |

### 因果边

- **E1-RC-04** → **OB-037**: 由于归档脚本中目标存储路径的权限配置错误，导致每次执行归档命令都因权限不足而失败，在数据库日志中留下持续的错误记录。
- **OB-037** → **OB-025**: 归档命令持续失败，导致已生成的WAL日志文件无法被成功归档和清理，WAL文件在主库pg_xlog目录下不断累积，占用大量磁盘空间。
- **OB-025** → **OB-034**: WAL目录空间紧张，影响了WAL sender进程向备库发送WAL日志的效率，同时主库因空间压力可能轻微影响WAL生成和发送的I/O性能，导致备库接收和回放WAL的速度变慢，复制延迟持续增加。
- **OB-034** → **OB-004**: 应用配置了读写分离，部分只读查询被路由到延迟较高的备库，导致这些查询的响应时间显著变长。
- **OB-025** → **OB-024**: WAL目录（pg_xlog）位于数据盘，其大小异常增长直接导致数据盘的使用率持续攀升，最终触发磁盘使用率告警。

## 误导假设

### 假设 1: E1-RC-01 — 网络带宽不足致同步延迟

- 支持该假设的 OB: OB-034
- 排除证据: DBA通过在主备节点间执行 `ping` 和 `iperf3` 测试，发现网络延迟和带宽均在正常范围内。同时，查询 `pg_stat_replication` 视图，发现 `sent_lsn` 与 `write_lsn` 差距不大，但 `flush_lsn` 和 `replay_lsn` 落后较多，表明延迟主要发生在备库的写入和回放阶段，而非网络传输阶段，排除了网络带宽不足的假设。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发告警，显示数据库主节点（IP: 192.168.1.10）的 `/data` 分区磁盘使用率达到95%，超过90%的告警阈值。同时，应用团队反馈部分报表查询响应变慢。

**观察到的现象**: OB-024, OB-004

### 排查过程 [T+15m]

DBA登录主节点，首先使用 `df -h` 确认 `/data` 分区使用率高达96%。进入数据库数据目录 `/data/openGauss/data`，使用 `du -sh *` 发现 `pg_xlog` 目录异常巨大，占用了约300GB空间。随后检查备库状态和复制延迟。

**观察到的现象**: OB-025, OB-034

**执行的命令**:

```sql
df -h /data
```

```sql
du -sh /data/openGauss/data/*
```

```sql
gsql -p 26000 -d postgres -c "SELECT pid, application_name, client_addr, state, sent_lsn, write_lsn, flush_lsn, replay_lsn FROM pg_stat_replication;"
```

**关键发现**: 1. `pg_xlog` 目录占用远超正常范围。2. `pg_stat_replication` 显示备库的 `replay_lsn` 显著落后于主库的 `sent_lsn`，复制延迟达数GB。

**考虑的假设**: E1-RC-01, E1-RC-04
**排除的假设**: E1-RC-01 (通过 `iperf3` 测试和 `pg_stat_replication` 视图分析，确认网络带宽和传输正常，延迟主要在备库回放端)。

### 根因确认 [T+45m]

DBA开始排查WAL积压的根本原因。首先检查归档配置和日志。

**确认根因**: E1-RC-04
**证据**: 1. 使用 `gsql` 确认 `archive_mode=on`，`archive_command` 配置正确。2. 检查主库 `pg_log` 目录下的最新日志文件（`gs_tail -f /data/openGauss/data/pg_log/postgresql-2024-*.log`），发现大量重复错误：`"archive command failed with exit code 1"` 和 `"archived write-ahead log file was already archived"`。3. 手动执行归档命令 `/opt/scripts/archive_wal.sh`，提示 `"Permission denied"`。检查脚本及目标NFS挂载点 `/backup/wal_archive` 的权限，发现脚本属主为root，但运行数据库的 `omm` 用户对该目录无写权限，导致归档持续失败。

### 修复措施

修复归档命令权限并清理积压的WAL日志。

**修复操作**:

- 1. 临时调整：以root身份修正NFS目录 `/backup/wal_archive` 的权限，授予 `omm` 用户写权限：`chown omm:dbgrp /backup/wal_archive`。
- 2. 手动触发归档：以 `omm` 用户执行 `pg_switch_wal()` 并观察日志，确认归档成功。
- 3. 清理旧WAL：在确认归档成功后，使用 `pg_archivecleanup` 清理早于当前可归档点的WAL文件。
- 4. 长期措施：将归档目录权限配置固化到运维手册，并增加对归档成功率的监控。
