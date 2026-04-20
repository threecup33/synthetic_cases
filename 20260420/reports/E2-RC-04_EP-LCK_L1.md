# 远程备份网络中断引发死锁告警

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `E2-RC-04_EP-LCK_L1` |
| 生成模式 | direct |
| 根因 | E2-RC-04 — 网络中断致远程备份失败 |
| 表象入口 | OB-011 — 死锁日志出现 |
| 入口组 | EP-LCK |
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

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| E2-RC-04 | RC | 网络中断致远程备份失败 | root_cause |
| OB-050 | OB | 备份进程退出码非0 | intermediate |
| OB-011 | OB | 死锁日志出现 | surface |

### 因果边

- **E2-RC-04** → **OB-050**: 使用 gs_basebackup 进行远程物理备份时，主备节点间的网络连接意外中断，导致备份进程无法从主库读取数据流，备份进程异常终止并返回非零退出码。
- **OB-050** → **OB-011**: 备份进程（gs_basebackup）在异常退出时，未能正常释放其持有的 AccessShareLock 锁。与此同时，一个并发的 DDL 操作（如 ALTER TABLE）尝试获取 AccessExclusiveLock 锁，两者形成锁等待环路，最终被 GaussDB 的死锁检测器捕获并记录在 pg_log 中。

## 诊断过程

### 告警触发 [T+0m]

监控系统告警显示数据库日志中出现死锁记录。DBA 登录主库，通过 gsql 查询 pg_log 目录下的最新日志，确认存在死锁报错，涉及一个备份进程和一个 DDL 操作。

**观察到的现象**: OB-011

### 排查过程 [T+10m]

DBA 首先检查当前锁等待情况，未发现活跃死锁。随后检查备份任务状态和系统资源。

**观察到的现象**: OB-050

**执行的命令**:

```sql
gsql -d postgres -c "SELECT * FROM dbe_perf.wait_events WHERE wait_event_type = 'Lock' AND state = 'active';"
```

```sql
ps aux | grep gs_basebackup
```

```sql
gsql -d postgres -c "SELECT pid, application_name, state, query FROM pg_stat_activity WHERE application_name LIKE '%gs_basebackup%' OR query LIKE '%ALTER TABLE%';"
```

```sql
tail -100 /gaussdb/data/db1/pg_log/postgresql-$(date +%Y-%m-%d).log | grep -A 20 -B 5 'deadlock'
```

**关键发现**: 1. 当前无活跃锁等待。2. 发现一个已终止的 gs_basebackup 进程记录。3. 日志显示死锁发生在约15分钟前，涉及进程A（gs_basebackup）和进程B（一个 ALTER TABLE 语句）。4. 检查备份脚本日志，发现同时间段的备份任务失败。

**考虑的假设**: B3-RC-02, E2-RC-02
**排除的假设**: B3-RC-02 (DDL操作与DML争AccessExclusiveLock)：虽然涉及DDL，但死锁另一方是备份进程，通常持有AccessShareLock，不是典型的DML争抢场景。, E2-RC-02 (备份期间长事务阻塞备份进程)：检查了 pg_stat_activity 历史视图和长事务监控，未发现备份开始时存在阻塞它的长事务。

### 根因确认 [T+30m]

深入分析备份失败原因。检查备份命令的具体执行日志和网络状态。

**确认根因**: E2-RC-04
**证据**: 1. 备份脚本的详细日志显示，gs_basebackup 命令在执行过程中报错：'could not receive data from server: Connection reset by peer'，并返回退出码 1。2. 同时段的主库系统日志（/var/log/messages）记录了一次短暂的网络接口 flapping 事件。3. 在备库上执行 `ping` 和 `gsql -h <primary_ip> -p <port> -c 'SELECT 1;'` 测试，确认网络已恢复但当时存在中断。这证实是网络中断导致备份进程非正常退出，进而引发锁未释放和死锁。

### 修复措施

修复网络问题并重新执行备份，优化备份流程。

**修复操作**:

- 联系网络团队排查并修复底层网络不稳定问题。
- 手动清理残留的备份进程：`pkill -9 gs_basebackup` (确认已无作用后执行)。
- 在备份脚本中增加网络检查重试机制和更完善的锁超时（lock_timeout）处理。
- 重新执行失败的备份任务：`gs_basebackup -D /backup/$(date +%Y%m%d) -h <primary_ip> -p <port> -U backup_user --progress`。
