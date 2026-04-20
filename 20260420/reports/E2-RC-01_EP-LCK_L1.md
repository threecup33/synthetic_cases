# 因备份磁盘空间不足导致备份进程异常退出并引发死锁

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `E2-RC-01_EP-LCK_L1` |
| 生成模式 | direct |
| 根因 | E2-RC-01 — 备份目标路径磁盘空间不足 |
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
  - `archive_command` = `cp %p /archive/%f`
  - `lock_timeout` = `1min`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| E2-RC-01 | RC | 备份目标路径磁盘空间不足 | root_cause |
| OB-050 | OB | 备份进程退出码非0 | intermediate |
| OB-011 | OB | 死锁日志出现 | surface |

### 因果边

- **E2-RC-01** → **OB-050**: 使用 gs_basebackup 进行物理备份时，由于目标路径磁盘空间不足，备份进程在写入数据文件时因磁盘满错误而异常退出，返回非零退出码。
- **OB-050** → **OB-011**: 备份进程异常退出时，其持有的 AccessShareLock 锁未能正常释放。此时，一个并发的 DDL 操作（如 ALTER TABLE）尝试获取 AccessExclusiveLock 锁，而另一个正在运行的查询持有 AccessShareLock 锁并等待 DDL 释放锁，形成了循环等待，从而在数据库日志中产生了死锁记录。

## 诊断过程

### 告警触发 [T+0m]

DBA 收到应用告警，显示数据库连接超时。检查数据库主节点日志（$GAUSSLOG/pg_log/），发现大量死锁（deadlock detected）错误日志。

**观察到的现象**: OB-011

### 排查过程 [T+10m]

DBA 登录主节点，首先检查当前锁等待和活动会话情况。

**观察到的现象**: OB-010, OB-011

**执行的命令**:

```sql
gsql -d postgres -c "SELECT pid, locktype, relation::regclass, mode, granted, fastpath FROM pg_locks WHERE NOT granted;"
```

```sql
gsql -d postgres -c "SELECT pid, state, query, wait_event_type, wait_event FROM pg_stat_activity WHERE state != 'idle' ORDER BY pid;"
```

```sql
gsql -d postgres -c "SELECT pg_read_file('pg_log/postgresql-'||to_char(current_date, 'YYYY-MM-DD')||'.log') FROM generate_series(1,1) WHERE strpos(pg_read_file('pg_log/postgresql-'||to_char(current_date, 'YYYY-MM-DD')||'.log'), 'deadlock') > 0 LIMIT 1;"
```

**关键发现**: 发现一个 ALTER TABLE 语句在等待 AccessExclusiveLock，一个 SELECT 查询在等待 AccessShareLock，而一个 gs_basebackup 进程（PID 已不存在）在死锁日志中被提及持有 AccessShareLock。检查系统进程，发现 gs_basebackup 进程已消失。

**考虑的假设**: B3-RC-01, B3-RC-02, E2-RC-02
**排除的假设**: B3-RC-01 (长事务未提交持锁)：检查 pg_stat_activity 未发现异常长事务。, B3-RC-02 (DDL与DML争锁)：确实是DDL与查询争锁，但根本触发点是备份进程异常。, E2-RC-02 (备份期间长事务阻塞备份进程)：检查发现备份进程已退出，并非被阻塞。

### 根因确认 [T+25m]

DBA 追溯 gs_basebackup 进程的日志和退出状态。

**确认根因**: E2-RC-01
**证据**: 1. 在操作系统日志（/var/log/messages）中发现 gs_basebackup 进程因“No space left on device”错误而退出的记录。2. 检查备份目标目录（/backup/gaussdb/）的磁盘使用率：`df -h /backup` 显示使用率为 100%。3. 检查备份日志文件（/backup/gaussdb/backup.log），最后一行显示“could not write to file "/backup/gaussdb/base/...": No space left on device”。4. 该备份进程的启动时间与死锁日志中首次出现死锁的时间点吻合。

### 修复措施

清理备份目标磁盘空间并重新发起备份，同时处理死锁会话。

**修复操作**:

- 1. 清理 /backup/gaussdb/ 目录下的过期备份文件，释放磁盘空间。
- 2. 在数据库主节点上，使用 `SELECT pg_terminate_backend(pid)` 终止陷入死锁等待的 ALTER TABLE 和 SELECT 会话。
- 3. 重新规划备份策略，增加磁盘空间监控告警，并确保备份目录有充足空间。
- 4. 在业务低峰期重新执行 gs_basebackup 命令进行全量备份。
