# 备份文件堆积致磁盘满，引发主备复制延迟告警

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `C3-RC-04_EP-REP_L1` |
| 生成模式 | direct |
| 根因 | C3-RC-04 — 备份文件未定期清理 |
| 表象入口 | OB-034 — 主备复制延迟持续升高 |
| 入口组 | EP-REP |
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
  - `wal_level` = `hot_standby`
  - `archive_mode` = `on`
  - `archive_command` = `cp %p /archive/%f`
  - `data_directory` = `/gaussdb/data/dn1`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| C3-RC-04 | RC | 备份文件未定期清理 | root_cause |
| OB-024 | OB | 磁盘使用率超过阈值 | intermediate |
| OB-034 | OB | 主备复制延迟持续升高 | surface |

### 因果边

- **C3-RC-04** → **OB-024**: 备份脚本未配置清理策略，导致备份文件（gs_dump/gs_basebackup输出）在数据盘上持续累积，占用了大量磁盘空间，最终使磁盘使用率超过95%的告警阈值。
- **OB-024** → **OB-034**: 主库数据盘空间不足，导致WAL日志写入和归档操作变慢。备库的WAL接收进程（WAL receiver）和回放进程（startup）因无法及时获取或应用WAL日志，导致备库的replay_lsn持续落后于主库的sent_lsn，复制延迟持续升高。

## 诊断过程

### 告警触发 [T+0m]

监控平台触发告警，显示备库复制延迟持续升高，延迟时间从几分钟增长到超过30分钟。同时收到磁盘使用率超过95%的告警，告警对象为主库节点。

**观察到的现象**: OB-034

### 排查过程 [T+10m]

首先登录主库，检查复制状态和磁盘空间。发现备库的replay_lsn明显落后。同时发现数据目录所在分区的磁盘使用率高达98%。

**观察到的现象**: OB-034, OB-024

**执行的命令**:

```sql
gsql -d postgres -c "SELECT pid, application_name, client_addr, state, sync_state, sent_lsn, write_lsn, flush_lsn, replay_lsn FROM pg_stat_replication;"
```

```sql
df -h /gaussdb
```

```sql
du -sh /gaussdb/data/dn1/pg_xlog /gaussdb/data/dn1/archive /gaussdb/backup/* 2>/dev/null | sort -hr
```

**关键发现**: 1. pg_stat_replication显示备库replay_lsn落后sent_lsn约500MB。2. /gaussdb分区使用率98%。3. 发现/gaussdb/backup目录下有大量历史备份文件，占用空间超过200GB，最近修改时间显示为过去几个月每日的备份。

**考虑的假设**: C3-RC-06, E1-RC-01, C3-RC-04
**排除的假设**: C3-RC-06 (主备复制延迟致主库保留WAL无法回收)：检查pg_xlog目录大小正常，且未发现旧的WAL段文件因备库延迟而无法被清理的迹象。, E1-RC-01 (网络带宽不足致同步延迟)：检查主备网络带宽使用率正常，ping延迟无异常，排除网络瓶颈。

### 根因确认 [T+25m]

深入排查磁盘空间占用源头，确认是备份文件堆积导致。检查备份脚本和计划任务，发现脚本只执行备份，未包含清理过期备份的逻辑。

**确认根因**: C3-RC-04
**证据**: 1. `ls -la /gaussdb/backup/` 显示有超过60个以日期命名的备份目录（如 full_backup_2024-08-01）。2. 检查crontab (`crontab -l`) 发现每日执行备份的条目为 `0 2 * * * /opt/scripts/backup_db.sh`。3. 查看备份脚本 `/opt/scripts/backup_db.sh`，内容仅为执行 `gs_basebackup -D /gaussdb/backup/full_backup_$(date +%Y-%m-%d)`，脚本内无任何删除旧备份的代码。磁盘空间不足直接导致WAL写入和同步效率下降。

### 修复措施

紧急清理过期备份文件以释放磁盘空间，并修改备份脚本加入定期清理逻辑。

**修复操作**:

- 紧急删除/gaussdb/backup目录下30天前的备份文件：`find /gaussdb/backup -type d -name 'full_backup_*' -mtime +30 -exec rm -rf {} \;`
- 磁盘空间释放后，观察pg_stat_replication，备库延迟开始快速下降，约15分钟后追平。
- 修改备份脚本 `/opt/scripts/backup_db.sh`，在备份命令后添加清理逻辑：`find /gaussdb/backup -type d -name 'full_backup_*' -mtime +7 -exec rm -rf {} \;`，并设置保留最近7天的备份。
- 将磁盘空间使用率纳入日常巡检项，并设置更严格的告警阈值（如85%）。
