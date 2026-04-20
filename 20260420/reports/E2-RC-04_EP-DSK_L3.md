# 网络中断导致远程备份失败并引发主库磁盘空间告警

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `E2-RC-04_EP-DSK_L3` |
| 生成模式 | direct |
| 根因 | E2-RC-04 — 网络中断致远程备份失败 |
| 表象入口 | OB-024 — 磁盘使用率超过阈值 |
| 入口组 | EP-DSK |
| 复杂度等级 | L3 (score=7) |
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
  - `archive_command` = `scp %p backup_user@10.0.1.100:/archive/gaussdb/%f`
  - `wal_keep_segments` = `1024`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| E2-RC-04 | RC | 网络中断致远程备份失败 | root_cause |
| OB-037 | OB | 归档命令执行失败 | intermediate |
| OB-025 | OB | WAL目录大小异常增长 | intermediate |
| OB-050 | OB | 备份进程退出码非0 | intermediate |
| OB-053 | OB | 备份文件大小异常（过小或为空） | intermediate |
| OB-024 | OB | 磁盘使用率超过阈值 | surface |

### 因果边

- **E2-RC-04** → **OB-037**: 主库配置了远程归档（archive_command = 'scp %p user@backup-server:/archive/%f'）。由于主库与备份服务器之间的网络链路中断，导致 scp 命令执行失败，WAL 日志无法被成功传输和归档。
- **OB-037** → **OB-025**: 归档命令持续失败，导致已切换的旧 WAL 段文件（pg_xlog 或 pg_wal 目录下）无法被移除。数据库会保留这些文件直到归档成功，造成 WAL 目录占用的磁盘空间持续增长。
- **OB-037** → **OB-050**: 当执行 gs_basebackup 进行物理全量备份时，备份进程需要读取所有数据文件以及必要的 WAL 日志。由于归档失败，备份进程无法获取一个完整的、一致的备份点，导致备份进程异常退出，返回非零错误码。
- **OB-050** → **OB-053**: 备份进程（gs_basebackup）因网络问题在传输数据中途失败退出，导致生成的备份文件不完整，文件大小远小于预期或为空文件。
- **OB-025** → **OB-024**: WAL 目录的异常增长直接消耗了数据库所在文件系统的磁盘空间。由于 WAL 文件无法被清理，磁盘使用率持续上升，最终触发告警阈值。

## 误导假设

### 假设 1: E2-RC-01 — 备份目标路径磁盘空间不足

- 支持该假设的 OB: OB-050, OB-053
- 排除证据: DBA 登录备份服务器检查，发现备份目标路径（/backup/gaussdb/）剩余空间充足（>500GB）。同时检查 gs_basebackup 的日志，错误信息为 'connection to server failed: Network is unreachable'，而非 'No space left on device'。这排除了目标磁盘空间不足的可能性。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发告警，显示主数据库节点（IP: 10.0.0.10）的根分区磁盘使用率达到 95%，超过 90% 的告警阈值。

**观察到的现象**: OB-024

### 排查过程 [T+10m]

DBA 登录主库节点，首先使用 df -h 确认磁盘使用率。发现 /gaussdb/data 目录所在分区占用率极高。使用 du -sh /gaussdb/data/* 命令定位，发现 pg_xlog 目录大小异常，达到 200GB。检查近期备份任务日志，发现昨晚的定时全量备份任务失败。

**观察到的现象**: OB-025, OB-050, OB-053

**执行的命令**:

```sql
df -h
```

```sql
du -sh /gaussdb/data/*
```

```sql
tail -100 /var/log/gaussdb/gs_basebackup-2024*.log
```

**关键发现**: 1. /gaussdb/data 分区使用率 95%。2. pg_xlog 目录占用 200GB。3. gs_basebackup 日志显示备份进程退出码为 1，并报错 'connection to server failed'。备份文件 /backup/gaussdb/full_backup.tar 大小仅为 10MB（异常小）。

**考虑的假设**: E2-RC-01, E2-RC-04
**排除的假设**: E2-RC-01：通过检查备份服务器磁盘空间和备份日志错误信息，排除了目标路径空间不足。

### 根因确认 [T+30m]

DBA 深入检查归档状态和网络连通性。查询数据库归档状态，发现大量 WAL 文件等待归档。手动测试归档命令和网络连接，确认主库到备份服务器（10.0.1.100）的网络不通。

**确认根因**: E2-RC-04
**证据**: 1. 执行 SQL `SELECT * FROM pg_catalog.pg_stat_archiver;` 显示 last_failed_time 持续更新，last_failed_wal 不为空，表明归档命令持续失败。2. 在数据库主机执行 `ping -c 3 10.0.1.100` 和 `ssh backup_user@10.0.1.100 date` 均失败，确认网络中断。3. 联系网络团队确认，主备数据中心间的专线在备份任务开始前因设备故障中断，导致 scp 归档和 gs_basebackup 数据传输均失败。

### 修复措施

修复网络链路，清理积压的 WAL 日志，并成功执行备份。

**修复操作**:

- 协调网络团队修复主库到备份服务器（10.0.1.100）的网络连接。
- 网络恢复后，手动执行归档命令脚本清理积压的 WAL 文件：`for file in /gaussdb/data/pg_xlog/000*; do /gaussdb/install/bin/gs_archive -a $file; done`。
- 监控 `pg_stat_archiver` 视图，确认归档恢复正常。
- 手动执行一次成功的全量备份：`gs_basebackup -D /backup/gaussdb/full_new -h 10.0.0.10 -p 26000 -U backup_user -W`。
- 考虑增加归档命令的超时和重试机制，并配置本地归档作为网络中断时的缓冲。
