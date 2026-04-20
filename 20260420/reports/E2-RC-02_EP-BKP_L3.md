# 长事务阻塞导致 gs_basebackup 备份失败

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `E2-RC-02_EP-BKP_L3` |
| 生成模式 | direct |
| 根因 | E2-RC-02 — 备份期间长事务阻塞备份进程 |
| 表象入口 | OB-050 — 备份进程退出码非0 |
| 入口组 | EP-BKP |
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
  - `lock_timeout` = `1min`
  - `statement_timeout` = `0`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| E2-RC-02 | RC | 备份期间长事务阻塞备份进程 | root_cause |
| OB-013 | OB | 事务平均持续时间异常长 | intermediate |
| OB-010 | OB | 锁等待出现 | intermediate |
| OB-052 | OB | 备份进程长时间等待AccessShareLock | intermediate |
| OB-053 | OB | 备份文件大小异常（过小或为空） | intermediate |
| OB-050 | OB | 备份进程退出码非0 | surface |

### 因果边

- **E2-RC-02** → **OB-013**: 应用层存在一个长时间未提交的事务（例如，一个未提交的批量数据导入或分析事务），导致该事务的持续时间远超正常水平。
- **OB-013** → **OB-010**: 该长事务持有对某些系统表或用户表的锁（如AccessExclusiveLock），阻塞了其他需要获取冲突锁（如AccessShareLock）的操作。
- **OB-010** → **OB-052**: gs_basebackup备份进程启动后，需要获取数据库的AccessShareLock以开始一致性备份。由于长事务持有冲突锁，备份进程被阻塞在锁等待队列中，长时间无法获取锁。
- **OB-052** → **OB-053**: 备份进程在等待锁期间，仅能备份少量初始数据（如控制文件），无法进入主数据文件拷贝阶段，导致生成的备份文件远小于预期，甚至可能因超时中断而文件不完整。
- **OB-053** → **OB-050**: 备份工具（gs_basebackup）在检测到备份过程因锁等待超时或进程被中断后，以非零退出码（如1）退出，标志着备份任务失败。

## 误导假设

### 假设 1: E2-RC-01 — 备份目标路径磁盘空间不足

- 支持该假设的 OB: OB-024, OB-051
- 排除证据: DBA通过 `df -h /backup` 命令检查备份目标路径，发现剩余空间超过500GB，远大于数据库总大小（约200GB）。同时，检查备份日志未发现与磁盘空间相关的错误信息，初步排除了空间不足的可能性。

## 诊断过程

### 告警触发 [T+0m]

凌晨的例行全量备份任务失败告警。监控系统显示备份脚本返回退出码 1，备份任务状态为失败。

**观察到的现象**: OB-050

### 排查过程 [T+5m]

登录主节点，首先检查备份日志 `/var/log/gaussdb/gs_basebackup_xxx.log`，发现日志末尾提示 'canceling statement due to lock timeout'。初步怀疑是锁冲突。同时，检查备份文件，发现其大小仅有几MB，与预期200GB相差甚远。考虑到备份路径空间可能不足，进行了检查。

**观察到的现象**: OB-053, OB-024, OB-051

**执行的命令**:

```sql
tail -50 /var/log/gaussdb/gs_basebackup_xxx.log
```

```sql
ls -lh /backup/basebackup_20241101.tar
```

```sql
df -h /backup
```

**关键发现**: 备份日志显示锁等待超时。备份文件大小异常，仅5MB。备份目标路径剩余空间充足（>500GB）。

**考虑的假设**: E2-RC-01, E2-RC-02
**排除的假设**: E2-RC-01 (通过磁盘空间检查排除)

### 根因确认 [T+15m]

聚焦锁等待问题。使用 gsql 连接数据库，查询当前活动会话和锁信息，寻找阻塞备份进程的源头。

**执行的命令**:

```sql
gsql -d postgres -c "SELECT pid, usename, application_name, state, query_start, now()-query_start as duration, query FROM dbe_perf.session WHERE state != 'idle' ORDER BY duration DESC;"
```

```sql
gsql -d postgres -c "SELECT w.locktype, w.pid as waiting_pid, w.relation::regclass, w.mode as wait_mode, b.pid as blocking_pid, b.mode as block_mode, b.query as block_query FROM dbe_perf.locks w JOIN dbe_perf.locks b ON w.relation = b.relation AND w.locktype = b.locktype WHERE NOT w.granted AND b.granted AND w.pid != b.pid;"
```

**确认根因**: E2-RC-02
**证据**: 查询发现一个来自ETL工具的会话（pid 8873）已运行超过6小时，其查询为 `INSERT INTO large_table SELECT * FROM external_source;`，状态为 `active`。锁查询显示，该会话在 `large_table` 上持有 `AccessExclusiveLock`。同时，发现备份进程的pid（pid 9921）正在等待同一个表上的 `AccessShareLock`，且被pid 8873阻塞。这证实了长事务（批量插入未提交）阻塞了备份进程获取一致性快照所需的锁。

### 修复措施

与业务方确认后，终止了阻塞备份的长事务，并重新发起备份。同时，建议业务方优化批量操作，避免在备份窗口进行未提交的大事务，或考虑将大事务拆分为小批次并及时提交。

**修复操作**:

- SELECT pg_terminate_backend(8873);
- 重新执行 gs_basebackup 备份命令
