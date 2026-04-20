# 并发转账业务锁序不当引发死锁，导致线程池队列积压

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `B3-RC-03_EP-THR_L2` |
| 生成模式 | direct |
| 根因 | B3-RC-03 — 锁获取顺序不一致致死锁 |
| 表象入口 | OB-014 — 线程池队列积压 |
| 入口组 | EP-THR |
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
  - `max_connections` = `500`
  - `thread_pool_workers` = `100`
  - `lock_timeout` = `5min`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| B3-RC-03 | RC | 锁获取顺序不一致致死锁 | root_cause |
| OB-011 | OB | 死锁日志出现 | intermediate |
| OB-012 | OB | 锁等待时间超过lock_timeout | intermediate |
| OB-014 | OB | 线程池队列积压 | surface |

### 因果边

- **B3-RC-03** → **OB-011**: 两个并发事务以相反的顺序请求对表A和表B的行级排他锁（FOR UPDATE），形成循环等待，数据库检测到死锁并记录日志。
- **OB-011** → **OB-012**: 死锁发生后，数据库会随机中止其中一个事务以解除死锁，被中止的事务回滚，其持有的锁被释放。但其他等待该锁的事务在等待期间，其等待时间可能已经超过了配置的 lock_timeout（例如5分钟），导致这些事务因超时而被取消。
- **OB-012** → **OB-014**: 大量事务因锁等待超时而被取消，但应用端未正确处理超时异常，立即发起重试。这些重试请求与新的业务请求一起涌入，由于线程池中的工作线程被长时间运行的查询或死锁/超时回滚的事务占用，新请求无法立即获得线程执行，开始在队列中积压。

## 诊断过程

### 告警触发 [T+0m]

监控系统告警显示数据库连接池队列积压，大量应用日志报错“连接获取超时”。通过 gsql 连接数据库缓慢。

**观察到的现象**: OB-014

### 排查过程 [T+5m]

登录数据库主节点，首先检查当前活跃会话和线程池状态。

**观察到的现象**: OB-010, OB-005

**执行的命令**:

```sql
gsql -d postgres -c "SELECT count(*), state FROM dbe_perf.session_stat GROUP BY state;"
```

```sql
gsql -d postgres -c "SELECT * FROM dbe_perf.thread_wait_status WHERE thread_name LIKE '%worker%' LIMIT 10;"
```

```sql
gsql -d postgres -c "SELECT waiting, count(*) FROM pg_stat_activity WHERE state='active' GROUP BY waiting;"
```

```sql
gsql -d postgres -c "SELECT query, state, wait_event_type, wait_event, pg_blocking_pids(pid) FROM pg_stat_activity WHERE state='active' AND wait_event_type IS NOT NULL ORDER BY state_change;"
```

**关键发现**: 发现大量活跃会话（state='active'）处于等待状态（waiting=true），且 wait_event_type 多为 'Lock'。进一步查询发现多个会话在等待行锁，并存在锁等待链。同时，注意到 pg_log/ 目录下近期有大量日志。

**考虑的假设**: B3-RC-01, B3-RC-02
**排除的假设**: B3-RC-01：检查了长事务（`SELECT * FROM pg_stat_activity WHERE state='idle in transaction' AND now() - xact_start > interval '10 min';`），未发现明显长事务。, B3-RC-02：检查了近期DDL操作记录和锁类型（`SELECT mode, granted FROM pg_locks WHERE relation IN (SELECT oid FROM pg_class WHERE relname IN ('accounts', 'transfers'));`），未发现 AccessExclusiveLock 等待。

### 根因确认 [T+15m]

排查锁等待和日志，定位死锁根源。

**确认根因**: B3-RC-03
**证据**: 1. 查询死锁日志：`tail -n 100 /var/log/gaussdb/pg_log/postgresql-*.log | grep -A 20 -B 5 'deadlock detected'`。发现多条死锁记录，关键信息显示事务一锁定表`accounts`行`id=100`后请求锁`id=200`，事务二锁定表`accounts`行`id=200`后请求锁`id=100`。
2. 分析应用代码（模拟）：发现“转账”业务逻辑中，对于“从A账户转到B账户”和“从B账户转到A账户”的并发请求，其更新`accounts`表余额的SQL语句中`WHERE`条件顺序固定为`WHERE id IN (:from_id, :to_id) ORDER BY id ASC`，但应用层传入的参数顺序（from_id, to_id）是相反的，导致两个并发事务实际以`(100,200)`和`(200,100)`的顺序请求行锁，形成循环等待。
3. 验证：在测试环境模拟此并发场景，可稳定复现死锁及后续的线程池队列积压现象。

### 修复措施

修复应用逻辑，统一锁获取顺序，并优化线程池配置以增强韧性。

**修复操作**:

- 1. 紧急措施：重启部分应用实例，暂时降低并发压力，清空线程池队列。
- 2. 根本解决：修改应用层“转账”业务逻辑，强制规定无论参数顺序如何，更新`accounts`表时，总是先锁ID小的行，再锁ID大的行（例如在SQL中固定使用`ORDER BY id ASC`）。
- 3. 配置优化：评估后适当调大`thread_pool_workers`（从100调整到150），并设置`lock_timeout`为更合理的值（从5min调整到30s），让锁等待更快失败，避免线程长时间占用。
- 4. 监控增强：增加对`dbe_perf.deadlocks`视图的监控，并设置死锁次数每分钟告警阈值。
