# 备份磁盘空间不足引发连锁反应，最终导致应用死锁

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `E2-RC-01_EP-LCK_L3` |
| 生成模式 | direct |
| 根因 | E2-RC-01 — 备份目标路径磁盘空间不足 |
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
  - `archive_command` = `cp %p /backup/wal_archive/%f`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| E2-RC-01 | RC | 备份目标路径磁盘空间不足 | root_cause |
| OB-051 | OB | 备份目标路径剩余空间不足 | intermediate |
| OB-050 | OB | 备份进程退出码非0 | intermediate |
| OB-037 | OB | 归档命令执行失败 | intermediate |
| OB-034 | OB | 主备复制延迟持续升高 | intermediate |
| OB-011 | OB | 死锁日志出现 | surface |

### 因果边

- **E2-RC-01** → **OB-051**: 备份任务（如gs_basebackup）尝试写入备份文件时，目标磁盘空间不足，导致备份进程无法完成文件写入。
- **OB-051** → **OB-050**: 备份进程因磁盘空间不足而无法写入数据，最终异常退出，返回非零退出码。
- **OB-050** → **OB-037**: 备份进程异常退出后，依赖备份进程完成的归档操作（例如，备份后触发归档清理或状态更新）也连带失败，归档命令执行失败。
- **OB-037** → **OB-034**: 归档命令失败导致WAL日志无法被及时清理，主库需要保留更多WAL日志以等待归档成功，这增加了备库需要回放的WAL量，同时可能影响主备间WAL的发送和清理逻辑，导致复制延迟升高。
- **OB-034** → **OB-011**: 主备复制延迟升高期间，应用层可能因读取到延迟过高的备库数据而触发重试或补偿逻辑，多个并发事务在重试时以非预期的顺序访问相同资源（如表、行），从而引发死锁。

## 误导假设

### 假设 1: E2-RC-02 — 备份期间长事务阻塞备份进程

- 支持该假设的 OB: OB-050
- 排除证据: DBA通过gsql连接到数据库，查询`dbe_perf.session_stat_activity`视图，未发现运行时间超过备份开始时间的长事务。同时，检查备份日志，未发现`AccessShareLock`等待超时或相关锁等待信息，排除了长事务阻塞备份进程的可能。

## 诊断过程

### 告警触发 [T+0m]

DBA收到应用告警，日志中频繁出现数据库死锁错误（deadlock detected）。

**观察到的现象**: OB-011

### 排查过程 [T+15m]

DBA首先登录数据库主节点，检查当前活动会话和锁等待情况。发现死锁涉及的业务表并无异常锁。同时，注意到监控系统显示主备复制延迟（replay_lag）在过去几小时内持续升高。检查数据库日志（pg_log），发现大量归档命令执行失败的记录。

**观察到的现象**: OB-011, OB-034, OB-037

**执行的命令**:

```sql
gsql -d postgres -c "SELECT * FROM dbe_perf.wait_events WHERE wait_event='Deadlock' ORDER BY query_start DESC LIMIT 5;"
```

```sql
gsql -d postgres -c "SELECT application_name, client_addr, replay_lag FROM pg_stat_replication;"
```

```sql
tail -100 /gaussdb/data/pg_log/postgresql-*.log | grep -E '(archive_command failed|ERROR.*archive)'
```

**关键发现**: 1. 确认存在死锁事件。2. 备库replay_lag持续在数十分钟高位。3. 数据库日志中频繁出现“archive command failed with exit code 1”错误。

**考虑的假设**: E2-RC-02, E1-RC-01
**排除的假设**: E1-RC-01（网络带宽不足致同步延迟）：检查网络监控，主备间网络带宽使用率正常，无丢包。

### 排查过程 [T+45m]

DBA怀疑归档失败是问题的源头。检查定时任务日志，发现凌晨进行的全量备份（gs_basebackup）任务失败。查看备份脚本日志，发现备份进程异常退出。DBA首先考虑是否是备份期间有长事务阻塞（E2-RC-02），但排查后排除了此可能。随后检查备份目标目录。

**观察到的现象**: OB-050, OB-051

**执行的命令**:

```sql
cat /var/log/backup.log | grep -A 5 -B 5 'gs_basebackup'
```

```sql
gsql -d postgres -c "SELECT pid, query_start, state, query FROM dbe_perf.session_stat_activity WHERE backend_type = 'client backend' AND state = 'active' AND query_start < now() - interval '2 hours';"
```

```sql
df -h /backup
```

**关键发现**: 1. 备份日志显示gs_basebackup进程以非0退出码（1）结束。2. 未找到运行超过2小时的长事务。3. 备份目标挂载点`/backup`使用率达到99%。

**考虑的假设**: E2-RC-02
**排除的假设**: E2-RC-02：通过查询未发现阻塞备份的长事务，且备份日志无锁等待超时记录。

### 根因确认 [T+60m]

DBA确认备份失败的直接原因是目标磁盘空间不足。进一步分析，由于备份失败，可能触发了备份后处理脚本（如清理旧归档）的异常，导致归档命令持续失败。归档失败又阻碍了WAL的正常清理，主库堆积WAL，增大了备库回放压力，导致复制延迟。高延迟环境下，应用的重试逻辑引发了死锁。

**确认根因**: E2-RC-01
**证据**: 1. `df -h`命令显示备份目标路径`/backup`磁盘使用率99%。2. 备份日志明确记录gs_basebackup因“No space left on device”错误而退出。3. 时间线吻合：备份失败时间点早于归档命令开始失败和复制延迟升高的时间点。

### 修复措施

清理备份目录过期文件，扩容存储，重启归档进程，监控复制延迟恢复。

**修复操作**:

- 清理/backup目录下过期的备份文件和WAL归档日志，释放磁盘空间。
- 联系存储管理员对`/backup`文件系统进行扩容。
- 手动执行归档命令测试：`cp $(find /gaussdb/data/pg_xlog -name "*.ready" | head -1) /backup/wal_archive/`，确认成功。
- 监控`pg_stat_replication`视图，确认复制延迟逐渐下降至正常水平。
- 优化备份策略，增加磁盘空间监控告警。
