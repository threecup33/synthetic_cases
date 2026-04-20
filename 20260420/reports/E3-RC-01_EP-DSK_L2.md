# 主备切换后因归档配置失效导致磁盘空间告警

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `E3-RC-01_EP-DSK_L2` |
| 生成模式 | direct |
| 根因 | E3-RC-01 — 前置环境条件检查未通过 |
| 表象入口 | OB-024 — 磁盘使用率超过阈值 |
| 入口组 | EP-DSK |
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
  - `archive_command` = `cp %p /archive/%f`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| E3-RC-01 | RC | 前置环境条件检查未通过 | root_cause |
| OB-037 | OB | 归档命令执行失败 | intermediate |
| OB-025 | OB | WAL目录大小异常增长 | intermediate |
| OB-024 | OB | 磁盘使用率超过阈值 | surface |

### 因果边

- **E3-RC-01** → **OB-037**: 运维人员执行主备切换前，未检查备库的归档配置和归档目标路径的可用性。切换后，新的主库（原备库）的归档进程尝试执行归档命令（archive_command）时，由于目标路径不存在或权限不足，命令持续失败。
- **OB-037** → **OB-025**: 归档命令持续失败，导致已写满的WAL段文件（pg_xlog/pg_wal）无法被归档和清理。数据库会持续生成新的WAL文件，但旧的WAL文件因等待归档而无法被回收，导致WAL目录占用的磁盘空间持续快速增长。
- **OB-025** → **OB-024**: WAL目录（通常与数据目录在同一文件系统）的异常增长，迅速消耗了该文件系统的可用空间，最终导致磁盘使用率超过告警阈值（例如95%），触发监控告警。

## 诊断过程

### 告警触发 [T+0m]

DBA收到监控系统告警，提示数据库主节点（node1）的`/data`分区磁盘使用率已达到96%，超过95%的告警阈值。告警触发后，部分业务查询开始出现响应缓慢（OB-004）。

**观察到的现象**: OB-024, OB-004

### 排查过程 [T+15m]

DBA登录主节点，首先检查磁盘空间占用分布。发现`/data/gaussdb/data/pg_xlog`目录大小异常，占用了超过80%的磁盘空间。随后检查数据库日志（`pg_log/postgresql-*.log`），发现大量关于归档失败的报错。同时，通过`gsql`连接到数据库，查询WAL归档状态。

**观察到的现象**: OB-025, OB-037

**执行的命令**:

```sql
df -h /data
```

```sql
du -sh /data/gaussdb/data/pg_xlog
```

```sql
tail -100 /data/gaussdb/data/pg_log/postgresql-*.log | grep -i archive
```

```sql
gsql -p 26000 postgres -c "SELECT * FROM pg_stat_archiver;"
```

**关键发现**: 1. `df`命令确认`/data`分区使用率96%。2. `du`命令显示`pg_xlog`目录大小约200GB。3. 数据库日志中持续出现`archive command failed with exit code 1`和`archived write-ahead log file was already removed`等错误。4. `pg_stat_archiver`视图显示`last_failed_time`为当前时间，`last_failed_wal`有值，而`last_archived_wal`已长时间未更新，`failed_count`持续增长。

**考虑的假设**: C3-RC-03, C3-RC-06, E3-RC-01
**排除的假设**: C3-RC-03（表/索引膨胀）：通过`gsql`查询`pg_database_size`和`pg_relation_size`，未发现单个表或数据库有异常的空间突增，排除此原因。, C3-RC-06（主备复制延迟）：检查`pg_stat_replication`，备库（node2）的`replay_lag`和`write_lag`均正常，且备库状态为`streaming`，排除此原因。

### 根因确认 [T+45m]

DBA回忆起在告警发生前2小时，曾执行过一次计划内的主备切换（`gs_ctl switchover`），将原备库（node2）提升为了新的主库（当前node1）。检查新主库的归档配置和归档目标路径。

**确认根因**: E3-RC-01
**证据**: 1. 执行`gsql -p 26000 postgres -c "SHOW archive_command;"`，显示归档命令为`cp %p /archive/%f`。2. 检查`/archive`目录，发现该目录不存在。进一步调查得知，原主库（node2）的归档路径是挂载的NFS目录`/nfs/archive`，而原备库（node1）的`/archive`只是一个本地软链接，指向一个已下线的存储设备。切换前，运维人员未验证新主库（原备库）的归档配置和路径可用性，导致切换后归档立即失败。

### 修复措施

修复归档配置，清理积压的WAL文件以释放磁盘空间，并补充运维检查清单。

**修复操作**:

- 临时解决方案：修改`postgresql.conf`中的`archive_command`，将其指向一个具有足够空间的本地有效目录（如`/backup/archive`），并执行`gs_ctl reload`使配置生效。
- 空间紧急释放：在确认归档开始正常工作后，手动清理部分已归档的旧WAL文件（需谨慎，确保备库已应用）。使用`pg_archivecleanup`工具清理。
- 根本解决：更新主备切换的SOP（标准作业程序），强制要求在切换前，必须检查目标主节点的所有关键配置（包括归档命令、路径、权限）和资源（磁盘空间）。
- 长期规划：将归档目录配置为高可用的共享存储，避免主备环境不一致。
