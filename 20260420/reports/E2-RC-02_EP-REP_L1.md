# 长事务阻塞备份导致归档失败与主备延迟

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `E2-RC-02_EP-REP_L1` |
| 生成模式 | direct |
| 根因 | E2-RC-02 — 备份期间长事务阻塞备份进程 |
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
  - `archive_mode` = `on`
  - `archive_command` = `'cp %p /archive_path/%f'`
  - `wal_keep_segments` = `1024`
  - `max_connections` = `1000`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| E2-RC-02 | RC | 备份期间长事务阻塞备份进程 | root_cause |
| OB-037 | OB | 归档命令执行失败 | intermediate |
| OB-034 | OB | 主备复制延迟持续升高 | surface |

### 因果边

- **E2-RC-02** → **OB-037**: gs_basebackup 备份进程需要获取 AccessShareLock 锁来确保备份一致性。一个未提交的长事务（例如，一个长时间运行的批量数据导入）持有了其他锁，阻塞了备份进程获取 AccessShareLock。备份进程长时间等待锁，导致其调用的归档命令（例如，通过 archive_command 脚本）无法及时执行，WAL 日志文件无法被归档和清理。
- **OB-037** → **OB-034**: 归档命令执行失败，导致主库的 pg_xlog（或 pg_wal）目录下的旧 WAL 日志文件无法被移除。主库需要保留这些 WAL 日志以供备库同步，但备库的 WAL 接收和回放速度正常。由于主库的 WAL 发送进程（WAL sender）需要读取并发送这些积压的 WAL 日志，而备库的 WAL 接收和回放进程处理速度有限，导致备库的 replay_lsn 持续落后于主库的 sent_lsn，表现为复制延迟持续升高。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发告警，显示备库的复制延迟（replay_lag）持续增长，已超过10分钟，且延迟曲线呈线性上升趋势。

**观察到的现象**: OB-034

### 排查过程 [T+10m]

DBA 首先登录备库，检查复制状态。发现 sent_lsn 与 replay_lsn 差距持续扩大。检查主库 WAL 目录，发现大量未归档的 WAL 文件。检查归档状态时，发现归档命令最近一次成功执行是在备份任务开始前。

**观察到的现象**: OB-037

**执行的命令**:

```sql
gsql -d postgres -c "SELECT pid, application_name, client_addr, state, sent_lsn, write_lsn, replay_lsn, sync_state FROM pg_stat_replication;"
```

```sql
gsql -d postgres -c "SELECT * FROM pg_stat_archiver WHERE last_failed_time > now() - interval '1 hour';"
```

```sql
ls -lh /gaussdb/data/db1/pg_xlog/ | head -20
```

```sql
tail -100 /gaussdb/data/db1/pg_log/postgresql-*.log | grep -E '(archive|ERROR)'
```

**关键发现**: 1. 备库 replay_lsn 严重落后于主库 sent_lsn。2. 主库 pg_stat_archiver 视图显示 last_failed_archive_count 在增加，last_failed_time 为当前时间，失败原因为命令执行超时。3. 主库 pg_xlog 目录下 WAL 文件数量远超 wal_keep_segments 配置。4. 日志中有 archive_command 执行超时的记录。

**考虑的假设**: E2-RC-05, E1-RC-01
**排除的假设**: E2-RC-05 (WAL归档失败致备份不完整)：检查发现，并非归档目标存储故障或命令本身语法错误导致的失败，日志提示的是命令执行超时。, E1-RC-01 (网络带宽不足致同步延迟)：检查主备间网络带宽使用率正常，且备库回放进程并未出现高I/O等待，延迟主要源于需要回放的WAL日志量巨大，而非网络传输慢。

### 根因确认 [T+25m]

DBA 将排查重点转向是什么导致了归档命令执行超时。检查当前活动会话，发现一个运行了数小时的批量 INSERT 事务。同时，发现一个 gs_basebackup 进程已运行很久但未完成。检查锁等待情况，发现备份进程正在等待 AccessShareLock。

**执行的命令**:

```sql
gsql -d postgres -c "SELECT pid, usename, application_name, state, query_start, query FROM pg_stat_activity WHERE state <> 'idle' ORDER BY query_start;"
```

```sql
ps aux | grep gs_basebackup
```

```sql
gsql -d postgres -c "SELECT pg_blocking_pids(pid), pid, mode, locktype, relation::regclass, granted FROM pg_locks WHERE NOT granted ORDER BY pid;"
```

```sql
gsql -d postgres -c "SELECT a.pid, a.query, b.mode, b.locktype, b.relation::regclass, b.granted FROM pg_stat_activity a JOIN pg_locks b ON a.pid = b.pid WHERE b.granted AND b.pid IN (SELECT unnest(pg_blocking_pids(pid)) FROM pg_locks WHERE NOT granted);"
```

**确认根因**: E2-RC-02
**证据**: 1. 存在一个运行超过3小时的事务（pid: 8848），正在执行大批量数据插入。2. 存在一个 gs_basebackup 进程（pid: 9921），已运行2小时50分钟，远超平时备份时间。3. 锁查询显示，备份进程（pid: 9921）正在等待 AccessShareLock，而该锁被长事务（pid: 8848）持有的其他冲突锁（如 ShareUpdateExclusiveLock）所阻塞。4. 归档命令由备份进程在内部调用，因其主进程被锁阻塞而无法继续执行，导致超时。

### 修复措施

1. 与业务方协调后，终止了长事务（批量插入）。2. 长事务终止后，备份进程立即获得了所需的 AccessShareLock，并继续执行，归档命令也随之恢复。3. 积压的 WAL 日志被快速归档和清理，主备复制延迟逐渐下降并恢复正常。

**修复操作**:

- gsql -d postgres -c "SELECT pg_terminate_backend(8848);"
- 监控备份进程 gs_basebackup (pid: 9921) 直至其正常完成。
- 观察 pg_stat_archiver 状态和主备复制延迟，确认恢复正常。
- 建议业务方将大批量操作改为分批提交，并避免在备份窗口期执行长事务。
