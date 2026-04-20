# gs_basebackup物理备份因长事务持锁超时失败

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `E2-RC-02_EP-BKP_L2` |
| 生成模式 | direct |
| 根因 | E2-RC-02 — 备份期间长事务阻塞备份进程 |
| 表象入口 | OB-050 — 备份进程退出码非0 |
| 入口组 | EP-BKP |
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
  - `max_prepared_transactions` = `100`
  - `lockwait_timeout` = `20min`
  - `session_timeout` = `10min`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| E2-RC-02 | RC | 备份期间长事务阻塞备份进程 | root_cause |
| OB-013 | OB | 事务平均持续时间异常长 | intermediate |
| OB-052 | OB | 备份进程长时间等待AccessShareLock | intermediate |
| OB-050 | OB | 备份进程退出码非0 | surface |

### 因果边

- **E2-RC-02** → **OB-013**: 备份任务启动时，存在一个已运行数小时且未提交的长时间事务。该事务在备份开始前就已存在，导致事务平均持续时间指标异常升高。
- **OB-013** → **OB-052**: 长时间未提交的事务持有了某些表的锁（如AccessShareLock）。当gs_basebackup进程启动并尝试获取数据库全局一致的快照时，需要获取所有表的AccessShareLock。由于长事务持有锁不释放，备份进程被阻塞在等待锁的阶段，表现为长时间等待AccessShareLock。
- **OB-052** → **OB-050**: 备份进程（gs_basebackup）在等待锁的过程中，其内部超时机制（或外部调度器的超时设置）被触发。进程因长时间无法获取所需锁而超时退出，并返回非0的退出码，标志着备份任务失败。

## 诊断过程

### 告警触发 [T+0m]

夜间自动化物理备份任务失败告警。运维平台显示备份脚本执行失败，退出码为1。检查备份日志发现gs_basebackup命令执行超时后退出。

**观察到的现象**: OB-050

### 排查过程 [T+10m]

登录主库节点，首先检查备份目标路径空间和网络等常见问题。然后检查备份进程的详细日志和数据库状态。

**观察到的现象**: OB-013, OB-052

**执行的命令**:

```sql
df -h /backup
```

```sql
tail -100 /var/log/backup/gs_basebackup_$(date +%Y%m%d).log
```

```sql
gsql -d postgres -c "SELECT pid, query_start, state, query FROM pg_stat_activity WHERE state NOT LIKE 'idle' ORDER BY query_start;"
```

```sql
gsql -d postgres -c "SELECT datname, age(datfrozenxid) FROM pg_database ORDER BY 2 DESC;"
```

```sql
gsql -d postgres -c "SELECT locktype, relation::regclass, mode, granted, pid, query FROM pg_locks l LEFT JOIN pg_stat_activity a ON l.pid = a.pid WHERE NOT granted ORDER BY query_start;"
```

**关键发现**: 1. 备份路径空间充足，网络连通正常，初步排除空间和网络问题。2. 备份日志最后显示 'waiting for AccessShareLock on database' 后无进展，直到超时。3. pg_stat_activity 中发现一个来自应用服务器的SELECT查询已运行超过8小时，状态为 'active'。4. 在pg_locks中，发现该长事务的pid持有了大量表的AccessShareLock。而另一个pid（经确认为gs_basebackup进程）正在等待同样的锁模式且未授予（granted=false）。

**考虑的假设**: E2-RC-01, E2-RC-03, E2-RC-04
**排除的假设**: E2-RC-01：备份目标路径磁盘使用率仅65%，空间充足。, E2-RC-03：使用相同配置手动测试备份小库成功，配置无误。, E2-RC-04：主备节点间网络ping测试正常，无丢包。

### 根因确认 [T+25m]

结合锁等待信息和活动会话查询，确认备份失败的直接原因是锁等待超时，而锁等待的源头是一个异常的长事务。

**确认根因**: E2-RC-02
**证据**: 1. 锁查询结果明确显示gs_basebackup进程（pid: 3345）在等待被pid 2881持有的AccessShareLock。2. pid 2881对应一个运行超过8小时的活跃SELECT查询（来自某报表应用），该事务自备份开始前就已存在。3. GaussDB/openGauss的gs_basebackup在初始化阶段需要获取数据库一致的快照，这要求短暂获取所有表的AccessShareLock。长事务不释放锁，导致备份进程无限期等待，最终触发超时失败。

### 修复措施

终止阻塞备份的长事务，重新发起备份，并建立长事务监控机制。

**修复操作**:

- 在确认该报表查询可中断后，使用 `SELECT pg_terminate_backend(2881);` 终止长事务。
- 验证锁释放后，手动执行 `gs_basebackup -D /backup/new_full -h 127.0.0.1 -p 5432` 成功。
- 在运维监控中增加对 `pg_stat_activity` 中事务执行时间的告警，阈值设为2小时。
- 联系应用团队优化该报表查询，避免长时间持有事务。
