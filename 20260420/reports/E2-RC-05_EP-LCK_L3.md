# 归档脚本权限错误引发WAL积压，导致备份失败并间接触发应用死锁

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `E2-RC-05_EP-LCK_L3` |
| 生成模式 | direct |
| 根因 | E2-RC-05 — WAL归档失败致备份不完整 |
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
  - `archive_command` = `'cp %p /archive/%f'`
  - `wal_keep_segments` = `64`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| E2-RC-05 | RC | WAL归档失败致备份不完整 | root_cause |
| OB-037 | OB | 归档命令执行失败 | intermediate |
| OB-025 | OB | WAL目录大小异常增长 | intermediate |
| OB-050 | OB | 备份进程退出码非0 | intermediate |
| OB-053 | OB | 备份文件大小异常（过小或为空） | intermediate |
| OB-011 | OB | 死锁日志出现 | surface |

### 因果边

- **E2-RC-05** → **OB-037**: 由于归档脚本中使用的远程存储挂载点权限配置错误，导致归档进程（archiver）在执行归档命令时因权限不足而失败，无法将已写满的WAL段文件移动到归档目录。
- **OB-037** → **OB-025**: 归档命令持续失败，导致pg_xlog（或pg_wal）目录下的WAL文件无法被清理，新的WAL文件持续生成，使得WAL目录占用的磁盘空间迅速增长。
- **OB-025** → **OB-050**: 当执行gs_basebackup进行物理备份时，备份进程需要读取所有数据文件和WAL文件。由于WAL目录异常增长，备份进程在读取和处理大量积压的WAL文件时，因等待I/O或处理超时而异常退出，返回非0退出码。
- **OB-050** → **OB-053**: 备份进程在完成数据文件拷贝前因WAL处理问题而异常退出，导致生成的备份文件不完整，文件大小远小于预期或为空。
- **OB-053** → **OB-011**: 应用端监控到备份失败后，自动触发了一个数据一致性校验任务。该任务与一个正在进行的批量数据导入事务（持有大量行锁）同时访问同一批数据行，由于锁获取顺序不一致，触发了数据库死锁，死锁检测器将其记录在日志中。

## 误导假设

### 假设 1: E2-RC-01 — 备份目标路径磁盘空间不足

- 支持该假设的 OB: OB-050, OB-053
- 排除证据: DBA检查备份目标路径（/backup/gaussdb/）的磁盘空间，使用命令 `df -h /backup` 发现剩余空间超过500GB，远大于数据库总大小。同时检查gs_basebackup日志，未发现与磁盘空间不足相关的错误信息，错误信息指向的是WAL文件处理阶段。

## 诊断过程

### 告警触发 [T+0m]

DBA收到应用告警，显示应用日志中出现数据库死锁错误（Deadlock detected）。同时，夜间备份任务的失败告警也一并触发。

**观察到的现象**: OB-011, OB-050

### 排查过程 [T+15m]

DBA首先登录主库，检查死锁日志和备份失败原因。先确认死锁是否由业务逻辑引起，同时并行调查备份失败的根本原因。

**观察到的现象**: OB-011, OB-050, OB-053

**执行的命令**:

```sql
gsql -d postgres -c "SELECT * FROM dbe_perf.wait_events WHERE wait_event='DeadLock' ORDER BY event_time DESC LIMIT 5;"
```

```sql
tail -100 /var/log/gaussdb/pg_log/postgresql-*.log | grep -A 5 -B 5 'deadlock'
```

```sql
cat /opt/backup/logs/gs_basebackup_$(date +%Y%m%d).log
```

```sql
ls -lh /backup/gaussdb/full_backup_$(date +%Y%m%d).tar.gz
```

**关键发现**: 1. 死锁日志显示是两个会话在竞争同一批数据行的锁，其中一个会话来自数据导入任务，另一个来自名为'backup_verify'的应用任务。2. gs_basebackup日志显示进程在'waiting for all required WAL segments to be archived'阶段超时后退出，退出码为1。3. 生成的备份文件大小仅为1.2GB，而数据库总大小约为200GB。

**考虑的假设**: E2-RC-01, E2-RC-05
**排除的假设**: E2-RC-01 (备份目标路径磁盘空间不足)，通过检查备份路径磁盘空间充足且日志无空间不足报错排除。

### 根因确认 [T+45m]

DBA将调查重点转向WAL归档。检查归档状态和WAL目录，发现大量未归档的WAL文件。进一步检查归档命令的执行情况。

**确认根因**: E2-RC-05
**证据**: 1. 执行 `gsql -d postgres -c "SELECT * FROM pg_stat_archiver;"` 发现'last_failed_time'持续更新，'last_failed_wal'不为空，'failed_count'很高。2. 检查WAL目录：`du -sh /gaussdb/data/db1/pg_xlog` 显示大小超过300GB，远超正常范围。3. 手动测试归档命令：`sudo -u gaussdb cp /gaussdb/data/db1/pg_xlog/0000000100000001000000AA /archive/` 失败，提示'Permission denied'。4. 检查发现归档目标目录 `/archive` 的属主被误修改为root，而归档进程以gaussdb用户运行，导致无写入权限。

### 修复措施

修复归档目录权限，清理积压WAL，并重新执行备份。同时建议应用将数据校验任务与数据导入任务在时间上错开。

**修复操作**:

- chown gaussdb:gaussdb /archive
- 手动执行归档积压的WAL文件（需评估空间）：`for file in /gaussdb/data/db1/pg_xlog/0000000100000001*; do sudo -u gaussdb cp $file /archive/; done`
- 重启归档进程（或发送SIGHUP信号给gaussdb主进程）使配置生效：`gs_ctl reload -D /gaussdb/data/db1`
- 监控 `pg_stat_archiver` 视图确认归档恢复正常。
- 重新执行成功的gs_basebackup备份任务。
- 与应用团队沟通，调整'backup_verify'任务的触发时机，避免与批量数据导入同时运行。
