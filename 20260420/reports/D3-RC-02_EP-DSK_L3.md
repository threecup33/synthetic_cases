# 因序列被误删导致定时任务卡死、WAL堆积与磁盘空间告警

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `D3-RC-02_EP-DSK_L3` |
| 生成模式 | direct |
| 根因 | D3-RC-02 — 目标对象被删除（表/序列/函数） |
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
  - `lock_timeout` = `1min`
  - `wal_keep_segments` = `1024`
  - `max_connections` = `1000`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| D3-RC-02 | RC | 目标对象被删除（表/序列/函数） | root_cause |
| OB-005 | OB | 语句长时间running无进展 | intermediate |
| OB-012 | OB | 锁等待时间超过lock_timeout | intermediate |
| OB-011 | OB | 死锁日志出现 | intermediate |
| OB-025 | OB | WAL目录大小异常增长 | intermediate |
| OB-024 | OB | 磁盘使用率超过阈值 | surface |

### 因果边

- **D3-RC-02** → **OB-005**: 一个关键的定时任务（如数据清理函数）引用了已被删除的序列（seq_cleanup_log_id），导致该任务SQL在解析阶段就进入等待状态，无法执行也无法释放连接，表现为长时间running。
- **OB-005** → **OB-012**: 该卡住的定时任务连接持有一个事务ID，并尝试获取某些系统表的锁。当其他并发事务（如autovacuum或用户查询）也需要访问这些系统表时，会因锁等待而阻塞，等待时间最终超过lock_timeout设置。
- **OB-012** → **OB-011**: 多个被锁等待阻塞的事务，在尝试获取不同资源锁时，因等待链形成环路，触发了数据库的死锁检测机制，导致死锁日志被记录到pg_log中。
- **OB-011** → **OB-025**: 死锁检测和事务回滚会产生额外的WAL日志。更重要的是，由于存在长时间未决的事务（卡住的定时任务），导致数据库的‘oldestxmin’无法前进，进而使得VACUUM无法清理旧版本的元组，WAL日志也无法被及时回收和归档，在pg_xlog目录下持续堆积。
- **OB-025** → **OB-024**: WAL目录（pg_xlog）的异常、持续增长，最终占用了数据盘的大量空间，触发了磁盘使用率超过阈值的告警。

## 误导假设

### 假设 1: D3-RC-01 — 权限配置错误

- 支持该假设的 OB: OB-005
- 排除证据: DBA首先怀疑是定时任务执行账号权限不足。通过gsql连接后，执行 `\du` 检查角色权限，确认该角色拥有函数执行和序列访问权限。进一步使用 `SET ROLE` 切换到该角色并手动执行函数调用语句，错误信息明确为‘关系 "seq_cleanup_log_id" 不存在’ (ERROR: relation "seq_cleanup_log_id" does not exist)，而非权限错误 (ERROR: permission denied for sequence seq_cleanup_log_id)，从而排除了权限问题。

## 诊断过程

### 告警触发 [T+0m]

监控平台触发告警，显示数据库主节点（IP: 192.168.1.10）的 `/data` 分区磁盘使用率达到95%，超过90%的告警阈值。告警信息包含文件系统挂载点和使用量。

**观察到的现象**: OB-024

### 排查过程 [T+10m]

DBA登录主节点，首先使用 `df -h` 确认 `/data` 分区使用率高达96%。进入数据库数据目录 `/data/gaussdb/data`，使用 `du -sh * | sort -rh` 发现 `pg_xlog` 目录异常巨大，占用了近70%的空间，初步判断为WAL堆积。随后通过gsql连接数据库，检查当前活动会话和锁信息。

**观察到的现象**: OB-025, OB-005, OB-012

**执行的命令**:

```sql
df -h /data
```

```sql
cd /data/gaussdb/data && du -sh * | sort -rh
```

```sql
gsql -d postgres -p 26000 -c "SELECT pid, usename, application_name, state, query, query_start FROM pg_stat_activity WHERE state != 'idle' ORDER BY query_start;"
```

```sql
gsql -d postgres -p 26000 -c "SELECT locktype, relation::regclass, mode, granted, pid, query FROM pg_locks l LEFT JOIN pg_stat_activity a ON l.pid = a.pid WHERE a.pid IS NOT NULL AND granted = false;"
```

**关键发现**: 1. `pg_xlog` 目录大小约200GB。2. 发现一个来自应用‘pg_cron’的会话，其query字段显示为 `SELECT nextval('seq_cleanup_log_id')`，状态为 ‘active’，但已持续运行超过12小时。3. 存在多个其他会话在等待 `AccessShareLock`，被阻塞的PID指向上述卡住的pg_cron会话。

**考虑的假设**: D3-RC-01, D3-RC-02, B2-RC-01
**排除的假设**: D3-RC-01 (权限配置错误) - 通过切换角色执行SQL，错误信息明确为对象不存在，而非权限不足。, B2-RC-01 (等待行锁) - 检查pg_locks未发现该会话持有任何表级行锁，其等待的锁是系统表上的。

### 根因确认 [T+45m]

聚焦于卡住的SQL语句 `SELECT nextval('seq_cleanup_log_id')`。首先检查该序列是否存在，并追溯其被删除的记录。同时检查数据库日志，寻找死锁和对象删除的线索。

**执行的命令**:

```sql
gsql -d postgres -p 26000 -c "\d seq_cleanup_log_id"
```

```sql
gsql -d postgres -p 26000 -c "SELECT schemaname, relname FROM pg_class c JOIN pg_namespace n ON c.relnamespace = n.oid WHERE relkind = 'S' AND relname LIKE '%cleanup_log%';"
```

```sql
tail -n 1000 /data/gaussdb/data/pg_log/postgresql-*.log | grep -E '(ERROR|FATAL).*seq_cleanup_log_id|deadlock'
```

```sql
gsql -d myappdb -p 26000 -c "SELECT proname, prosrc FROM pg_proc WHERE prosrc LIKE '%seq_cleanup_log_id%';"
```

**确认根因**: D3-RC-02
**证据**: 1. 序列 `seq_cleanup_log_id` 不存在。2. 在数据库日志中发现两天前的记录：`ERROR:  relation "seq_cleanup_log_id" does not exist`，来自一个手动执行的DDL删除语句 `DROP SEQUENCE seq_cleanup_log_id CASCADE;`。3. 进一步查询发现，应用数据库 `myappdb` 中有一个名为 `proc_daily_cleanup()` 的存储过程，其函数定义中包含 `nextval('seq_cleanup_log_id')`。该存储过程被pg_cron定时调用。序列被删除后，存储过程执行立即失败，但pg_cron的任务会话状态异常，未正确退出，一直卡在解析/等待阶段，并持有事务。

### 修复措施

解决步骤分为紧急释放空间和根本修复。首先终止卡住的会话以释放锁并允许WAL回收，然后重建缺失的序列对象。

**修复操作**:

- 1. 使用 `SELECT pg_terminate_backend(pid);` 终止卡住的pg_cron会话PID。
- 2. 观察 `pg_xlog` 目录，确认WAL开始被清理，空间逐渐释放。
- 3. 在 `myappdb` 库中，根据备份或应用定义，重新创建序列： `CREATE SEQUENCE seq_cleanup_log_id START 1;`。
- 4. 验证存储过程 `proc_daily_cleanup()` 可以正常执行。
- 5. 审查并加强运维规范，禁止在业务库中直接执行未经验证的DROP命令，建议使用维护窗口并提前检查对象依赖。
