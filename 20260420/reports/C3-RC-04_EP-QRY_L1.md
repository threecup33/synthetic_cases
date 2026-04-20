# 备份文件堆积致磁盘满，引发业务查询响应缓慢

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `C3-RC-04_EP-QRY_L1` |
| 生成模式 | direct |
| 根因 | C3-RC-04 — 备份文件未定期清理 |
| 表象入口 | OB-004 — 查询响应时间异常升高 |
| 入口组 | EP-QRY |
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
  - `data_directory` = `/gaussdb/data`
  - `archive_command` = `cp %p /gaussdb/backup/wal_archive/%f`
  - `enable_incremental_checkpoint` = `on`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| C3-RC-04 | RC | 备份文件未定期清理 | root_cause |
| OB-024 | OB | 磁盘使用率超过阈值 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | surface |

### 因果边

- **C3-RC-04** → **OB-024**: 备份文件未按计划清理，导致备份目录所在磁盘分区空间被历史备份文件持续占用，可用空间不断减少，最终超过设定的告警阈值（如90%）。
- **OB-024** → **OB-004**: 磁盘可用空间严重不足，导致数据库进程在写入临时文件、扩展数据文件或WAL日志时，I/O操作因等待磁盘空间分配而出现严重延迟，进而拖慢所有依赖磁盘I/O的查询响应速度。

## 诊断过程

### 告警触发 [T+0m]

DBA收到应用团队告警，多个关键业务查询响应时间从平时的毫秒级飙升至数十秒，部分前端页面超时。通过gsql连接到数据库，执行简单查询也感觉明显卡顿。

**观察到的现象**: OB-004

### 排查过程 [T+10m]

首先怀疑是数据库内部性能问题。检查pg_stat_activity，发现大量查询状态为‘active’，但等待事件并非锁等待，而是‘DataFileWrite’。检查数据库大小和表膨胀情况。

**观察到的现象**: OB-018

**执行的命令**:

```sql
gsql -d postgres -c "SELECT pid, query, state, wait_event_type, wait_event FROM pg_stat_activity WHERE state = 'active' AND pid <> pg_backend_pid();"
```

```sql
gsql -d postgres -c "SELECT datname, pg_database_size(datname) FROM pg_database ORDER BY 2 DESC;"
```

```sql
gsql -d postgres -c "SELECT schemaname, tablename, n_dead_tup, n_live_tup FROM pg_stat_user_tables ORDER BY n_dead_tup DESC LIMIT 10;"
```

**关键发现**: 活跃查询确实在等待数据文件写入。数据库总大小（约500GB）与历史监控数据相比未出现异常突增。死元组比例正常，排除表膨胀导致空间快速增长的假设。

**考虑的假设**: C3-RC-03, B1-RC-06
**排除的假设**: C3-RC-03：表/索引膨胀致空间持续增长。证据：pg_stat_user_tables显示n_dead_tup比例不高，且pg_database_size未显著增长。, B1-RC-06：autovacuum清理速率追不上写入产生死元组速率。证据：同上，死元组数量稳定，且autovacuum进程运行正常。

### 根因确认 [T+25m]

将排查重点转向存储层面。检查数据库所在服务器的磁盘使用情况，发现数据盘使用率已达98%。进一步定位占用空间的具体目录。

**确认根因**: C3-RC-04
**证据**: 执行`df -h`发现`/gaussdb`挂载点使用率98%。执行`du -sh /gaussdb/*`发现`/gaussdb/backup`目录占用超过1TB空间。检查该目录，发现大量按日期命名的`gs_basebackup`全量备份文件（如`backup_20240101.tar`、`backup_20240108.tar`...），最早的备份可追溯到半年前。备份策略要求保留最近4份，但清理脚本因crontab配置错误已失效数月，导致历史备份文件从未被删除。磁盘可用空间不足导致数据库I/O性能急剧下降。

### 修复措施

立即清理过期的备份文件以释放磁盘空间，修复备份清理脚本，并加强磁盘空间监控。

**修复操作**:

- 1. 根据备份保留策略（保留最近4次），手动删除`/gaussdb/backup`目录下除最近4次以外的所有全量备份文件。
- 2. 修复失效的crontab任务，确保备份清理脚本能定期执行。
- 3. 在监控平台为数据库服务器磁盘使用率添加更严格的阈值告警（如>85%）。
- 4. 观察磁盘使用率下降后，数据库查询响应时间迅速恢复正常。
