# 大批量更新引发行锁竞争导致CPU饱和

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `B3-RC-04_EP-CPU_L2` |
| 生成模式 | direct |
| 根因 | B3-RC-04 — 大批量更新未分批执行 |
| 表象入口 | OB-016 — CPU使用率持续超过90% |
| 入口组 | EP-CPU |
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
  - `max_connections` = `1000`
  - `lockwait_timeout` = `20min`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| B3-RC-04 | RC | 大批量更新未分批执行 | root_cause |
| OB-010 | OB | 锁等待出现 | intermediate |
| OB-018 | OB | pg_stat_activity显示大量active查询 | intermediate |
| OB-016 | OB | CPU使用率持续超过90% | surface |

### 因果边

- **B3-RC-04** → **OB-010**: 一个未分批的大批量UPDATE语句（例如UPDATE t SET c1=c1+1 WHERE c2>0）会一次性锁定大量行，产生RowExclusiveLock。后续对该表的DML操作（如SELECT FOR UPDATE, UPDATE, DELETE）需要获取相同或冲突的行锁，从而在锁管理器上形成大量等待队列。
- **OB-010** → **OB-018**: 大量会话因等待行锁而被阻塞，状态在pg_stat_activity中显示为'active'，但实际执行时间（query_start）远早于当前时间，且wait_event_type为'Lock'。这些会话虽然被阻塞，但后端进程仍处于活动状态，占用数据库连接和线程池资源。
- **OB-018** → **OB-016**: 大量活跃的后端进程（包括阻塞者和被阻塞者）持续运行，竞争CPU资源以进行锁管理、WAL日志写入、以及尝试获取锁的循环检查。同时，其他未被阻塞的并发查询也在执行，共同导致系统CPU使用率持续处于高位。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发CPU使用率告警，显示数据库主节点CPU使用率持续超过95%，持续时间超过10分钟。

**观察到的现象**: OB-016

### 排查过程 [T+5m]

DBA登录主节点，首先使用top命令确认是数据库进程（gaussdb）导致CPU高。随后通过gsql连接数据库，检查当前活动会话。

**观察到的现象**: OB-018, OB-010

**执行的命令**:

```sql
top -c -p `pidof gaussdb`
```

```sql
gsql -d postgres -c "SELECT pid, query_start, state, wait_event_type, wait_event, query FROM dbe_perf.session_stat_activity WHERE state != 'idle' ORDER BY query_start;"
```

```sql
gsql -d postgres -c "SELECT locktype, relation::regclass, mode, granted, pid, fastpath FROM pg_locks WHERE pid IN (SELECT pid FROM dbe_perf.session_stat_activity WHERE state != 'idle') AND mode LIKE '%Exclusive%' ORDER BY relation;"
```

```sql
gsql -d postgres -c "SELECT relation::regclass, count(*) as lock_count FROM pg_locks WHERE mode = 'RowExclusiveLock' AND granted GROUP BY relation ORDER BY lock_count DESC LIMIT 5;"
```

**关键发现**: 1. gaussdb进程CPU占用率高达98%。2. pg_stat_activity显示有超过50个会话状态为'active'，其中大部分会话的query_start时间在15分钟前，且wait_event_type为'Lock'，等待的是同一个表't_order'。3. 在pg_locks中发现表't_order'上存在大量已授予的'RowExclusiveLock'，由一个pid为12345的会话持有。该会话正在执行一个UPDATE语句。4. 其他会话正在等待't_order'表上的行锁。

**考虑的假设**: C1-RC-01, C1-RC-02, B3-RC-04
**排除的假设**: C1-RC-01: 全表扫描通常不会导致如此多会话长时间处于'active'且等待锁的状态。检查pg_stat_statements未发现近期有大量全表扫描的慢查询。, C1-RC-02: 高并发短查询通常不会导致锁等待事件集中在一个表上，且查询响应时间会普遍升高，而非大量会话长时间挂起。

### 根因确认 [T+15m]

进一步分析持有大量行锁的会话（pid=12345）正在执行的SQL语句。

**确认根因**: B3-RC-04
**证据**: 执行命令 `gsql -d postgres -c "SELECT query FROM dbe_perf.session_stat_activity WHERE pid = 12345;"`，发现该会话正在执行：`UPDATE t_order SET status = 'processed' WHERE create_time < '2024-01-01';`。该表有数千万行记录，符合条件的记录约500万行。该UPDATE语句未使用分批（如LIMIT子句或游标），试图一次性更新所有目标行，导致长时间持有数百万行的RowExclusiveLock。这正是引发大规模锁等待（OB-010）和大量活跃会话（OB-018）的根源，进而导致CPU资源被大量用于锁管理和进程调度，最终表现为CPU饱和（OB-016）。

### 修复措施

与开发团队沟通后，决定终止该长事务，并优化批量更新逻辑。

**修复操作**:

- 1. 使用 `SELECT pg_terminate_backend(12345);` 终止持有锁的长更新会话。
- 2. 锁释放后，观察pg_stat_activity中阻塞的会话陆续恢复正常执行，CPU使用率在几分钟内下降至正常水平（~30%）。
- 3. 建议应用侧将大批量更新改造为分批执行，例如使用 `UPDATE ... WHERE id IN (SELECT id FROM ... WHERE create_time < '2024-01-01' LIMIT 10000)` 循环执行，并在每批之间短暂提交。
- 4. 审查并考虑调整 `lockwait_timeout` 参数，避免单个慢查询过度影响系统。
