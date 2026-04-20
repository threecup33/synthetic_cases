# 网络中断引发备份失败，间接导致WAL堆积与业务死锁

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `E2-RC-04_EP-LCK_L3` |
| 生成模式 | direct |
| 根因 | E2-RC-04 — 网络中断致远程备份失败 |
| 表象入口 | OB-011 — 死锁日志出现 |
| 入口组 | EP-LCK |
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
  - `archive_command` = `cp %p /archive/%f`
  - `wal_keep_segments` = `1024`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| E2-RC-04 | RC | 网络中断致远程备份失败 | root_cause |
| OB-050 | OB | 备份进程退出码非0 | intermediate |
| OB-053 | OB | 备份文件大小异常（过小或为空） | intermediate |
| OB-025 | OB | WAL目录大小异常增长 | intermediate |
| OB-010 | OB | 锁等待出现 | intermediate |
| OB-011 | OB | 死锁日志出现 | surface |

### 因果边

- **E2-RC-04** → **OB-050**: 远程备份进程（如gs_basebackup）在通过网络传输数据时，因网络中断导致连接异常断开，进程非正常退出，返回非0退出码。
- **OB-050** → **OB-053**: 备份进程因网络中断而异常退出，导致备份流程中断，生成的备份文件不完整，表现为文件大小远小于预期或为空。
- **OB-053** → **OB-025**: 备份文件异常，导致备份验证失败，备份管理脚本（或DBA）决定重试备份。重试的备份进程会再次请求一致性快照，这需要等待新的备份点，期间数据库持续产生WAL日志，而旧的WAL因备份未完成而不能被清理，导致WAL目录占用持续增长。
- **OB-025** → **OB-010**: WAL目录空间持续增长，触发数据库的checkpoint以尝试回收空间。激进的checkpoint需要刷写大量脏页，这会与业务DML操作竞争BufferContentLock等I/O相关锁，导致业务查询出现锁等待。
- **OB-010** → **OB-011**: 高并发业务场景下，多个被checkpoint I/O阻塞的DML事务，如果其锁获取顺序与另一些正常执行的事务的锁获取顺序不一致，就可能形成循环等待，最终被数据库死锁检测机制发现并记录死锁日志。

## 误导假设

### 假设 1: E2-RC-01 — 备份目标路径磁盘空间不足

- 支持该假设的 OB: OB-053
- 排除证据: DBA登录备份服务器，使用`df -h`检查挂载的NFS目录，发现剩余空间充足（>1TB）。同时检查备份日志，未发现"No space left on device"类错误，而是连接超时或断开的错误信息，排除了磁盘空间不足的假设。

## 诊断过程

### 告警触发 [T+0m]

应用监控告警显示多个业务事务因死锁失败。DBA检查数据库日志（$GAUSSLOG/pg_log/dn_*/postgresql-*.log），发现多条`deadlock detected`记录。

**观察到的现象**: OB-011

### 排查过程 [T+10m]

DBA首先排查锁和事务状态。通过gsql连接数据库，查询当前锁等待和长事务。同时，注意到最近有备份任务执行。

**观察到的现象**: OB-010, OB-050, OB-053

**执行的命令**:

```sql
gsql -d postgres -c "SELECT pid, locktype, relation::regclass, mode, granted FROM pg_locks WHERE NOT granted;"
```

```sql
gsql -d postgres -c "SELECT pid, state, query, xact_start, now()-xact_start AS duration FROM pg_stat_activity WHERE state NOT LIKE 'idle' ORDER BY duration DESC;"
```

```sql
tail -100 $GAUSSLOG/pg_log/dn_*/postgresql-*.log | grep -E '(backup|gs_basebackup)'
```

```sql
ls -lh /backup/remote/ | tail -5
```

**关键发现**: 1. 发现多个会话等待`BufferContentLock`。2. 存在运行数小时的长查询，但非直接关联死锁表。3. 日志显示约3小时前开始的`gs_basebackup`进程已退出。4. 远程备份目录下最新的备份文件大小异常，仅几百KB。

**考虑的假设**: E2-RC-01, B2-RC-01, E2-RC-04
**排除的假设**: E2-RC-01：通过检查备份目标服务器磁盘空间，确认空间充足。

### 根因确认 [T+45m]

深入分析备份失败原因和其连锁影响。检查WAL目录大小、备份详细日志及网络状态。

**执行的命令**:

```sql
du -sh $GAUSSDATA/pg_xlog/
```

```sql
grep -A5 -B5 'failed\|error\|timeout' /var/log/gs_basebackup_*.log
```

```sql
ping -c 5 <backup_server_ip>
```

```sql
gsql -d postgres -c "SELECT * FROM dbe_perf.checkpoint;"
```

```sql
gsql -d postgres -c "SELECT pg_size_pretty(pg_xlog_location_diff(pg_current_xlog_location(), replay_location)) AS replication_lag FROM pg_stat_replication;"
```

**确认根因**: E2-RC-04
**证据**: 1. WAL目录大小已达120GB，远超正常范围（OB-025）。2. 备份日志明确记录`'could not receive data from server: Connection timed out'`。3. 对备份服务器的ping测试出现严重丢包和延迟。4. 备库复制延迟正常，排除备库问题导致WAL堆积。证据链表明：网络中断导致远程备份失败(E2-RC-04 -> OB-050 -> OB-053)，触发备份重试和WAL保留机制(OB-025)，进而引发checkpoint I/O争抢(OB-010)，最终在高并发下产生死锁(OB-011)。

### 修复措施

修复网络问题，清理异常备份文件，并手动释放WAL空间。

**修复操作**:

- 联系网络团队修复到备份服务器的网络链路。
- 删除不完整的备份文件：`rm /backup/remote/backup-incomplete.tar`。
- 执行`pg_switch_xlog()`（或openGauss对应函数）切换WAL段，并手动清理部分已归档的旧WAL文件（确保archive_command成功）。
- 在业务低峰期重新发起全量备份：`gs_basebackup -D /backup/remote/full_backup_$(date +%Y%m%d) -h <primary_ip> -p <port> -U backup_user`。
- 考虑为备份任务配置更合理的超时和重试机制，并监控网络质量。
