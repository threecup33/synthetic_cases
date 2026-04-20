# 长事务阻塞gs_basebackup导致归档失败与主备延迟

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `E2-RC-02_EP-REP_L2` |
| 生成模式 | direct |
| 根因 | E2-RC-02 — 备份期间长事务阻塞备份进程 |
| 表象入口 | OB-034 — 主备复制延迟持续升高 |
| 入口组 | EP-REP |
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
  - `archive_mode` = `on`
  - `archive_command` = `cp %p /archive/%f`
  - `wal_keep_segments` = `1024`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| E2-RC-02 | RC | 备份期间长事务阻塞备份进程 | root_cause |
| OB-052 | OB | 备份进程长时间等待AccessShareLock | intermediate |
| OB-037 | OB | 归档命令执行失败 | intermediate |
| OB-034 | OB | 主备复制延迟持续升高 | surface |

### 因果边

- **E2-RC-02** → **OB-052**: gs_basebackup备份进程启动时，需要获取数据库级的AccessShareLock以获取一致性快照。一个未提交的长事务（例如批量数据导入）会持有AccessExclusiveLock，阻塞备份进程获取AccessShareLock，导致备份进程长时间等待。
- **OB-052** → **OB-037**: 备份进程被长事务阻塞，长时间无法完成。在此期间，数据库持续产生WAL日志。由于GaussDB的归档机制通常配置为在备份完成后触发或依赖备份进程状态，备份进程的长时间挂起间接导致归档命令（archive_command）无法被正常调用或执行，表现为归档失败。
- **OB-037** → **OB-034**: 归档命令持续失败，导致主库产生的WAL日志无法被成功归档并清理。主库为了确保备库在故障时能通过归档日志恢复，会保留未被归档的WAL日志，这导致WAL发送进程（WAL sender）需要发送的日志量积压。同时，备库的WAL接收和回放进程正常，但由于主库WAL积压，sent_lsn与replay_lsn的差距（即复制延迟）会持续增大。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发告警，显示备库的复制延迟（replay_lag）持续升高，已超过10分钟，且延迟曲线无收敛趋势。同时收到归档失败的告警。

**观察到的现象**: OB-034, OB-037

### 排查过程 [T+5m]

登录主库，首先检查复制状态和归档状态。使用gsql连接数据库，查询复制槽和WAL发送状态。发现WAL发送进程正常，但sent_lsn与flush_lsn差距巨大。检查归档目录，发现最近一段时间没有新的归档文件生成。

**观察到的现象**: OB-034, OB-037

**执行的命令**:

```sql
gsql -d postgres -c "SELECT pid, application_name, client_addr, state, sent_lsn, write_lsn, flush_lsn, replay_lsn FROM pg_stat_replication;"
```

```sql
gsql -d postgres -c "SELECT * FROM pg_stat_archiver WHERE last_failed_time > now() - interval '10 min';"
```

```sql
ls -lht /archive/ | head -5
```

**关键发现**: pg_stat_replication显示sent_lsn远大于flush_lsn，延迟持续增长。pg_stat_archiver显示last_failed_time为当前时间，last_failed_wal文件存在。归档目录下最新文件时间戳为1小时前。

**考虑的假设**: E1-RC-01, E1-RC-04, E2-RC-05
**排除的假设**: E1-RC-01（网络带宽不足）：检查主备间网络带宽使用率正常，排除。, E1-RC-04（归档命令长期失败）：现象符合，但需要找到归档命令失败的根本原因。检查归档命令脚本和路径权限均正常。, E2-RC-05（WAL归档失败致备份不完整）：怀疑有备份任务在运行并影响了归档。

### 根因确认 [T+20m]

排查是否有备份任务运行。通过操作系统进程和数据库锁信息，发现有一个gs_basebackup进程已运行很长时间，且数据库中存在一个持有AccessExclusiveLock的长时间运行的事务。

**执行的命令**:

```sql
ps aux | grep gs_basebackup
```

```sql
gsql -d postgres -c "SELECT pid, locktype, database, relation, mode, granted, fastpath FROM pg_locks WHERE NOT granted AND mode = 'AccessShareLock';"
```

```sql
gsql -d postgres -c "SELECT a.pid, a.query_start, a.state, a.query, l.mode, l.locktype FROM pg_stat_activity a JOIN pg_locks l ON a.pid = l.pid WHERE l.mode = 'AccessExclusiveLock' AND a.state = 'active' AND l.granted = true;"
```

**确认根因**: E2-RC-02
**证据**: 查询结果显示：1. 有一个gs_basebackup进程（PID 25431）已运行超过2小时。2. pg_locks中存在一个未授予的AccessShareLock，其pid为25431（即备份进程）。3. 同时，存在另一个活动事务（PID 28801），其查询为大规模INSERT INTO ... SELECT操作，已运行3小时，并持有一个已授予的AccessExclusiveLock。这证实了长事务阻塞了备份进程获取AccessShareLock。

### 修复措施

与业务方确认后，终止了长时间运行的数据导入事务。备份进程立即获取到锁并继续执行，随后很快完成。归档命令恢复正常执行，积压的WAL日志被迅速归档和清理，主备复制延迟逐渐下降并恢复正常。

**修复操作**:

- 使用gsql执行 `SELECT pg_terminate_backend(28801);` 终止长事务。
- 监控备份进程状态直至完成：`ps aux | grep 25431`。
- 观察pg_stat_archiver状态和复制延迟，确认恢复正常。
