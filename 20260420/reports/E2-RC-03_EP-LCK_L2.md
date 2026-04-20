# 因备份路径配置错误触发连锁反应导致的死锁告警

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `E2-RC-03_EP-LCK_L2` |
| 生成模式 | direct |
| 根因 | E2-RC-03 — 备份工具配置错误（路径/权限/参数） |
| 表象入口 | OB-011 — 死锁日志出现 |
| 入口组 | EP-LCK |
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
  - `max_connections` = `500`
  - `shared_buffers` = `16GB`
  - `wal_level` = `hot_standby`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| E2-RC-03 | RC | 备份工具配置错误（路径/权限/参数） | root_cause |
| OB-050 | OB | 备份进程退出码非0 | intermediate |
| OB-052 | OB | 备份进程长时间等待AccessShareLock | intermediate |
| OB-011 | OB | 死锁日志出现 | surface |

### 因果边

- **E2-RC-03** → **OB-050**: 使用 gs_basebackup 进行物理备份时，因配置的备份目标路径不存在且进程无创建目录权限，备份进程在尝试写入文件时立即失败并返回非0退出码。
- **OB-050** → **OB-052**: 备份脚本或调度工具（如cron）检测到备份进程异常退出后，按照重试策略立即发起新一轮备份。新的备份进程启动后，需要获取数据库的 AccessShareLock 以开始备份，但此时上一个失败的备份进程可能尚未完全清理其残留的锁状态（或脚本并发控制不当导致多个备份进程同时启动），导致新的备份进程进入锁等待。
- **OB-052** → **OB-011**: 在备份进程 A 等待 AccessShareLock 期间，业务中一个常规的 DDL 操作（如 CREATE INDEX）尝试获取 AccessExclusiveLock，该锁与备份进程等待的 AccessShareLock 冲突。同时，一个正在运行的长查询（持有 AccessShareLock）阻塞了该 DDL。这种“备份进程等锁 -> DDL等锁 -> 长查询持有锁”的循环等待关系，在 GaussDB 的死锁检测机制下被识别并记录到死锁日志中。

## 诊断过程

### 告警触发 [T+0m]

监控系统告警显示数据库主节点日志中出现死锁错误。通过 gsql 连接数据库查询 dbe_perf.STATEMENT 视图，发现相关会话已因死锁被终止，但告警持续。检查 pg_log 日志文件，发现类似 'deadlock detected' 的报错信息，涉及进程包括 gs_basebackup 和业务会话。

**观察到的现象**: OB-011

### 排查过程 [T+15m]

首先排查常规死锁原因。查询 pg_stat_activity 和 pg_locks，确认存在一个运行了数小时的分析型长查询，以及一个被阻塞的 CREATE INDEX 操作。同时，发现多个 gs_basebackup 进程处于 'idle in transaction' 或 'active' 状态，且都在等待同一个关系上的 AccessShareLock。检查备份日志 /var/log/gaussdb/backup.log，发现近期备份任务频繁失败。

**观察到的现象**: OB-052, OB-050

**执行的命令**:

```sql
gsql -d postgres -c "SELECT pid, state, query, wait_event_type, wait_event FROM pg_stat_activity WHERE pid <> pg_backend_pid() ORDER BY state;"
```

```sql
gsql -d postgres -c "SELECT locktype, relation::regclass, mode, granted, pid FROM pg_locks WHERE relation = 'target_table'::regclass::oid;"
```

```sql
tail -100 /var/log/gaussdb/pg_log/postgresql-*.log | grep -A5 -B5 deadlock
```

```sql
tail -50 /var/log/gaussdb/backup.log
```

**关键发现**: 1. 存在长查询持有 AccessShareLock。2. CREATE INDEX 操作在等待 AccessExclusiveLock 被阻塞。3. 多个 gs_basebackup 进程在等待 AccessShareLock。4. 备份日志显示 'could not open file "/backup/data/2024.../base/...": No such file or directory' 错误，且进程退出码为 1。

**考虑的假设**: B3-RC-01, B3-RC-02, E2-RC-02
**排除的假设**: B3-RC-01 (长事务未及时提交持锁): 长查询确实是锁等待链的一环，但非根本触发点。, B3-RC-02 (DDL与DML争锁): DDL操作是死锁参与者，但非始作俑者。, E2-RC-02 (备份期间长事务阻塞备份进程): 长事务确实阻塞了备份，但备份进程在获取锁之前就已因路径错误失败，且出现了异常的多备份进程并发。

### 根因确认 [T+45m]

深入分析备份脚本和配置。发现用于物理备份的 cron 脚本中，gs_basebackup 命令指定的备份目标路径为 '/backup/data/'，但该目录由于存储迁移已被卸载，实际不存在。脚本中未检查路径有效性，且设置了失败后立即重试（retry=3）。同时，脚本缺乏进程锁机制，导致重试时可能并发启动多个备份实例。第一个备份进程因路径错误立即失败(OB-050)，但脚本触发的重试进程与残留进程竞争锁，形成了异常的锁等待(OB-052)，最终与业务锁请求构成死锁环(OB-011)。

**确认根因**: E2-RC-03
**证据**: 1. 备份脚本中 gs_basebackup 命令参数 '-D /backup/data/' 指向不存在的路径。2. 操作系统级别确认 /backup/data 目录不存在且无写入权限。3. 备份日志中连续、短时间内出现多条相同的路径错误和进程退出记录。4. pg_stat_activity 中观察到多个并发的 gs_basebackup 进程PID与备份日志中的失败记录对应。

### 修复措施

修正备份配置，清理异常进程，并优化备份脚本。

**修复操作**:

- 终止所有异常的 gs_basebackup 进程: `pkill -9 gs_basebackup`
- 创建正确的备份目录并设置适当权限: `mkdir -p /new_backup/data && chown omm:dbgrp /new_backup/data`
- 修改备份脚本，将 gs_basebackup 的目标路径参数更正为 '-D /new_backup/data/'。
- 在备份脚本开头增加目录存在性检查和单实例运行锁（使用flock）。
- 调整重试策略，增加重试间隔，避免瞬时并发。
- 手动执行一次备份验证配置正确性: `gs_basebackup -D /new_backup/data/backup_$(date +%Y%m%d) -h 127.0.0.1 -p 5432 -U backup_user`
