# 归档失败导致磁盘满，进而引发物理备份任务失败

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `C3-RC-01_EP-BKP_L1` |
| 生成模式 | direct |
| 根因 | C3-RC-01 — 归档进程长期阻塞致WAL无法释放 |
| 表象入口 | OB-050 — 备份进程退出码非0 |
| 入口组 | EP-BKP |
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
  - `archive_command` = `scp %p backup_server:/archive/%f`
  - `wal_keep_segments` = `64`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| C3-RC-01 | RC | 归档进程长期阻塞致WAL无法释放 | root_cause |
| OB-024 | OB | 磁盘使用率超过阈值 | intermediate |
| OB-050 | OB | 备份进程退出码非0 | surface |

### 因果边

- **C3-RC-01** → **OB-024**: 归档命令（archive_command）因网络或存储问题长期执行失败，导致已切换的WAL段文件（pg_xlog/pg_wal）无法被归档和删除。WAL文件持续累积，占满数据盘空间。
- **OB-024** → **OB-050**: 磁盘空间耗尽导致gs_basebackup进程在尝试创建备份文件或写入数据时失败，进程异常退出并返回非0错误码。

## 诊断过程

### 告警触发 [T+0m]

DBA收到备份系统告警，计划于凌晨执行的物理全量备份任务失败。备份日志显示gs_basebackup命令执行失败，退出码为1。

**观察到的现象**: OB-050

### 排查过程 [T+10m]

登录主库节点，首先检查备份命令日志，发现错误信息为“could not write to file "./base.tar.gz": No space left on device”。随即检查数据库所在磁盘空间。

**观察到的现象**: OB-024, OB-025

**执行的命令**:

```sql
df -h /gaussdb/data
```

```sql
du -sh /gaussdb/data/pg_xlog/* | sort -rh | head -20
```

**关键发现**: 数据盘（/gaussdb/data）使用率已达100%。其中pg_xlog目录占用超过300GB，远超正常范围。检查postgresql.conf，发现wal_keep_segments=64，但目录下WAL文件数量超过1000个。

**考虑的假设**: C3-RC-03, C3-RC-06, C3-RC-01
**排除的假设**: C3-RC-03（表膨胀）：通过gsql检查pg_database_size和主要业务表大小，未发现异常增长。, C3-RC-06（主备延迟）：检查备库状态（gs_ctl query -D /gaussdb/data），备库replay_lsn与主库sent_lsn基本一致，复制延迟很小。

### 根因确认 [T+25m]

聚焦于WAL文件为何未被清理。检查归档状态和日志。

**确认根因**: C3-RC-01
**证据**: 1. 查询pg_stat_archiver视图：SELECT * FROM pg_stat_archiver; 发现last_failed_wal和last_failed_time有值，且failed_count持续增长，last_archived_time停留在一天前。
2. 查看数据库日志（pg_log/）：grep -i 'archive' postgresql-*.log | tail -20，发现大量“archive command failed with exit code 1”错误，原因为到备份服务器的scp命令因网络超时失败。
3. 由于archive_command长期失败，已切换的旧WAL文件因archive_mode=on且未被成功归档而一直保留在pg_xlog目录下，最终耗尽磁盘空间。

### 修复措施

临时清理空间以恢复备份，并修复归档问题。

**修复操作**:

- 1. 临时将archive_mode设置为off，并执行checkpoint：gsql -c "ALTER SYSTEM SET archive_mode TO off; SELECT pg_switch_wal(); CHECKPOINT;"。
- 2. 手动清理部分最早生成的、已确认在备库完成回放的WAL文件（在确认归档和复制状态后）。
- 3. 磁盘空间释放后，重新执行失败的gs_basebackup命令，备份成功。
- 4. 修复备份服务器网络连通性问题，测试archive_command可成功执行后，将archive_mode重新设置为on：gsql -c "ALTER SYSTEM SET archive_mode TO on;"。
- 5. 考虑优化归档方案，如增加重试机制或使用更可靠的传输工具。
