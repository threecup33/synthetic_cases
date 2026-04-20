# 归档失败导致WAL堆积，进而引发物理备份失败

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `C3-RC-01_EP-BKP_L2` |
| 生成模式 | direct |
| 根因 | C3-RC-01 — 归档进程长期阻塞致WAL无法释放 |
| 表象入口 | OB-050 — 备份进程退出码非0 |
| 入口组 | EP-BKP |
| 复杂度等级 | L2 (score=5) |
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
  - `archive_command` = `scp %p backup_server:/archive_path/%f`
  - `wal_keep_segments` = `1024`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| C3-RC-01 | RC | 归档进程长期阻塞致WAL无法释放 | root_cause |
| OB-037 | OB | 归档命令执行失败 | intermediate |
| OB-025 | OB | WAL目录大小异常增长 | intermediate |
| OB-050 | OB | 备份进程退出码非0 | surface |

### 因果边

- **C3-RC-01** → **OB-037**: 归档进程因网络中断或目标存储故障，导致其执行的归档命令（如scp/rsync）持续失败并阻塞，无法将已写满的WAL段文件（segment）移动到归档目录，进程自身也处于等待或重试状态。
- **OB-037** → **OB-025**: 由于归档进程阻塞，WAL文件无法被成功归档。根据GaussDB的WAL保留机制，未被归档的WAL文件会一直保留在pg_xlog（或pg_wal）目录下，导致该目录占用的磁盘空间持续增长，无法被回收。
- **OB-025** → **OB-050**: 当执行gs_basebackup进行物理备份时，备份进程需要读取所有数据文件以及必要的WAL文件以确保备份的一致性。由于WAL目录所在磁盘空间被未归档的WAL文件占满，备份进程在尝试写入临时文件或处理WAL时因磁盘空间不足而失败，返回非0退出码。

## 诊断过程

### 告警触发 [T+0m]

夜间定时物理备份任务失败告警。运维平台显示，使用gs_basebackup工具对主库进行的全量备份作业异常退出，退出码为1，备份日志提示"could not write to file"或"No space left on device"。

**观察到的现象**: OB-050

### 排查过程 [T+5m]

登录主库节点，首先检查备份目标路径和数据库数据目录的磁盘空间。发现数据目录所在分区的使用率已超过95%。进一步定位，发现pg_xlog目录大小异常，占用了绝大部分空间。检查当前归档状态和WAL文件积压情况。

**观察到的现象**: OB-024, OB-025, OB-037

**执行的命令**:

```sql
df -h /gaussdb/data
```

```sql
du -sh /gaussdb/data/pg_xlog
```

```sql
gsql -d postgres -c "SELECT * FROM pg_stat_archiver;"
```

```sql
gsql -d postgres -c "SELECT count(*) FROM pg_ls_dir('pg_xlog') WHERE pg_ls_dir ~ '^[0-9A-F]{24}$';"
```

```sql
ls -l /gaussdb/data/pg_xlog/archive_status/
```

**关键发现**: 1. 数据分区使用率98%。2. pg_xlog目录大小超过300GB，远超正常范围。3. pg_stat_archiver视图显示last_failed_time为最近时间，last_failed_wal文件存在，且failed_count持续增长，表明归档命令反复失败。archive_status目录下存在大量.ready文件，但对应的.done文件很少。

**考虑的假设**: C3-RC-04, C3-RC-03, C3-RC-01
**排除的假设**: C3-RC-04（备份文件未定期清理）：检查备份历史目录，空间占用正常，且本次备份尚未开始写入数据文件，故排除。, C3-RC-03（表/索引膨胀致空间持续增长）：使用`SELECT pg_database_size(datname) FROM pg_database;`检查各库大小，与历史基线相比无显著突增，且数据文件所在目录空间占用稳定，故排除。

### 根因确认 [T+15m]

聚焦于归档失败的原因。手动执行配置的archive_command进行测试，并检查归档目标服务器的状态。

**确认根因**: C3-RC-01
**证据**: 1. 手动执行`scp /gaussdb/data/pg_xlog/某个ready文件 backup_server:/archive_path/`命令，连接超时失败。2. 检查网络连通性，发现主库到备份服务器（archive_command中指定的目标）的网络路由在数小时前因网络设备配置变更而中断。3. 由于archive_command持续失败，归档进程（archiver）虽在运行但无法完成工作，导致pg_xlog目录下的WAL文件无法被转移和清理，最终撑满磁盘。

### 修复措施

修复网络问题，恢复归档，清理空间，重试备份。

**修复操作**:

- 协调网络团队修复主库到备份服务器的网络路由。
- 网络恢复后，观察pg_stat_archiver视图，确认last_archived_time更新，failed_count不再增长，archive_status下的.ready文件逐渐转为.done文件。
- 在确认归档流程正常后，使用`pg_archivecleanup`（或GaussDB相应工具）手动清理早于当前最旧备库所需WAL之前的文件，快速释放部分磁盘空间。
- 监控磁盘使用率下降至安全水平后，重新发起gs_basebackup备份任务，任务成功完成。
- 考虑优化：在archive_command中加入超时和重试控制，并增强对归档目标可达性的监控。
