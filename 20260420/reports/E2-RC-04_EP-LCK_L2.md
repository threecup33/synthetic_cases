# 网络中断导致备份失败并引发残留锁死锁

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `E2-RC-04_EP-LCK_L2` |
| 生成模式 | direct |
| 根因 | E2-RC-04 — 网络中断致远程备份失败 |
| 表象入口 | OB-011 — 死锁日志出现 |
| 入口组 | EP-LCK |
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
  - `archive_mode` = `on`
  - `archive_command` = `cp %p /archive/%f`
  - `lock_timeout` = `1min`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| E2-RC-04 | RC | 网络中断致远程备份失败 | root_cause |
| OB-050 | OB | 备份进程退出码非0 | intermediate |
| OB-052 | OB | 备份进程长时间等待AccessShareLock | intermediate |
| OB-011 | OB | 死锁日志出现 | surface |

### 因果边

- **E2-RC-04** → **OB-050**: 使用gs_basebackup进行物理备份时，需要通过网络将数据文件流式传输到远程备份服务器。网络中断导致备份进程无法写入数据，进程异常退出并返回非0错误码。
- **OB-050** → **OB-052**: 备份进程异常退出后，其持有的AccessShareLock未能正常释放。由于备份进程是异常终止，锁管理器未能及时清理其锁信息，导致该锁在系统中残留，表现为一个会话长时间持有锁。
- **OB-052** → **OB-011**: 一个常规的DDL操作（如CREATE INDEX CONCURRENTLY）尝试获取AccessExclusiveLock，与残留的AccessShareLock冲突。同时，一个长时间运行的SELECT查询也尝试获取AccessShareLock。锁管理器检测到这两个事务互相等待对方持有的锁资源，形成死锁并写入死锁日志。

## 诊断过程

### 告警触发 [T+0m]

DBA在巡检时，发现数据库日志（pg_log/postgresql-2024-xx-xx_xxxxxx.log）中出现死锁报告。应用日志也反馈部分查询超时。

**观察到的现象**: OB-011

### 排查过程 [T+10m]

DBA首先连接到数据库，检查当前的锁等待情况，并定位死锁涉及的事务和对象。

**观察到的现象**: OB-011, OB-052

**执行的命令**:

```sql
gsql -d postgres -c "SELECT pid, locktype, relation::regclass, mode, granted, fastpath FROM pg_locks WHERE NOT granted;"
```

```sql
gsql -d postgres -c "SELECT pid, query, state, wait_event_type, wait_event FROM dbe_perf.session WHERE pid IN (SELECT pid FROM pg_locks WHERE NOT granted);"
```

```sql
gsql -d postgres -c "SELECT pg_read_file('pg_log/postgresql-2024-xx-xx_xxxxxx.log') WHERE pathname LIKE '%deadlock%';"
```

**关键发现**: 1. 发现一个DDL操作（pid 1001）在等待表'tbl_order'的AccessExclusiveLock。2. 发现一个SELECT查询（pid 1002）在等待同一个表的AccessShareLock。3. 死锁日志显示，pid 1001和pid 1002互相等待，但日志中还提到了一个不存在的pid 999持有AccessShareLock。4. 检查pg_stat_activity，未发现pid 999。

**考虑的假设**: B3-RC-01, B3-RC-03
**排除的假设**: B3-RC-01（长事务未及时提交持锁）: 未找到持有锁的长事务会话。, B3-RC-03（锁获取顺序不一致致死锁）: 现有会话的锁获取顺序清晰，但多出一个不存在的会话持锁，不符合典型死锁场景。

### 根因确认 [T+30m]

DBA怀疑是残留锁（orphaned lock）。检查系统近期进程退出记录，特别是备份相关操作。

**确认根因**: E2-RC-04
**证据**: 1. 检查操作系统日志（/var/log/messages），发现在死锁发生前约5分钟，网络出现了一次短暂的闪断（interface eth0 link down/up）。2. 检查备份调度日志，发现同一时间启动的gs_basebackup进程（pid 999）因网络中断失败。命令为：`gs_basebackup -D /remote_backup/server1/ -h primary_ip -p 5432 -U backup_user`。3. 该进程的退出码为1（非0），在备份服务器上生成的备份目录存在但文件不完整（OB-053）。4. 网络中断导致备份进程异常退出，未能释放其获取的AccessShareLock，这个残留的锁引发了后续真实的DDL和查询操作之间的死锁。

### 修复措施

清理残留锁，修复网络问题，并优化备份流程。

**修复操作**:

- 1. 在确认无业务影响后，重启主数据库节点以清除所有残留的锁：`gs_ctl restart -D /gaussdb/data`。
- 2. 与网络团队协作，排查并修复导致网络闪断的物理链路或交换机问题。
- 3. 在备份脚本中增加网络连通性检查，并在gs_basebackup命令中设置合理的连接超时（`--connect-timeout`）和读写超时参数。
- 4. 考虑为备份任务配置重试机制，并在失败后发送明确告警。
