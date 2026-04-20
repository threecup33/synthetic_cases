# 主备网络中断导致远程物理备份失败

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `E2-RC-04_EP-BKP_L3` |
| 生成模式 | direct |
| 根因 | E2-RC-04 — 网络中断致远程备份失败 |
| 表象入口 | OB-050 — 备份进程退出码非0 |
| 入口组 | EP-BKP |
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
  - `archive_command` = `scp %p backup_server:/archive_gaussdb/%f`
  - `synchronous_standby_names` = `'standby1'`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| E2-RC-04 | RC | 网络中断致远程备份失败 | root_cause |
| OB-035 | OB | WAL sender进程断开 | intermediate |
| OB-034 | OB | 主备复制延迟持续升高 | intermediate |
| OB-053 | OB | 备份文件大小异常（过小或为空） | intermediate |
| OB-037 | OB | 归档命令执行失败 | intermediate |
| OB-050 | OB | 备份进程退出码非0 | surface |

### 因果边

- **E2-RC-04** → **OB-035**: 主备节点间的网络中断，导致主库的WAL sender进程无法与备库的WAL receiver进程建立或维持TCP连接，进程状态变为断开。
- **OB-035** → **OB-034**: WAL sender进程断开，主库产生的WAL日志无法通过网络发送到备库，导致备库的replay_lsn与主库的sent_lsn差距持续拉大，复制延迟持续升高。
- **OB-034** → **OB-037**: 主备复制延迟持续升高，导致主库的WAL日志无法及时清理。当执行远程备份（如gs_basebackup）时，备份进程需要确保所有必需的WAL日志都已归档到远程存储。由于网络中断，归档命令（archive_command）无法将WAL日志推送到远程归档目录，导致归档命令执行失败。
- **OB-037** → **OB-053**: 归档命令执行失败，导致备份进程（gs_basebackup）在等待必需的WAL日志归档时超时或失败，备份过程被中断，最终生成的备份文件不完整，表现为文件大小异常（远小于预期或为空）。
- **OB-053** → **OB-050**: 备份进程（gs_basebackup）因无法获取完整的备份数据（WAL日志缺失），最终以非0的退出码（如1）异常退出，表示备份任务失败。

## 误导假设

### 假设 1: E2-RC-01 — 备份目标路径磁盘空间不足

- 支持该假设的 OB: OB-053
- 排除证据: DBA登录到远程备份存储服务器，使用`df -h`命令检查目标挂载点`/backup/gaussdb`的磁盘使用率，发现剩余空间超过500GB，远大于数据库总大小（约200GB）。同时检查备份日志，未发现与‘No space left on device’相关的错误信息。因此排除了磁盘空间不足的假设。

## 诊断过程

### 告警触发 [T+0m]

DBA收到监控系统告警，显示凌晨的定时物理备份任务失败。备份脚本日志显示gs_basebackup命令以退出码1结束。

**观察到的现象**: OB-050

### 排查过程 [T+10m]

DBA首先检查备份日志，发现备份进程在开始传输数据文件后不久就报错退出。初步怀疑是目标磁盘空间不足或网络问题。检查备份文件，发现其大小异常。同时，监控系统显示主备复制延迟告警。

**观察到的现象**: OB-053, OB-035, OB-034

**执行的命令**:

```sql
ls -lh /backup/gaussdb/full_20241115.tar
```

```sql
tail -100 /var/log/gaussdb/backup.log
```

```sql
gsql -p 26000 -d postgres -c "SELECT pid, state, sent_location, write_location, flush_location, replay_location FROM pg_stat_get_wal_senders();"
```

```sql
gsql -p 26000 -d postgres -c "SELECT * FROM pg_stat_replication;"
```

**关键发现**: 备份文件`full_20241115.tar`大小仅为15MB，远小于正常的200GB。`pg_stat_get_wal_senders`视图显示WAL sender进程的state为‘disconnected’。`pg_stat_replication`视图无记录，确认主备连接已断开。复制延迟监控图表显示延迟从备份开始时间点急剧上升并持续。

**考虑的假设**: E2-RC-01, E2-RC-04
**排除的假设**: E2-RC-01 (通过检查远程备份服务器磁盘空间排除)

### 根因确认 [T+25m]

DBA进一步检查主备网络连通性和数据库归档状态。发现由于归档命令依赖的网络同样中断，导致WAL日志无法归档，进而使得依赖完整WAL链的备份进程失败。

**确认根因**: E2-RC-04
**证据**: 1. 在主库执行`ping -c 4 standby_ip`和`ping -c 4 backup_server_ip`均超时，确认到备库和备份服务器的网络中断。2. 检查数据库日志`pg_log/postgresql-2024-11-15_000000.log`，发现大量‘could not connect to server: Connection timed out’错误，对应archive_command执行失败。3. 综合网络测试结果、WAL sender断开状态、归档失败日志以及备份文件异常，确认根因为网络中断导致远程备份失败。

### 修复措施

联系网络团队修复主库节点与备库、备份存储服务器之间的网络链路。网络恢复后，主备复制自动重连，延迟逐渐消除。手动执行一次归档命令测试成功。最后重新执行备份任务，成功完成。

**修复操作**:

- 联系网络团队诊断并修复交换机故障
- 网络恢复后，观察`pg_stat_replication`视图确认主备连接重建
- 手动执行测试：`scp $PGDATA/pg_wal/0000000100000001000000DE backup_server:/archive_gaussdb/`
- 重新启动备份任务：`gs_basebackup -D /backup/gaussdb/new_full -h primary_ip -p 26000 -U backup_user -W`
