# 归档失败引发WAL堆积，最终在备份期间触发死锁

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `E2-RC-05_EP-LCK_L1` |
| 生成模式 | direct |
| 根因 | E2-RC-05 — WAL归档失败致备份不完整 |
| 表象入口 | OB-011 — 死锁日志出现 |
| 入口组 | EP-LCK |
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
  - `archive_mode` = `on`
  - `archive_command` = `scp %p backup_server:/archive_path/%f`
  - `wal_keep_segments` = `64`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| E2-RC-05 | RC | WAL归档失败致备份不完整 | root_cause |
| OB-037 | OB | 归档命令执行失败 | intermediate |
| OB-011 | OB | 死锁日志出现 | surface |

### 因果边

- **E2-RC-05** → **OB-037**: 归档命令配置的远程存储路径权限错误，导致归档进程（archiver）反复尝试执行归档脚本均失败，pg_stat_archiver视图显示last_failed_wal和last_failed_time持续更新。
- **OB-037** → **OB-011**: 由于WAL归档持续失败，导致pg_wal目录中的旧WAL文件无法被清理。当启动gs_basebackup进行物理全量备份时，备份进程需要获取AccessShareLock以读取数据文件，同时需要等待所有未归档的WAL文件被复制。由于WAL文件堆积，备份进程长时间持有锁并等待I/O，与一个正在执行DDL（需要AccessExclusiveLock）的应用事务形成锁等待环，最终被死锁检测器（deadlock detector）发现并记录死锁日志。

## 诊断过程

### 告警触发 [T+0m]

DBA在巡检时，于主库的pg_log日志中发现死锁报错。报错信息显示，一个gs_basebackup进程与一个应用会话（正在执行ALTER TABLE ADD COLUMN）发生死锁，死锁检测器终止了应用会话。

**观察到的现象**: OB-011

### 排查过程 [T+10m]

DBA首先检查当前锁和事务状态，确认死锁已解除。随后检查备份任务状态，发现gs_basebackup进程仍在运行但进度缓慢。检查pg_wal目录大小和归档状态。

**观察到的现象**: OB-025, OB-037

**执行的命令**:

```sql
gsql -d postgres -c "SELECT * FROM dbe_perf.wait_events WHERE wait_event='Lock' AND state='active';"
```

```sql
gsql -d postgres -c "SELECT pid, application_name, state, query FROM pg_stat_activity WHERE application_name LIKE '%gs_basebackup%';"
```

```sql
du -sh /gaussdb/data/db1/pg_wal/
```

```sql
gsql -d postgres -c "SELECT * FROM pg_stat_archiver;"
```

```sql
tail -n 50 /gaussdb/data/db1/pg_log/postgresql-*.log | grep -i archive
```

**关键发现**: 1. 当前无活跃锁等待。2. gs_basebackup进程状态为'active'。3. pg_wal目录大小高达120GB，远超正常范围（wal_keep_segments * 16MB ≈ 1GB）。4. pg_stat_archiver显示last_failed_wal和last_failed_time不断更新，last_archived_time停留在一天前，表明归档已长时间失败。5. 日志中持续出现“archive command failed”错误，提示“Permission denied”。

**考虑的假设**: B2-RC-01, E2-RC-02
**排除的假设**: B2-RC-01：死锁由行锁等待引起。但检查wait_events和pg_locks，未发现与死锁相关的行锁（tuple）等待，且死锁涉及的是对象级AccessShareLock和AccessExclusiveLock，排除。, E2-RC-02：备份被长事务阻塞。检查pg_stat_activity中事务开始时间，未发现运行时间超过备份时长的长事务。且死锁日志显示是锁等待环，而非单方面等待，排除。

### 根因确认 [T+30m]

DBA登录备份服务器，检查归档目标路径。

**确认根因**: E2-RC-05
**证据**: 在备份服务器上执行`ls -ld /archive_path`，发现目录属主和权限被意外修改，导致数据库运行用户（例如`omm`）无写入权限。这正是归档命令（scp）持续返回“Permission denied”的根本原因。由于归档失败，WAL文件在pg_wal目录中无限堆积。当gs_basebackup启动时，需要复制所有这些未归档的WAL文件以保证备份一致性，这个过程耗时极长。在此过程中，备份进程持有的AccessShareLock与应用DDL请求的AccessExclusiveLock形成冲突，在特定时序下触发了死锁检测。

### 修复措施

修复归档路径权限，手动清理积压的WAL（需确保备库已同步），并重新发起备份。

**修复操作**:

- 在备份服务器上执行：`chown omm:dbgrp /archive_path && chmod 750 /archive_path`。
- 在主库上执行：`gsql -d postgres -c \"SELECT pg_switch_wal();\"` 多次，并观察pg_stat_archiver，确认归档恢复成功。
- 监控pg_wal目录大小，确认旧WAL文件被逐步清理。
- 终止当前异常的gs_basebackup进程，待WAL目录大小恢复正常后，重新发起全量备份。
- 将归档命令执行状态加入日常监控。
