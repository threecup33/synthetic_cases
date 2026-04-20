# 网络中断导致归档失败，进而引发主库磁盘空间告警

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `E3-RC-02_EP-DSK_L2` |
| 生成模式 | direct |
| 根因 | E3-RC-02 — 网络中断致运维操作中断 |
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
  - `archive_command` = `scp %p backup_user@192.168.100.100:/archive_path/%f`
  - `wal_keep_segments` = `1024`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| E3-RC-02 | RC | 网络中断致运维操作中断 | root_cause |
| OB-037 | OB | 归档命令执行失败 | intermediate |
| OB-025 | OB | WAL目录大小异常增长 | intermediate |
| OB-024 | OB | 磁盘使用率超过阈值 | surface |

### 因果边

- **E3-RC-02** → **OB-037**: 主库配置了远程归档，将WAL日志通过scp命令发送到远程备份服务器。由于网络中断，归档命令（archive_command）执行失败，无法将已切换的WAL段文件传输到远程归档目录。
- **OB-037** → **OB-025**: GaussDB的WAL日志清理机制依赖归档成功。当archive_command持续失败时，pg_wal目录下已切换的旧WAL文件（如0000000100000001000000F2）无法被删除，导致pg_wal目录大小持续累积增长。
- **OB-025** → **OB-024**: pg_wal目录位于数据库数据盘上。由于WAL文件无法被归档和清理，其占用的磁盘空间不断增长，最终导致整个数据盘的磁盘使用率超过告警阈值（例如90%）。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发磁盘使用率告警，显示主库（Primary）节点的数据盘使用率达到95%，超过90%的阈值。告警信息包含节点IP和挂载点路径。

**观察到的现象**: OB-024

### 排查过程 [T+5m]

DBA登录主库节点，首先检查磁盘空间占用详情，发现pg_wal目录异常巨大。随后检查数据库日志和WAL归档状态。

**观察到的现象**: OB-025, OB-037

**执行的命令**:

```sql
df -h /gaussdb/data
```

```sql
du -sh /gaussdb/data/pg_wal
```

```sql
gsql -d postgres -c "SELECT * FROM pg_stat_archiver;"
```

```sql
tail -100 /gaussdb/data/pg_log/postgresql-2024-*.log | grep -E '(archive|failed|error)'
```

```sql
gsql -d postgres -c "SELECT pg_walfile_name(pg_current_wal_lsn()), pg_walfile_name(pg_stat_get_wal_receiver()\?:\?);"
```

**关键发现**: 1. `pg_wal`目录占用超过200GB，远超正常范围（通常几十GB）。2. `pg_stat_archiver`视图显示`last_failed_time`和`last_failed_wal`字段有近期值，`failed_count`持续增加，而`last_archived_wal`已长时间未更新。3. 数据库日志中频繁出现类似“archive command failed with exit code 1”、“could not archive WAL file”的错误。4. 备库回放LSN正常，但落后于主库当前LSN。

**考虑的假设**: C3-RC-03, C3-RC-06
**排除的假设**: C3-RC-03（表/索引膨胀）：检查`pg_database_size`和主要业务表大小，未发现异常突增。, C3-RC-06（主备复制延迟致WAL无法回收）：备库状态正常，`pg_stat_replication`显示`replay_lsn`在推进，且`sent_lsn`与`flush_lsn`差距不大，物理复制流正常，不是WAL积压的主因。

### 根因确认 [T+25m]

怀疑是归档命令本身执行失败。手动测试归档命令，并检查网络连通性。

**确认根因**: E3-RC-02
**证据**: 1. 在操作系统层面手动执行配置的`archive_command`（替换%p为具体的WAL文件路径），命令长时间挂起后失败，提示“ssh: connect to host 192.168.100.100 port 22: No route to host”。2. 使用`ping`和`traceroute`命令测试到备份服务器192.168.100.100的网络，确认网络完全中断。3. 检查主库节点网络配置和防火墙规则，发现近期网络设备维护导致到备份网段的路由丢失。网络中断直接导致`archive_command`这一运维操作（WAL归档）失败。

### 修复措施

恢复网络并清理积压的WAL日志。

**修复操作**:

- 协调网络团队修复到备份服务器192.168.100.100的网络路由。
- 网络恢复后，观察`pg_stat_archiver`视图，确认`last_archived_wal`开始更新，`failed_count`停止增长。
- 执行`pg_switch_wal()`强制切换WAL段，触发归档流程。
- 确认归档正常后，使用`gs_ctl`检查点并清理过期WAL：`gs_ctl checkpoint -D /gaussdb/data`，系统会自动清理已归档的WAL文件。
- 监控磁盘使用率，观察到`pg_wal`目录大小逐渐恢复正常。
