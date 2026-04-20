# 长事务阻塞备份致WAL堆积与磁盘空间告警

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `E2-RC-02_EP-DSK_L3` |
| 生成模式 | direct |
| 根因 | E2-RC-02 — 备份期间长事务阻塞备份进程 |
| 表象入口 | OB-024 — 磁盘使用率超过阈值 |
| 入口组 | EP-DSK |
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
  - `lock_timeout` = `5min`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| E2-RC-02 | RC | 备份期间长事务阻塞备份进程 | root_cause |
| OB-052 | OB | 备份进程长时间等待AccessShareLock | intermediate |
| OB-050 | OB | 备份进程退出码非0 | intermediate |
| OB-053 | OB | 备份文件大小异常（过小或为空） | intermediate |
| OB-025 | OB | WAL目录大小异常增长 | intermediate |
| OB-024 | OB | 磁盘使用率超过阈值 | surface |

### 因果边

- **E2-RC-02** → **OB-052**: gs_basebackup备份进程启动后，需要获取数据库全局的AccessShareLock以获取一致性快照。一个未提交的长事务（如批量数据处理）持有了其他锁，阻塞了备份进程获取AccessShareLock，导致备份进程长时间等待。
- **OB-052** → **OB-050**: 备份进程在等待锁超时（默认lock_timeout）后，因无法获取一致性快照而失败退出，返回非0的退出码。
- **OB-050** → **OB-053**: 备份进程异常退出，导致备份流程中断，生成的备份文件不完整，表现为文件大小远小于预期或为空文件。
- **OB-053** → **OB-025**: 由于备份失败，备份进程未能正常触发WAL日志的清理点（如备份检查点），导致pg_xlog/pg_wal目录下的WAL日志文件无法被正常归档和删除，持续累积。
- **OB-025** → **OB-024**: WAL日志目录的异常增长占用了大量磁盘空间，最终导致数据库所在分区的磁盘使用率超过告警阈值。

## 误导假设

### 假设 1: E2-RC-01 — 备份目标路径磁盘空间不足

- 支持该假设的 OB: OB-024, OB-053
- 排除证据: DBA检查了备份目标路径（/backup/gaussdb/）的磁盘空间，使用`df -h /backup`命令发现剩余空间超过500GB，远大于数据库总大小。同时，备份日志显示备份进程在开始传输数据前就已报错退出，排除了因目标盘空间不足导致写入失败的可能。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发告警，显示数据库主节点（IP: 192.168.1.10）的 `/data` 分区磁盘使用率达到95%，超过90%的告警阈值。

**观察到的现象**: OB-024

### 排查过程 [T+15m]

DBA登录主节点，首先检查磁盘空间占用详情。发现`/data/gaussdb/pg_xlog`目录大小异常，占用了近200GB空间。同时，检查到凌晨定时备份任务（gs_basebackup）的日志显示失败。

**观察到的现象**: OB-025, OB-050, OB-053

**执行的命令**:

```sql
df -h /data
```

```sql
du -sh /data/gaussdb/pg_xlog
```

```sql
tail -100 /var/log/gaussdb/backup_$(date +%Y%m%d).log
```

**关键发现**: 1. `/data`分区使用率95%，`pg_xlog`目录异常巨大。2. 备份日志显示错误：'ERROR: canceling statement due to lock timeout'。3. 备份文件`/backup/gaussdb/base.tar`仅有几MB大小。

**考虑的假设**: E2-RC-01, E2-RC-02, C3-RC-01
**排除的假设**: E2-RC-01：备份目标路径空间充足，排除。, C3-RC-01：检查归档命令和归档目录，归档进程正常，最近WAL文件已成功归档。

### 根因确认 [T+45m]

聚焦于备份失败的原因。查询当前锁等待和长事务信息，发现一个运行超过6小时的批量UPDATE事务。该事务在备份启动时已存在，并持有某些表锁。模拟备份场景，发现gs_basebackup进程在等待AccessShareLock时被该事务阻塞。

**执行的命令**:

```sql
gsql -d postgres -c "SELECT pid, query_start, state, query FROM pg_stat_activity WHERE state <> 'idle' ORDER BY query_start;"
```

```sql
gsql -d postgres -c "SELECT locktype, relation::regclass, pid, mode, granted FROM pg_locks WHERE NOT granted ORDER BY pid;"
```

```sql
gsql -d postgres -c "SELECT pg_blocking_pids(pid) FROM pg_stat_activity WHERE wait_event_type = 'Lock';"
```

```sql
strace -p <backup_pid> 2>&1 | grep -i futex
```

**确认根因**: E2-RC-02
**证据**: 1. 发现一个pid为3345的会话，其`query_start`时间为6小时前，正在执行一个大规模的UPDATE。2. 查询`dbe_perf.wait_events`发现备份进程的pid正在等待'Lock'事件。3. 使用`pg_blocking_pids`函数确认备份进程被pid 3345阻塞。结合备份日志的锁超时错误，确认为长事务阻塞备份进程获取AccessShareLock。

### 修复措施

与业务方确认后，终止了阻塞备份的长事务。随后手动执行备份成功，并观察WAL目录空间逐渐释放。为避免再次发生，调整了备份窗口，并计划在备份前通过脚本检查并告警长事务。

**修复操作**:

- 使用`SELECT pg_terminate_backend(3345);`终止长事务。
- 手动执行`gs_basebackup -D /backup/gaussdb/new_full -h 192.168.1.10 -p 5432`验证备份成功。
- 设置备份前检查：`gsql -c \"SELECT count(*) FROM pg_stat_activity WHERE state <> 'idle' AND now() - query_start > interval '1 hour';\"`作为前置检查脚本。
