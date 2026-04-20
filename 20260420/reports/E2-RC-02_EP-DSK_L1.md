# 长事务阻塞全量备份导致WAL堆积与磁盘空间告警

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `E2-RC-02_EP-DSK_L1` |
| 生成模式 | direct |
| 根因 | E2-RC-02 — 备份期间长事务阻塞备份进程 |
| 表象入口 | OB-024 — 磁盘使用率超过阈值 |
| 入口组 | EP-DSK |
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
  - `wal_keep_segments` = `1024`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| E2-RC-02 | RC | 备份期间长事务阻塞备份进程 | root_cause |
| OB-025 | OB | WAL目录大小异常增长 | intermediate |
| OB-024 | OB | 磁盘使用率超过阈值 | surface |

### 因果边

- **E2-RC-02** → **OB-025**: gs_basebackup 备份进程需要获取 AccessShareLock 锁来确保备份一致性。一个未提交的长事务持有该锁，导致备份进程长时间等待。在此期间，数据库持续产生新的 WAL 日志，但由于备份进程未完成，无法触发旧的 WAL 日志的清理（如通过 pg_archivecleanup），导致 pg_xlog 目录大小持续累积。
- **OB-025** → **OB-024**: WAL 日志目录（pg_xlog）位于数据盘上。由于备份进程被阻塞，WAL 日志无法被正常归档和清理，其占用的磁盘空间持续线性增长，最终导致数据盘使用率超过告警阈值（如 90%）。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发磁盘使用率告警，显示主库数据盘使用率达到 92%，超过 90% 的告警阈值。告警信息显示磁盘空间在过去 3 小时内快速增长。

**观察到的现象**: OB-024

### 排查过程 [T+10m]

DBA 登录主库节点，首先检查数据目录下各子目录的磁盘占用情况，发现 pg_xlog 目录异常巨大。随后检查备份任务状态和数据库活动会话，寻找可能导致 WAL 堆积的原因。

**观察到的现象**: OB-025, OB-005

**执行的命令**:

```sql
df -h /data/gaussdb/data
```

```sql
du -sh /data/gaussdb/data/pg_xlog/* | sort -rh | head -10
```

```sql
ps -ef | grep gs_basebackup
```

```sql
gsql -p 26000 -d postgres -c "SELECT pid, usename, application_name, state, query_start, query FROM pg_stat_activity WHERE state != 'idle' ORDER BY query_start;"
```

```sql
gsql -p 26000 -d postgres -c "SELECT pg_current_xlog_location(), pg_xlogfile_name(pg_current_xlog_location());"
```

```sql
gsql -p 26000 -d postgres -c "SELECT * FROM pg_locks WHERE NOT granted;"
```

```sql
gsql -p 26000 -d postgres -c "SELECT pid, mode, granted, relation::regclass FROM pg_locks l JOIN pg_stat_activity a ON l.pid = a.pid WHERE a.query LIKE '%gs_basebackup%' AND mode = 'AccessShareLock' AND NOT granted;"
```

**关键发现**: 1. pg_xlog 目录占用超过 200GB，远超正常范围。2. 发现一个 gs_basebackup 进程已运行超过 4 小时，状态为 active。3. 活动会话查询显示一个来自应用的用户会话，其 query_start 时间早于备份开始时间，且状态为 'idle in transaction'，查询内容为一个未提交的 UPDATE 语句。4. 锁查询显示，gs_basebackup 进程正在等待 AccessShareLock，而该锁被那个长事务会话持有。

**考虑的假设**: E2-RC-01, C3-RC-06, E2-RC-02
**排除的假设**: E2-RC-01 (备份目标路径磁盘空间不足): 检查备份命令输出和日志，备份目标路径空间充足，且备份文件尚未开始生成。, C3-RC-06 (主备复制延迟致主库保留WAL无法回收): 检查备库复制状态（`gs_ctl query -D /data/gaussdb/data`），显示 replay_lsn 与主库 sent_lsn 差距很小，复制延迟正常，排除此原因。

### 根因确认 [T+30m]

结合排查结果，确认根因是一个未提交的长事务阻塞了 gs_basebackup 进程获取 AccessShareLock，导致备份进程挂起。备份进程的挂起又阻碍了 WAL 日志的正常轮转和清理，最终引发 WAL 目录膨胀并耗尽磁盘空间。

**确认根因**: E2-RC-02
**证据**: 1. 锁等待关系明确：gs_basebackup 进程的 pid 在 pg_locks 视图中显示为等待 AccessShareLock，且 granted 为 false。持有该锁的 pid 对应那个 'idle in transaction' 的长事务会话。2. 时间线吻合：长事务的开始时间早于备份开始时间。3. WAL 增长曲线与备份挂起时间点吻合。

### 修复措施

首先联系应用方确认后，终止了阻塞备份的长事务。随后备份进程成功获取锁并继续执行，完成后 WAL 日志被正常清理。同时，为避免未来发生，优化了应用事务提交逻辑并设置了 idle_in_transaction_session_timeout 参数。

**修复操作**:

- 使用 `SELECT pg_terminate_backend(<长事务pid>);` 终止阻塞备份的长事务会话。
- 监控 gs_basebackup 进程恢复执行并成功完成。
- 观察 pg_xlog 目录大小在备份完成后开始下降，磁盘使用率恢复正常。
- 在 postgresql.conf 中设置 `idle_in_transaction_session_timeout = '10min'` 并重启生效。
- 与应用团队沟通，优化代码逻辑，避免开启长时间不提交的事务。
