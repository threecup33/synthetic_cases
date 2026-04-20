# 大批量更新并发执行导致死锁频发

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `B3-RC-04_EP-LCK_L1` |
| 生成模式 | direct |
| 根因 | B3-RC-04 — 大批量更新未分批执行 |
| 表象入口 | OB-011 — 死锁日志出现 |
| 入口组 | EP-LCK |
| 复杂度等级 | L2 (score=3) |
| 链路深度 | 2 |
| 涉及 OB 数 | 2 |
| 误导假设数 | 0 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 主备
- 节点数: 3
- 数据库版本: openGauss 5.0.0
- 关键配置:
  - `deadlock_timeout` = `1s`
  - `max_connections` = `500`
  - `lockwait_timeout` = `20min`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| B3-RC-04 | RC | 大批量更新未分批执行 | root_cause |
| OB-010 | OB | 锁等待出现 | intermediate |
| OB-011 | OB | 死锁日志出现 | surface |

### 因果边

- **B3-RC-04** → **OB-010**: 应用在一个事务中执行大批量更新（例如 `UPDATE large_table SET status = 'processed' WHERE create_time < '2024-01-01'`），该操作需要获取并持有大量行锁。当多个此类事务并发执行时，它们会互相等待对方持有的行锁，形成广泛的锁等待。
- **OB-010** → **OB-011**: 在复杂的锁等待场景下，如果两个或多个并发事务的锁获取顺序不一致（例如，事务A先锁行1再锁行2，事务B先锁行2再锁行1），当它们同时执行并互相等待对方释放锁时，就会形成死锁。数据库的死锁检测器（deadlock_timeout后）会检测到这种循环等待并中止其中一个事务，在日志中记录死锁信息。

## 诊断过程

### 告警触发 [T+0m]

DBA收到应用告警，显示多个业务线程因数据库死锁而失败。检查数据库服务器日志（`/gaussdb/data/pg_log/postgresql-2024-*.log`），发现频繁出现 `ERROR:  deadlock detected` 日志条目。

**观察到的现象**: OB-011

### 排查过程 [T+5m]

DBA登录主库，首先检查当前的锁等待情况。

**观察到的现象**: OB-010

**执行的命令**:

```sql
gsql -d postgres -c "SELECT pid, locktype, relation::regclass, mode, granted, fastpath FROM pg_locks WHERE NOT granted;"
```

```sql
gsql -d postgres -c "SELECT w.query as waiting_query, w.pid as waiting_pid, w.usename as waiting_user, l.query as locking_query, l.pid as locking_pid, l.usename as locking_user, l.mode as lock_mode FROM dbe_perf.waiting_locks w JOIN dbe_perf.locks l ON w.pid = l.pid WHERE w.wait_status='waiting';"
```

**关键发现**: 发现大量会话在等待 `RowShareLock` 或 `RowExclusiveLock`，且被阻塞的会话都指向同一个大表 `order_history`。锁持有者也是正在对该表执行操作的会话。

**考虑的假设**: B3-RC-01, B3-RC-02, B3-RC-03, B3-RC-04
**排除的假设**: B3-RC-01：检查 `pg_stat_activity`，未发现异常长的空闲事务（`state='idle in transaction'`）。, B3-RC-02：检查近期DDL操作日志，未发现对 `order_history` 表的ALTER TABLE等操作。, B3-RC-03：死锁日志显示涉及的表是同一个，但锁获取顺序不一致是死锁的直接诱因，需要找到导致这种顺序不一致的源头操作。

### 根因确认 [T+15m]

DBA进一步分析导致锁等待的SQL语句。通过关联 `pg_stat_activity` 和锁信息，定位到活跃会话正在执行的SQL。

**确认根因**: B3-RC-04
**证据**: 在多个持有锁的会话中，发现它们都在执行同一条SQL：`UPDATE order_history SET archive_flag = 'Y' WHERE create_time < '2024-01-01';`。该表有数亿条记录，WHERE条件匹配超过5000万行。应用同时启动了10个这样的任务进行历史数据归档，每个任务都是一个独立的事务。由于更新是逐行进行并加锁，且执行计划可能因数据分布导致不同会话访问行的物理顺序不同，最终引发了大规模的锁等待和死锁。检查应用配置确认其未对大批量更新进行分批（如使用LIMIT子句）或设置较低的并发度。

### 修复措施

修复措施分为数据库侧临时缓解和应用侧根本解决。

**修复操作**:

- 临时措施：联系应用负责人，暂停所有并发归档任务。通过 `SELECT pg_terminate_backend(pid)` 终止部分阻塞严重的会话，解除锁等待链。
- 根本解决：1. 指导应用开发将大批量更新改为分批执行，例如使用 `UPDATE ... WHERE ctid IN (SELECT ctid FROM ... LIMIT 10000)` 并在循环中提交。2. 建议在业务低峰期执行此类任务，并严格控制并发数。3. 评估对 `create_time` 条件字段建立索引或使用分区表，以缩小单次更新扫描范围。
