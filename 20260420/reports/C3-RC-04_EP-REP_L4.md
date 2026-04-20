# 备份堆积与长事务锁阻塞共同导致磁盘满与复制延迟

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `C3-RC-04_EP-REP_L4` |
| 生成模式 | direct |
| 根因 | C3-RC-04 — 备份文件未定期清理 |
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
  - `archive_command` = `gs_archive -X log -D %p %f`
  - `archive_mode` = `on`
  - `data_directory` = `/gaussdb/data/dn1`
  - `lock_timeout` = `5min`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| C3-RC-04 | RC | 备份文件未定期清理 | root_cause |
| E2-RC-02 | RC | 备份期间长事务阻塞备份进程 | root_cause |
| OB-051 | OB | 备份目标路径剩余空间不足 | intermediate |
| OB-050 | OB | 备份进程退出码非0 | intermediate |
| OB-037 | OB | 归档命令执行失败 | intermediate |
| OB-025 | OB | WAL目录大小异常增长 | intermediate |
| OB-024 | OB | 磁盘使用率超过阈值 | intermediate |
| OB-012 | OB | 锁等待时间超过lock_timeout | intermediate |
| OB-034 | OB | 主备复制延迟持续升高 | surface |

### 因果边

- **C3-RC-04** → **OB-051**: 备份脚本未配置清理策略，导致备份目录下历史备份文件累积，占满磁盘空间，新备份无法写入目标路径。
- **E2-RC-02** → **OB-012**: 备份进程（gs_basebackup）需要获取AccessShareLock，但被一个未提交的长事务（如数据迁移）阻塞，长时间等待锁资源。
- **OB-051** → **OB-050**: gs_basebackup进程因目标路径空间不足而无法完成备份，进程异常退出，返回非0错误码。
- **OB-050** → **OB-037**: 备份进程失败，导致依赖备份完成的归档命令（archive_command）执行失败，返回错误状态。
- **OB-037** → **OB-025**: 归档命令持续失败，导致已写满的WAL段文件（pg_xlog）无法被成功归档并移除，WAL目录空间持续增长。
- **OB-025** → **OB-024**: WAL目录占用空间急剧增加，导致数据库所在磁盘分区的整体使用率超过告警阈值（如95%）。
- **OB-024** → **OB-034**: 磁盘空间不足，导致主库的WAL发送进程（WAL sender）在尝试写入或读取WAL文件时出现I/O延迟和错误，WAL日志无法及时发送到备库，复制延迟持续升高。
- **OB-012** → **OB-037**: 备份进程因锁等待超时而失败，同样导致其触发的归档命令执行失败。

## 误导假设

### 假设 1: C3-RC-01 — 归档进程长期阻塞致WAL无法释放

- 支持该假设的 OB: OB-037, OB-025
- 排除证据: 检查归档进程状态（`ps aux | grep archive`）和数据库日志（`pg_log`），未发现归档命令（如`gs_archive`）进程卡死或持续运行的迹象。`pg_stat_archiver`视图显示`last_failed_time`与备份失败时间吻合，但`last_archived_time`在备份失败前是正常的，表明归档进程本身未被阻塞，而是被上游备份失败触发。

### 假设 2: C3-RC-02 — 大量临时文件未清理

- 支持该假设的 OB: OB-024
- 排除证据: 使用`du -sh $PGDATA/pg_tblspc/*`和`find /tmp -name "*gsql*" -o -name "*gaussdb*" -type f | xargs ls -lh`命令检查临时表空间和操作系统临时目录，未发现异常大的临时文件堆积。`dbe_perf.session_stat_activity`中也没有大量正在执行排序或哈希且产生临时文件的操作。

## 诊断过程

### 告警触发 [T+0m]

监控平台触发告警：备库复制延迟（replay_lag）持续超过300秒并不断增长。同时收到主库磁盘使用率超过95%的告警。

**观察到的现象**: OB-034, OB-024

### 排查过程 [T+10m]

登录主库，首先检查复制状态和WAL目录。发现WAL目录（pg_xlog）异常大。初步怀疑归档或WAL清理有问题。

**观察到的现象**: OB-034, OB-025, OB-037

**执行的命令**:

```sql
gsql -d postgres -c "select pid, application_name, client_addr, state, sync_state, sent_lsn, write_lsn, replay_lsn from pg_stat_replication;"
```

```sql
du -sh /gaussdb/data/dn1/pg_xlog
```

```sql
gsql -d postgres -c "select * from pg_stat_archiver;"
```

**关键发现**: 备库连接正常，但replay_lsn远落后于sent_lsn。WAL目录占用达120GB（正常应小于20GB）。pg_stat_archiver显示last_failed_time为最近一次全量备份开始的时间，last_archived_time则更早。

**考虑的假设**: C3-RC-01
**排除的假设**: C3-RC-01 (归档进程本身未阻塞，见refutation_evidence)

### 排查过程 [T+25m]

检查磁盘空间占用明细，排除临时文件问题。同时检查是否有长事务阻塞了关键进程。发现备份目录异常庞大。

**观察到的现象**: OB-024, OB-051, OB-050, OB-012

**执行的命令**:

```sql
df -h
```

```sql
du -sh /gaussdb/backup/*
```

```sql
gsql -d postgres -c "select pid, query_start, state, query from dbe_perf.session_stat_activity where state not like 'idle' and query like '%BACKUP%' or query like '%basebackup%';"
```

**关键发现**: /gaussdb/backup 目录占用400GB空间，内部有超过30个历史全量备份文件，最近一个备份文件大小异常（仅1GB）。同时发现一个gs_basebackup进程处于‘active’状态，但已运行超时。检查锁信息，发现该进程在等待AccessShareLock。

**考虑的假设**: C3-RC-02, E2-RC-02
**排除的假设**: C3-RC-02 (临时文件目录空间占用正常，见refutation_evidence)

### 根因确认 [T+40m]

深入分析备份失败原因。确认是两方面共同作用：1. 备份目录历史文件未清理导致空间不足；2. 备份进程被长事务阻塞超时。两者均导致归档命令失败，进而WAL堆积，磁盘写满，影响主备复制。

**确认根因**: C3-RC-04, E2-RC-02
**证据**: 1. 备份目录清理策略缺失：备份脚本中无`find /gaussdb/backup -type f -mtime +7 -delete`类似逻辑，`ls -lth`显示大量旧备份文件。2. 长事务锁阻塞：`gsql -d postgres -c "select pg_blocking_pids(pid) from pg_stat_activity where query like '%gs_basebackup%';"` 返回一个PID，对应一个运行超过2小时的数据导入事务。该事务持有AccessShareLock，导致备份进程在`lock_timeout`（5分钟）后失败。

### 修复措施

1. 紧急清理磁盘空间；2. 终止阻塞事务；3. 修复备份策略；4. 重新发起备份并验证归档。

**修复操作**:

- 1. 手动移除/gaussdb/backup目录下超过7天的历史备份文件，释放磁盘空间。
- 2. 与业务方确认后，使用`SELECT pg_terminate_backend(pid)`终止阻塞备份的长事务。
- 3. 修改备份脚本，增加自动清理旧备份的逻辑（保留最近7天）。
- 4. 手动执行一次成功的`gs_basebackup`，观察`pg_stat_archiver`状态恢复正常，WAL目录大小开始下降，复制延迟逐渐收敛。
