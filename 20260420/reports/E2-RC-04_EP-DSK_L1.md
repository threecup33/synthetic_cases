# 网络中断导致归档失败，进而引发主库磁盘空间耗尽

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `E2-RC-04_EP-DSK_L1` |
| 生成模式 | direct |
| 根因 | E2-RC-04 — 网络中断致远程备份失败 |
| 表象入口 | OB-024 — 磁盘使用率超过阈值 |
| 入口组 | EP-DSK |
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
  - `archive_command` = `cp %p /nfs/backup/wal_archive/%f`
  - `wal_keep_segments` = `64`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| E2-RC-04 | RC | 网络中断致远程备份失败 | root_cause |
| OB-037 | OB | 归档命令执行失败 | intermediate |
| OB-024 | OB | 磁盘使用率超过阈值 | surface |

### 因果边

- **E2-RC-04** → **OB-037**: 数据库配置的归档命令（archive_command）指向远程NFS存储。由于网络中断，归档进程（archiver）无法将已写满的WAL日志文件传输到远程目标路径，导致归档命令持续执行失败。
- **OB-037** → **OB-024**: 归档命令失败导致WAL日志文件无法被成功清理。根据GaussDB/openGauss的WAL管理机制，未成功归档的WAL文件会一直保留在pg_xlog（或pg_wal）目录下。随着数据库持续运行产生新的WAL日志，该目录占用的磁盘空间持续增长，最终触发磁盘使用率告警。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发告警，显示数据库主节点（Primary）的根分区磁盘使用率超过90%阈值。

**观察到的现象**: OB-024

### 排查过程 [T+5m]

DBA登录主节点，首先检查数据库目录占用情况，发现pg_xlog目录异常巨大。随后检查数据库日志和归档状态。

**观察到的现象**: OB-024, OB-037

**执行的命令**:

```sql
df -h /
```

```sql
du -sh /gaussdb/data/db1/pg_xlog
```

```sql
tail -100 /gaussdb/data/db1/pg_log/postgresql-*.log
```

```sql
gsql -p 26000 -d postgres -c "SELECT * FROM pg_stat_archiver;"
```

**关键发现**: 1. 根分区使用率95%。2. pg_xlog目录占用超过200GB。3. 数据库日志中频繁出现 'archive command failed with exit code 1' 错误。4. pg_stat_archiver视图显示 last_failed_time 为当前时间，last_failed_wal 不断更新，但 last_archived_wal 长时间未变，表明归档持续失败。

**考虑的假设**: E2-RC-01, E2-RC-04, C3-RC-01
**排除的假设**: E2-RC-01：检查远程NFS挂载点，其剩余空间充足，排除目标路径磁盘满。, C3-RC-01：归档进程本身并未阻塞，日志显示它在不断尝试执行命令，但命令本身失败。

### 根因确认 [T+15m]

手动测试归档命令，并检查网络连通性，以确认失败原因。

**确认根因**: E2-RC-04
**证据**: 1. 在操作系统层面手动执行配置的归档命令（如 `cp /gaussdb/data/db1/pg_xlog/0000000100000001000000DE /nfs/backup/wal_archive/`），命令卡住后超时失败。2. 使用 `ping` 和 `traceroute` 检查到NFS服务器的网络，发现存在严重丢包和延迟，最终确认是机房之间的专线网络发生中断，导致数据库服务器无法访问远程备份存储。

### 修复措施

临时清理空间并修复网络，长期优化归档策略。

**修复操作**:

- 紧急联系网络团队修复中断的专线。
- 在网络恢复前，为避免磁盘写满导致数据库只读，手动将部分较旧的、未归档的WAL文件移动到其他临时分区（需谨慎评估数据丢失风险，并确保备库同步正常）。
- 网络恢复后，观察pg_stat_archiver视图，确认last_archived_wal开始推进，归档恢复正常。
- 制定长期预案：增加本地归档作为缓冲，或配置多个归档目标；加强网络链路监控。
