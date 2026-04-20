# 因备份目标磁盘满导致归档失败，进而引发主备复制延迟持续升高

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `E2-RC-01_EP-REP_L3` |
| 生成模式 | direct |
| 根因 | E2-RC-01 — 备份目标路径磁盘空间不足 |
| 表象入口 | OB-034 — 主备复制延迟持续升高 |
| 入口组 | EP-REP |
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
  - `archive_command` = `'cp %p /backup/gaussdb/wal_archive/%f'`
  - `wal_keep_segments` = `64`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| E2-RC-01 | RC | 备份目标路径磁盘空间不足 | root_cause |
| OB-051 | OB | 备份目标路径剩余空间不足 | intermediate |
| OB-037 | OB | 归档命令执行失败 | intermediate |
| OB-025 | OB | WAL目录大小异常增长 | intermediate |
| OB-035 | OB | WAL sender进程断开 | intermediate |
| OB-034 | OB | 主备复制延迟持续升高 | surface |

### 因果边

- **E2-RC-01** → **OB-051**: 备份脚本配置的远程NFS挂载点 `/backup/gaussdb` 磁盘空间耗尽，导致 `gs_basebackup` 进程无法写入备份文件。
- **OB-051** → **OB-037**: `gs_basebackup` 进程因目标路径空间不足而失败退出，其退出码非0，这被配置的归档脚本捕获，导致归档命令执行失败，无法将已生成的WAL段文件归档到备份路径。
- **OB-037** → **OB-025**: 归档命令持续失败，导致主库 `pg_xlog` (或 `pg_wal`) 目录下的WAL日志文件无法被正常清理，WAL文件持续累积，目录大小异常增长。
- **OB-025** → **OB-035**: WAL发送进程（WAL sender）在尝试向备库发送WAL日志时，可能因为本地WAL目录I/O压力增大或内部状态异常（如无法找到预期的WAL文件）而间歇性断开连接。
- **OB-035** → **OB-034**: WAL sender进程的频繁断开和重连，导致WAL日志流传输中断，备库接收到的WAL日志不连续，回放位置（replay_lsn）持续落后于主库的发送位置（sent_lsn），复制延迟持续升高。

## 误导假设

### 假设 1: E2-RC-02 — 备份期间长事务阻塞备份进程

- 支持该假设的 OB: OB-010, OB-005
- 排除证据: DBA通过 `gsql -d postgres -c "SELECT pid, query, state, wait_event_type, wait_event FROM dbe_perf.session WHERE query LIKE '%gs_basebackup%' OR state = 'active' AND wait_event_type = 'Lock';"` 查询，未发现 `gs_basebackup` 进程处于锁等待状态。同时，检查 `pg_stat_activity` 中长时间运行的事务，未发现与备份时间窗口重叠的、持有 `AccessShareLock` 的长事务。备份日志显示进程因 `No space left on device` 错误退出，而非超时或锁等待。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发“主备复制延迟持续升高”告警，显示备库的 replay_lsn 落后主库 sent_lsn 超过 1GB 且延迟曲线持续上升。DBA登录主库检查。

**观察到的现象**: OB-034

### 排查过程 [T+10m]

首先检查主备复制状态和WAL发送进程。发现WAL sender进程状态不稳定。接着检查WAL归档状态和目录。发现归档失败且WAL目录异常膨胀。初步怀疑是归档问题导致WAL积压。同时，考虑到夜间有定时备份任务，怀疑备份长事务可能阻塞了WAL清理。

**观察到的现象**: OB-035, OB-037, OB-025

**执行的命令**:

```sql
gsql -d postgres -c "SELECT pid, application_name, client_addr, state, sent_lsn, write_lsn, flush_lsn, replay_lsn FROM pg_stat_replication;"
```

```sql
gsql -d postgres -c "SELECT * FROM pg_stat_archiver WHERE last_failed_time > now() - interval '1 hour';"
```

```sql
du -sh /gaussdb/data/db1/pg_xlog/
```

```sql
ls -ltr /gaussdb/data/db1/pg_xlog/ | tail -20
```

```sql
tail -100 /gaussdb/data/db1/pg_log/postgresql-*.log | grep -E '(archive|failed|error)'
```

```sql
gsql -d postgres -c "SELECT pid, query, state, wait_event_type, wait_event FROM dbe_perf.session WHERE query LIKE '%gs_basebackup%' OR state = 'active' AND wait_event_type = 'Lock';"
```

**关键发现**: 1. `pg_stat_replication` 显示备库 replay_lsn 严重落后，且 state 间歇性变为 `catchup` 或 `streaming`。2. `pg_stat_archiver` 显示 last_failed_count 近期持续增加，last_failed_wal 有值。3. WAL目录 (`/gaussdb/data/db1/pg_xlog/`) 大小已达120GB，远超 `wal_keep_segments` 配置应保留的量。4. 数据库日志中有大量 `archive command failed with exit code 1` 和 `cp: writing '/backup/gaussdb/wal_archive/xxx': No space left on device` 错误。5. 未发现 `gs_basebackup` 进程或长事务持有锁。

**考虑的假设**: E2-RC-01, E2-RC-02
**排除的假设**: E2-RC-02：检查未发现备份进程或相关长事务持有锁阻塞WAL清理，日志错误指向磁盘空间问题。

### 根因确认 [T+25m]

根据日志错误信息，直接检查备份目标路径的磁盘空间。确认空间耗尽是根本原因。

**确认根因**: E2-RC-01
**证据**: 执行 `df -h /backup/gaussdb` 显示该挂载点使用率为100%。检查备份脚本和crontab，确认夜间 `gs_basebackup` 任务输出到此路径。结合数据库日志中 `No space left on device` 的错误，确认为备份目标路径磁盘空间不足导致 `gs_basebackup` 失败，进而导致依赖同一路径的归档命令失败。

### 修复措施

清理备份目录释放空间，手动触发归档以清理积压的WAL，监控复制延迟恢复。

**修复操作**:

- 清理 `/backup/gaussdb` 目录下过期的备份文件和历史WAL归档文件，释放磁盘空间。
- 手动执行 `gs_ctl archive -D /gaussdb/data/db1` 以触发归档进程，清理主库积压的WAL日志。
- 调整备份策略，增加磁盘空间监控告警，并考虑将备份路径与WAL归档路径分离。
- 观察 `pg_stat_replication` 和 `pg_stat_archiver`，确认复制延迟逐渐下降并恢复正常，归档成功计数开始增加。
