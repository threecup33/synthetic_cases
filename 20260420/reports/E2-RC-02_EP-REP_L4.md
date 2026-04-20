# 长事务阻塞备份致WAL归档失败与主备延迟

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `E2-RC-02_EP-REP_L4` |
| 生成模式 | direct |
| 根因 | E2-RC-02 — 备份期间长事务阻塞备份进程 |
| 表象入口 | OB-034 — 主备复制延迟持续升高 |
| 入口组 | EP-REP |
| 复杂度等级 | L3 (score=11) |
| 链路深度 | 5 |
| 涉及 OB 数 | 7 |
| 误导假设数 | 2 |
| 根因汇聚数 | 2 |

## 环境信息

- 集群类型: 主备
- 节点数: 2
- 数据库版本: openGauss 5.0.0
- 关键配置:
  - `archive_mode` = `on`
  - `archive_command` = `'cp %p /archive/%f'`
  - `lock_timeout` = `5min`
  - `session_timeout` = `10min`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| E2-RC-02 | RC | 备份期间长事务阻塞备份进程 | root_cause |
| B3-RC-01 | RC | 长事务未及时提交持锁 | root_cause |
| OB-010 | OB | 锁等待出现 | intermediate |
| OB-050 | OB | 备份进程退出码非0 | intermediate |
| OB-053 | OB | 备份文件大小异常（过小或为空） | intermediate |
| OB-037 | OB | 归档命令执行失败 | intermediate |
| OB-025 | OB | WAL目录大小异常增长 | intermediate |
| OB-038 | OB | 逻辑复制槽积压 | intermediate |
| OB-034 | OB | 主备复制延迟持续升高 | surface |

### 因果边

- **B3-RC-01** → **OB-010**: 一个长时间运行的事务（例如批量数据处理）持有AccessShareLock，阻塞了后续需要获取AccessExclusiveLock的备份进程，导致备份进程在pg_stat_activity中显示为等待状态。
- **E2-RC-02** → **OB-050**: 备份进程（gs_basebackup）在尝试获取数据库级AccessShareLock时被长事务阻塞，等待超时后（默认lock_timeout）进程异常退出，返回非0退出码。
- **OB-050** → **OB-053**: 备份进程因锁等待超时提前退出，未能完成数据文件的完整拷贝，导致生成的备份文件（.tar.gz）大小远小于正常值或为空文件。
- **OB-053** → **OB-037**: 备份失败后，依赖于备份一致性点的WAL归档逻辑可能无法正常工作，或者归档脚本检测到备份失败后主动跳过归档操作，导致归档命令执行失败。
- **OB-037** → **OB-025**: 归档失败导致已切换的WAL段文件无法被移出pg_xlog目录，新的WAL日志持续生成，使得WAL目录占用空间不断增长。
- **OB-025** → **OB-038**: WAL目录空间增长，但逻辑复制槽（replication slot）依赖的WAL文件因归档失败而无法被清理，导致逻辑复制槽积压的WAL文件越来越多，LSN差距持续增大。
- **OB-038** → **OB-034**: 逻辑复制槽积压会阻止主库清理旧的WAL文件，但物理复制流（主备同步）不受直接影响。然而，本案例中由于归档失败和WAL积压，可能触发存储空间告警或影响系统整体I/O，间接导致WAL sender进程发送效率下降或备库replay变慢，最终表现为物理复制延迟升高。此处为间接影响链。

## 误导假设

### 假设 1: E2-RC-01 — 备份目标路径磁盘空间不足

- 支持该假设的 OB: OB-053
- 排除证据: DBA检查备份目标挂载点（/backup）的磁盘使用率（df -h），发现剩余空间超过500GB，远大于数据库总大小（约200GB）。同时，查看gs_basebackup日志未发现“No space left on device”类错误。

### 假设 2: E2-RC-03 — 备份工具配置错误（路径/权限/参数）

- 支持该假设的 OB: OB-050
- 排除证据: DBA使用同一备份账号和参数手动执行测试命令 `gs_basebackup -D /tmp/test_backup -h localhost -p 5432 -U backup_user`，命令可以成功启动并开始传输数据，证明备份工具路径、连接参数、网络和权限均无问题。问题出现在特定时间点的备份任务上。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发告警，显示主备集群间的复制延迟（replay_lag）持续升高，已超过10分钟阈值。同时收到备份任务失败的告警。

**观察到的现象**: OB-034, OB-050

### 排查过程 [T+5m]

DBA首先登录主库，检查复制状态和备份失败原因。
1. 使用gsql检查主备延迟：`SELECT * FROM pg_stat_replication;` 发现sent_lsn与replay_lsn差距增大。
2. 查看备份日志：`tail -100 /var/log/gaussdb/gs_basebackup-2024*.log`，发现日志末尾显示“ERROR: canceling statement due to lock timeout”。
3. 初步怀疑是备份目标磁盘满或配置错误。

**观察到的现象**: OB-034, OB-050, OB-053

**执行的命令**:

```sql
gsql -c "SELECT * FROM pg_stat_replication;"
```

```sql
tail -100 /var/log/gaussdb/gs_basebackup-2024*.log
```

```sql
df -h /backup
```

```sql
gs_basebackup -D /tmp/test_backup -h localhost -p 5432 -U backup_user --verbose
```

**关键发现**: 1. 主备sent_lsn与replay_lsn差距约500MB。2. 备份日志显示锁超时。3. 备份目标磁盘空间充足（剩余500GB+）。4. 手动测试备份命令可启动。

**考虑的假设**: E2-RC-01, E2-RC-03
**排除的假设**: E2-RC-01（磁盘空间足）, E2-RC-03（手动测试成功）

### 排查过程 [T+20m]

排除空间和配置问题后，聚焦锁超时。
1. 查询当前锁等待和长事务：`SELECT * FROM dbe_perf.wait_events;` 和 `SELECT pid, query_start, state, query FROM pg_stat_activity WHERE state NOT IN ('idle') AND backend_type = 'client backend' ORDER BY query_start;`
2. 检查WAL归档状态和目录大小：`ls -lh /gaussdb/data/pg_xlog/ | tail -5`， `SELECT * FROM pg_stat_archiver;`
3. 检查逻辑复制槽状态：`SELECT * FROM pg_replication_slots;`

**观察到的现象**: OB-010, OB-025, OB-037, OB-038

**执行的命令**:

```sql
gsql -c "SELECT * FROM dbe_perf.wait_events;"
```

```sql
gsql -c "SELECT pid, query_start, state, query FROM pg_stat_activity WHERE state NOT IN ('idle') AND backend_type = 'client backend' ORDER BY query_start;"
```

```sql
ls -lh /gaussdb/data/pg_xlog/ | tail -5
```

```sql
gsql -c "SELECT * FROM pg_stat_archiver;"
```

```sql
gsql -c "SELECT * FROM pg_replication_slots;"
```

**关键发现**: 1. 发现一个pid为4412的`gs_basebackup`进程在等待`AccessShareLock`，被pid为5501的`UPDATE`事务阻塞。事务5501已运行超过2小时。2. pg_xlog目录大小已达30GB（正常应小于10GB）。3. pg_stat_archiver显示最后一次归档失败。4. 逻辑复制槽的restart_lsn远落后于当前lsn。

**考虑的假设**: B3-RC-01, E2-RC-02

### 根因确认 [T+35m]

将现象串联，确认根因链。长事务（批量UPDATE）持锁，阻塞了定时启动的备份进程。备份进程锁等待超时失败，导致依赖备份一致点的归档流程异常。归档失败致使WAL堆积，进而影响逻辑复制槽清理，最终WAL积压和可能的系统负载间接加剧了主备物理复制延迟。

**确认根因**: E2-RC-02, B3-RC-01
**证据**: 1. pg_stat_activity明确显示备份进程（4412）被长事务（5501）阻塞在锁等待上。2. 备份日志确认锁超时退出（非0退出码）。3. 归档状态为失败，且WAL目录异常增大与备份失败时间点吻合。4. 逻辑复制槽积压的LSN差距从备份失败时间点开始快速拉大。

### 修复措施

1. 紧急干预：与业务方确认后，终止长事务（pid 5501）：`SELECT pg_terminate_backend(5501);`。
2. 清理失效备份文件，重新触发一次手动全量备份。
3. 观察归档恢复情况，确认WAL开始正常清理，主备延迟逐渐收敛。
4. 长期措施：优化批量作业，将其拆分为小批次并设置语句超时；调整备份窗口，避免与已知的长时批处理作业重叠；加强长事务监控告警。

**修复操作**:

- SELECT pg_terminate_backend(5501);
- 手动执行 gs_basebackup 完成备份
- 监控归档状态和复制延迟直至恢复正常
