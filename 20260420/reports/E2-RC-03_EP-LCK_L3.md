# 因gs_basebackup路径配置错误引发连锁锁等待与死锁

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `E2-RC-03_EP-LCK_L3` |
| 生成模式 | direct |
| 根因 | E2-RC-03 — 备份工具配置错误（路径/权限/参数） |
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
  - `lock_timeout` = `1min`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| E2-RC-03 | RC | 备份工具配置错误（路径/权限/参数） | root_cause |
| OB-050 | OB | 备份进程退出码非0 | intermediate |
| OB-052 | OB | 备份进程长时间等待AccessShareLock | intermediate |
| OB-010 | OB | 锁等待出现 | intermediate |
| OB-011 | OB | 死锁日志出现 | surface |
| OB-053 | OB | 备份文件大小异常（过小或为空） | intermediate |

### 因果边

- **E2-RC-03** → **OB-050**: gs_basebackup命令因配置了错误的备份目标路径（指向一个不存在的目录）而无法创建备份文件，导致进程异常退出，返回非0退出码。
- **OB-050** → **OB-053**: 备份进程因路径错误而提前退出，导致备份文件创建失败或写入不完整，最终生成的备份文件大小异常（过小或为空）。
- **OB-053** → **OB-052**: 备份进程退出后，调度脚本（如cron job）检测到备份失败，立即尝试重试。重试的备份进程启动后，需要获取数据库的AccessShareLock以开始备份，但此时可能正与其它事务形成锁等待。
- **OB-052** → **OB-010**: 备份进程长时间等待AccessShareLock，阻塞了后续需要获取该锁的其它会话，在pg_stat_activity中观察到锁等待事件。
- **OB-010** → **OB-011**: 锁等待链中的两个或多个事务（可能包括备份进程和业务事务）因资源请求顺序不一致，最终形成了循环等待，触发了数据库的死锁检测机制，在pg_log中生成死锁日志。

## 误导假设

### 假设 1: E2-RC-01 — 备份目标路径磁盘空间不足

- 支持该假设的 OB: OB-053
- 排除证据: DBA检查备份目标挂载点磁盘空间，使用`df -h /backup`命令发现剩余空间超过500GB，远大于数据库大小。同时检查备份日志，错误信息为'could not open file "/backup/gaussdb_full_20240527/base.tar.gz": No such file or directory'，而非'No space left on device'，排除了磁盘空间不足的假设。

## 诊断过程

### 告警触发 [T+0m]

DBA收到应用告警，多个业务事务因死锁失败。检查数据库日志（pg_log/postgresql-2024-05-27_*.log），发现多条'deadlock detected'错误记录。

**观察到的现象**: OB-011

### 排查过程 [T+5m]

首先排查锁争用情况。使用gsql连接数据库，查询当前锁等待和活动会话。

**观察到的现象**: OB-010, OB-052

**执行的命令**:

```sql
gsql -d postgres -c "SELECT pid, locktype, relation::regclass, mode, granted, wait_event FROM pg_locks WHERE NOT granted;"
```

```sql
gsql -d postgres -c "SELECT pid, query, state, wait_event_type, wait_event FROM pg_stat_activity WHERE state = 'active' AND pid <> pg_backend_pid();"
```

**关键发现**: 发现一个pid为`7890`的会话处于`active`状态，其查询为`gs_basebackup`命令，等待事件类型为`Lock`，等待事件为`relation`。同时，另一个业务事务（pid=7891）在等待同一个表上的锁。初步判断备份进程被卷入了锁争用。

**考虑的假设**: E2-RC-01, E2-RC-02, E2-RC-03
**排除的假设**: E2-RC-02: 检查长事务，`SELECT pid, xact_start, now()-xact_start as duration, query FROM pg_stat_activity WHERE state = 'active' ORDER BY duration DESC;` 未发现明显长于备份进程启动时间的事务。

### 排查过程 [T+20m]

进一步检查备份任务状态和日志。发现备份文件异常，并追溯备份进程历史。

**观察到的现象**: OB-050, OB-053

**执行的命令**:

```sql
ls -lh /backup/gaussdb_full_20240527/
```

```sql
tail -50 /var/log/cron
```

```sql
journalctl -u gaussdb-backup.service --since "2 hours ago"
```

```sql
gsql -d postgres -c "SELECT application_name, backend_start, state FROM pg_stat_activity WHERE application_name LIKE '%basebackup%';"
```

```sql
ps aux | grep basebackup
```

**关键发现**: 1. 备份目录`/backup/gaussdb_full_20240527/`存在，但其中的`base.tar.gz`文件大小仅为2KB，明显异常（OB-053）。2. 系统日志显示备份服务在计划时间启动，但很快退出，并在1分钟后被监控脚本自动重启。3. 当前存在一个`gs_basebackup`进程，但更早的日志显示前一个进程以非0退出码结束（OB-050）。这引发了关于备份失败的初步假设。

**考虑的假设**: E2-RC-01
**排除的假设**: E2-RC-01: 通过`df -h /backup`和检查备份日志具体错误信息，排除了磁盘空间不足的可能。

### 根因确认 [T+35m]

深入分析首次备份失败的根本原因。检查备份脚本的配置和首次失败的错误输出。

**执行的命令**:

```sql
cat /etc/gaussdb/backup.conf | grep TARGET_DIR
```

```sql
grep -A5 -B5 'could not open file' /var/log/gaussdb/backup_20240527.log
```

**确认根因**: E2-RC-03
**证据**: 备份配置文件`/etc/gaussdb/backup.conf`中设置的`TARGET_DIR`为`/backup/gaussdb_full_20240527`。然而，首次执行备份的日志明确显示错误：`could not open file "/backup/gaussdb_full_20240527/base.tar.gz": No such file or directory`。经核查，该目录在首次备份前并未被创建。备份脚本中缺少`mkdir -p $TARGET_DIR`的步骤，导致`gs_basebackup`命令因路径不存在而失败。失败后进程退出（OB-050），生成无效备份文件（OB-053）。监控脚本立即重试，重试进程在启动时尝试获取AccessShareLock（OB-052），与当时正在运行的一个业务事务形成锁竞争，最终演变为死锁（OB-011）。

### 修复措施

修复备份配置和流程，并解除当前死锁。

**修复操作**:

- 1. 终止当前锁定的备份进程：`SELECT pg_terminate_backend(7890);`
- 2. 修改备份脚本，在调用`gs_basebackup`命令前增加目录创建和存在性检查：`mkdir -p ${TARGET_DIR} && chown gaussdba:gaussdba ${TARGET_DIR}`
- 3. 在备份脚本中添加错误处理逻辑，避免失败后立即重试导致锁冲突加剧。
- 4. 手动清理无效的备份文件，并验证修复后的备份脚本能成功运行一次完整备份。
