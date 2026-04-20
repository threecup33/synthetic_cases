# 备份任务因目标磁盘满失败，间接引发数据库死锁告警

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `E2-RC-01_EP-LCK_L2` |
| 生成模式 | direct |
| 根因 | E2-RC-01 — 备份目标路径磁盘空间不足 |
| 表象入口 | OB-011 — 死锁日志出现 |
| 入口组 | EP-LCK |
| 复杂度等级 | L1 (score=4) |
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

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| E2-RC-01 | RC | 备份目标路径磁盘空间不足 | root_cause |
| OB-051 | OB | 备份目标路径剩余空间不足 | intermediate |
| OB-050 | OB | 备份进程退出码非0 | intermediate |
| OB-011 | OB | 死锁日志出现 | surface |

### 因果边

- **E2-RC-01** → **OB-051**: 备份目标路径（例如NFS挂载点）的磁盘空间被其他文件占满，导致gs_basebackup进程在尝试写入备份文件时，无法分配新的磁盘块，系统报告‘No space left on device’错误。
- **OB-051** → **OB-050**: gs_basebackup进程在写入备份文件时遭遇磁盘空间不足的I/O错误，进程因无法继续执行而异常终止，返回非零的退出码（例如1）。
- **OB-050** → **OB-011**: 备份脚本或监控工具在检测到gs_basebackup进程异常退出后，会尝试重连数据库并执行状态检查查询。此时，如果备份进程异常退出时持有的某些内部锁未完全释放，而重连的会话又试图获取相关锁，可能与其他正常会话（如autovacuum）形成锁等待环，最终被数据库死锁检测器捕获并记录在pg_log中。

## 诊断过程

### 告警触发 [T+0m]

DBA收到监控系统告警，提示数据库主节点pg_log中出现死锁日志（deadlock detected）。告警邮件中附带了死锁的详细报告，涉及两个会话，其中一个会话正在执行VACUUM操作。

**观察到的现象**: OB-011

### 排查过程 [T+10m]

DBA登录主节点，首先检查当前活动会话和锁等待情况，未发现活跃的死锁。随后检查pg_log，确认死锁发生在几分钟前，且其中一个会话来自备份管理服务器的IP。DBA检查备份任务日志，发现定期的gs_basebackup全量备份任务在死锁发生时间点附近失败了。

**观察到的现象**: OB-011, OB-050

**执行的命令**:

```sql
gsql -d postgres -c "SELECT pid, query, state FROM dbe_perf.session_statistics WHERE pid IN (SELECT pid FROM dbe_perf.wait_events WHERE wait_event='lock');"
```

```sql
tail -100 /gaussdb/data/pg_log/postgresql-`date +%Y-%m-%d`.log | grep -A 20 -B 5 'deadlock'
```

```sql
cat /var/log/backup/gs_basebackup_`date +%Y%m%d`.log
```

**关键发现**: 1. 当前无活跃死锁。2. 历史死锁日志显示会话A（客户端IP为备份服务器）在等待AccessShareLock，会话B（autovacuum worker）在等待ShareUpdateExclusiveLock，形成环路。3. 备份日志显示gs_basebackup进程以错误码1退出，错误信息包含'No space left on device'。

**考虑的假设**: B3-RC-01, B3-RC-03, E2-RC-01
**排除的假设**: B3-RC-01 (长事务未及时提交持锁): 检查了死锁发生时间点附近的长事务（`SELECT * FROM dbe_perf.transactions_running_xid WHERE backend_xid IS NOT NULL;`），未发现异常。, B3-RC-03 (锁获取顺序不一致致死锁): 死锁涉及的是系统内部对象锁，非业务表，且其中一个会话来自备份进程异常退出后的重连，非典型应用死锁场景。

### 根因确认 [T+25m]

DBA将注意力转向备份失败的根本原因。登录备份服务器，检查备份目标目录的磁盘空间。

**确认根因**: E2-RC-01
**证据**: 执行 `df -h /backup/gaussdb` 发现该挂载点使用率为100%。进一步检查发现，是另一个系统的日志文件意外大量写入，占满了该共享存储空间。gs_basebackup因目标路径无空间而失败（OB-051），进程异常退出（OB-050）。备份管理程序的重连检查与autovacuum进程偶然形成了锁竞争环路，触发死锁检测（OB-011）。

### 修复措施

清理备份目标路径的磁盘空间，并设置磁盘空间监控告警。重新执行备份任务。

**修复操作**:

- 在备份服务器上清理/backup/gaussdb目录下非备份的垃圾文件，释放磁盘空间。
- 在备份脚本中增加对目标路径可用空间的预检查。
- 配置操作系统级监控，对/backup目录磁盘使用率设置阈值告警（如>85%）。
- 手动执行一次成功的gs_basebackup: `gs_basebackup -D /backup/gaussdb/full_$(date +%Y%m%d_%H%M%S) -h primary_ip -p 5432 -U backup_user -W`。
