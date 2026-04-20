# 远程网络中断导致WAL归档失败，进而引发数据库磁盘空间告警

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `E2-RC-04_EP-DSK_L2` |
| 生成模式 | direct |
| 根因 | E2-RC-04 — 网络中断致远程备份失败 |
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
  - `archive_command` = `scp %p backup_server:/archive_path/%f`
  - `wal_keep_segments` = `1024`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| E2-RC-04 | RC | 网络中断致远程备份失败 | root_cause |
| OB-037 | OB | 归档命令执行失败 | intermediate |
| OB-025 | OB | WAL目录大小异常增长 | intermediate |
| OB-024 | OB | 磁盘使用率超过阈值 | surface |

### 因果边

- **E2-RC-04** → **OB-037**: 数据库配置了远程归档（archive_command），将WAL日志通过scp/rsync命令传输到远程备份服务器。由于网络中断，归档命令执行失败，返回非零退出码。
- **OB-037** → **OB-025**: 归档命令持续失败，导致已切换的WAL日志文件无法被成功归档和删除。根据GaussDB/openGauss的WAL管理机制，未成功归档的WAL文件会一直保留在pg_xlog（或pg_wal）目录下，导致该目录大小持续增长。
- **OB-025** → **OB-024**: WAL目录（pg_xlog/pg_wal）位于数据库数据盘上。由于WAL文件无法被清理，其占用的磁盘空间不断累积，最终导致整个数据盘的磁盘使用率超过告警阈值。

## 诊断过程

### 告警触发 [T+0m]

DBA收到监控系统告警，提示数据库主节点（IP: 192.168.1.10）的数据盘使用率已达到95%，超过预设的90%阈值。

**观察到的现象**: OB-024

### 排查过程 [T+10m]

DBA登录主节点，首先检查磁盘空间占用分布，发现pg_xlog目录异常巨大。随后检查数据库日志和归档状态。

**观察到的现象**: OB-025, OB-037

**执行的命令**:

```sql
df -h /data
```

```sql
du -sh /data/gaussdb/data/pg_xlog
```

```sql
tail -100 /data/gaussdb/data/pg_log/postgresql-*.log
```

```sql
gsql -p 26000 -d postgres -c "SELECT * FROM pg_stat_archiver;"
```

**关键发现**: 1. /data/gaussdb/data/pg_xlog目录占用超过200GB，远超正常范围。2. 数据库日志中频繁出现 'archive command failed with exit code 1' 错误。3. pg_stat_archiver视图显示 last_failed_wal 和 last_failed_time 字段有值，且 last_archived_time 已停滞很久，failed_count 持续增加。

**考虑的假设**: E2-RC-01, E2-RC-03, E2-RC-04
**排除的假设**: E2-RC-01（备份目标路径磁盘空间不足）：检查远程备份服务器，其归档目录空间充足。, E2-RC-03（备份工具配置错误）：归档命令（scp）的路径和权限配置正确，且之前一直运行正常。

### 根因确认 [T+25m]

DBA测试从数据库服务器到备份服务器的网络连通性和scp命令。

**确认根因**: E2-RC-04
**证据**: 执行 `ping backup_server` 和 `scp /tmp/testfile backup_server:/tmp/` 命令均失败，提示 'Network is unreachable'。进一步检查发现，数据库服务器所在机柜的汇聚交换机因硬件故障导致部分端口中断，恰好影响了数据库服务器与备份服务器之间的网络链路。网络中断导致 archive_command 中的 scp 命令无法执行，WAL日志堆积。

### 修复措施

修复网络并清理积压的WAL日志。

**修复操作**:

- 联系网络团队修复交换机故障，恢复数据库服务器与备份服务器之间的网络连接。
- 网络恢复后，观察 pg_stat_archiver 视图，确认 failed_count 不再增加，last_archived_time 开始更新。
- 手动执行 `gs_ctl checkpoint` 强制创建检查点，以加速旧WAL日志的回收。
- 监控磁盘使用率，确认pg_xlog目录大小逐渐恢复正常，磁盘使用率下降。
- 考虑在 archive_command 中增加超时和重试机制，或配置备用的归档路径以提高容错能力。
