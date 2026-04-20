# 大批量更新阻塞并发事务导致CPU空转

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `B3-RC-04_EP-CPU_L1` |
| 生成模式 | direct |
| 根因 | B3-RC-04 — 大批量更新未分批执行 |
| 表象入口 | OB-016 — CPU使用率持续超过90% |
| 入口组 | EP-CPU |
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
  - `max_connections` = `1000`
  - `shared_buffers` = `32GB`
  - `work_mem` = `64MB`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| B3-RC-04 | RC | 大批量更新未分批执行 | root_cause |
| OB-010 | OB | 锁等待出现 | intermediate |
| OB-016 | OB | CPU使用率持续超过90% | surface |

### 因果边

- **B3-RC-04** → **OB-010**: 应用端发起一个未使用LIMIT分页的UPDATE语句，一次性更新数百万行数据。该事务需要获取并持有目标表上的RowExclusiveLock，直到事务结束。在此期间，其他并发事务尝试对同一张表进行DML操作（如INSERT、UPDATE、DELETE）时，会因等待相同的RowExclusiveLock而被阻塞，形成锁等待队列。
- **OB-010** → **OB-016**: 大量并发事务因锁等待而被阻塞，无法完成工作。这些被阻塞的会话进程（backend）并未释放其占用的CPU资源，而是持续处于活跃的等待状态，并不断尝试获取锁（spinlock），导致CPU空转。同时，持有锁的大事务本身也在持续进行数据扫描和更新，消耗大量CPU。两者叠加，使得数据库进程的CPU使用率持续超过90%。

## 诊断过程

### 告警触发 [T+0m]

监控平台触发CPU使用率告警，显示数据库主节点CPU使用率持续在95%以上，load average达到16（服务器为8核CPU）。业务侧反馈多个应用接口响应缓慢或超时。

**观察到的现象**: OB-016

### 排查过程 [T+5m]

使用gsql连接到主库，首先检查当前活跃会话和等待事件。

**观察到的现象**: OB-010

**执行的命令**:

```sql
gsql -d postgres -p 5432 -c "SELECT pid, usename, application_name, state, query, wait_event_type, wait_event FROM pg_stat_activity WHERE state != 'idle' ORDER BY query_start;"
```

```sql
gsql -d postgres -p 5432 -c "SELECT locktype, relation::regclass, mode, granted, pid, query FROM pg_locks l JOIN pg_stat_activity a ON l.pid = a.pid WHERE NOT granted ORDER BY query_start;"
```

```sql
gsql -d postgres -p 5432 -c "SELECT * FROM dbe_perf.wait_events WHERE wait_status='waiting' ORDER BY wait_count DESC LIMIT 10;"
```

**关键发现**: 发现大量会话（超过50个）的state为'active'，但wait_event_type为'Lock'，wait_event为'relation'或'tuple'，表明它们在等待锁。进一步查询未授予的锁，发现大量会话在等待对同一张业务表（例如`user_orders`）的RowExclusiveLock。其中一个会话（pid 12345）持有该锁，其执行的SQL是一个不带WHERE条件限制的UPDATE语句：`UPDATE user_orders SET status = 'processed' WHERE create_time < '2024-01-01';`，该语句预估影响行数超过500万。

**考虑的假设**: C1-RC-01, C1-RC-02, B3-RC-04
**排除的假设**: C1-RC-01 (大量并发全表扫描)：检查`pg_stat_statements`未发现异常多的全表扫描查询。C1-RC-02 (高并发短查询CPU争抢)：虽然连接数高，但多数会话处于等待状态，并非在执行短查询。

### 根因确认 [T+15m]

确认根因为一个设计不当的大批量更新操作。

**确认根因**: B3-RC-04
**证据**: 1. 锁分析确认：持有锁的会话（pid 12345）正在执行一个影响数百万行的大UPDATE，且事务未提交（通过`SELECT * FROM pg_stat_activity WHERE pid=12345;`查看`xact_start`时间，发现事务已开启超过10分钟）。2. 阻塞链分析：使用`pg_blocking_pids(12345)`函数返回空，但`SELECT pg_blocking_pids(pid) FROM pg_stat_activity WHERE wait_event_type='Lock';`显示大量会话被pid 12345阻塞。3. 应用日志确认：与应用开发团队核实，该UPDATE语句是夜间批量处理任务的一部分，本次因代码逻辑错误未添加分页（LIMIT）和分批提交逻辑，导致单事务处理全部数据。

### 修复措施

紧急终止阻塞源，并优化批量处理逻辑。

**修复操作**:

- 评估后，决定终止源头事务以快速恢复业务。执行：`SELECT pg_terminate_backend(12345);`。
- 监控锁等待和CPU使用率，确认在源头事务终止后，被阻塞的会话陆续完成，CPU使用率在几分钟内回落至正常水平（30%以下）。
- 与开发团队协作，将原批量更新逻辑修改为使用游标或`LIMIT ... OFFSET`进行分批次更新，并在每批次后执行`COMMIT`，以缩短单次事务持锁时间。例如：`DO $$ DECLARE batch_size INT := 10000; offset_val INT := 0; affected_rows INT; BEGIN LOOP UPDATE user_orders SET status = 'processed' WHERE create_time < '2024-01-01' AND ctid = ANY (SELECT ctid FROM user_orders WHERE create_time < '2024-01-01' ORDER BY ctid LIMIT batch_size OFFSET offset_val); GET DIAGNOSTICS affected_rows = ROW_COUNT; COMMIT; offset_val := offset_val + batch_size; EXIT WHEN affected_rows = 0; END LOOP; END $$;`
- 建议在应用层增加对大事务的监控和超时控制。
