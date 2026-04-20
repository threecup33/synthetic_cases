# 批量插入重试引发死锁与WAL膨胀致磁盘空间告警

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `D3-RC-04_EP-DSK_L3` |
| 生成模式 | direct |
| 根因 | D3-RC-04 — 约束冲突（唯一键/外键） |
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
  - `lock_timeout` = `3s`
  - `wal_keep_segments` = `1024`
  - `max_connections` = `500`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| D3-RC-04 | RC | 约束冲突（唯一键/外键） | root_cause |
| OB-005 | OB | 语句长时间running无进展 | intermediate |
| OB-012 | OB | 锁等待时间超过lock_timeout | intermediate |
| OB-011 | OB | 死锁日志出现 | intermediate |
| OB-025 | OB | WAL目录大小异常增长 | intermediate |
| OB-024 | OB | 磁盘使用率超过阈值 | surface |

### 因果边

- **D3-RC-04** → **OB-005**: 应用层批量插入数据时，因唯一键冲突导致插入失败，但应用未正确处理异常，而是不断重试相同的插入语句。每次重试都因唯一键冲突而回滚，但语句本身在等待锁或执行，表现为长时间running。
- **OB-005** → **OB-012**: 大量长时间运行的插入语句持有事务锁，后续尝试对同一表进行DDL操作（如创建索引）的事务因等待AccessExclusiveLock而阻塞，等待时间超过了lock_timeout参数设置。
- **OB-012** → **OB-011**: 锁等待超时后，应用可能发起新的事务重试，与原有事务形成交叉锁等待关系（例如，事务A持有表T1的锁等待表T2，事务B持有表T2的锁等待表T1），最终被数据库死锁检测器检测并记录。
- **OB-011** → **OB-025**: 死锁检测器会中断其中一个事务以解除死锁，导致该事务回滚。大量的事务回滚和持续的重试产生了远超正常业务量的WAL日志，且由于主备复制延迟，主库无法及时清理这些WAL文件，导致WAL目录大小异常增长。
- **OB-025** → **OB-024**: WAL目录（pg_xlog）位于数据盘，其异常增长直接占用了大量磁盘空间，最终导致整个数据盘的磁盘使用率超过告警阈值（如90%）。

## 误导假设

### 假设 1: D3-RC-01 — 

- 支持该假设的 OB: OB-005
- 排除证据: DBA使用gsql连接数据库，执行`\du`和`SELECT * FROM pg_roles WHERE rolname = 'app_user';`检查应用账号权限，确认其拥有目标表的INSERT权限。同时，检查pg_hba.conf确认连接配置正确。进一步，在问题表上执行`INSERT INTO ... VALUES (...);`手动测试，可以成功执行，排除了权限问题。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发磁盘使用率告警，显示主库数据盘使用率已达92%，超过90%的阈值。告警信息显示主要增长点在数据库数据目录。

**观察到的现象**: OB-024

### 排查过程 [T+10m]

DBA登录主库，首先检查磁盘空间占用详情，发现pg_xlog目录异常巨大。同时，通过gsql检查当前活动会话，发现大量长时间运行的INSERT语句和等待锁的会话。

**观察到的现象**: OB-025, OB-005, OB-012

**执行的命令**:

```sql
df -h /data/gaussdb/data
```

```sql
du -sh /data/gaussdb/data/pg_xlog/* | sort -rh | head -10
```

```sql
gsql -d postgres -c "SELECT pid, query, state, wait_event_type, wait_event, query_start, now()-query_start AS duration FROM dbe_perf.session WHERE state='active' ORDER BY duration DESC LIMIT 20;"
```

**关键发现**: 1. /data/gaussdb/data/pg_xlog目录占用超过200GB。2. 有超过50个会话执行相同的INSERT语句，状态为'active'，持续时间超过10分钟。3. 另有会话显示等待事件类型为'Lock'，等待事件为'relation'。

**考虑的假设**: D3-RC-01, D3-RC-04, B3-RC-01
**排除的假设**: D3-RC-01：通过检查应用账号权限和手动测试插入，确认权限正常。

### 根因确认 [T+45m]

进一步分析长时间运行的INSERT语句。检查数据库日志（pg_log），发现大量死锁记录和唯一键冲突错误。联系应用开发人员，确认其批量导入逻辑在遇到错误时会无限重试。

**执行的命令**:

```sql
tail -100 /data/gaussdb/data/pg_log/postgresql-*.log | grep -E "(deadlock|duplicate key)"
```

```sql
gsql -d postgres -c "\d+ conflict_table"
```

```sql
gsql -d postgres -c "SELECT schemaname, tablename, indexname FROM pg_indexes WHERE tablename = 'conflict_table' AND indisunique;"
```

**确认根因**: D3-RC-04
**证据**: 1. 数据库日志中频繁出现`ERROR: duplicate key value violates unique constraint "conflict_table_pkey"`。2. 表`conflict_table`上存在主键约束。3. 应用日志确认，批量导入程序在捕获到数据库错误后，未区分错误类型，简单进行了全量重试，导致包含冲突数据的同一批SQL被反复执行、回滚，引发了后续的锁竞争、死锁和WAL日志的异常累积。

### 修复措施

修复措施分为紧急处理和根本解决。

**修复操作**:

- 紧急处理：1. 与业务方确认后，终止所有长时间运行的批量插入会话：`SELECT pg_terminate_backend(pid) FROM dbe_perf.session WHERE query LIKE 'INSERT INTO conflict_table%' AND state='active';`。2. 清理WAL日志：在确认备库同步正常后，执行检查点并清理旧日志（需谨慎评估）。
- 根本解决：1. 修复应用逻辑：在批量插入时，使用`ON CONFLICT DO NOTHING`或先进行冲突检测，避免无意义的重试。2. 为批量任务设置合理的重试次数和退避策略。3. 监控WAL目录大小并设置告警。
