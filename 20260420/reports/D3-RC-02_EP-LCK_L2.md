# 因表被删除操作引发的锁超时与死锁告警

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `D3-RC-02_EP-LCK_L2` |
| 生成模式 | direct |
| 根因 | D3-RC-02 — 目标对象被删除（表/序列/函数） |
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
  - `lock_timeout` = `2min`
  - `deadlock_timeout` = `1s`
  - `log_lock_waits` = `on`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| D3-RC-02 | RC | 目标对象被删除（表/序列/函数） | root_cause |
| OB-010 | OB | 锁等待出现 | intermediate |
| OB-012 | OB | 锁等待时间超过lock_timeout | intermediate |
| OB-011 | OB | 死锁日志出现 | surface |

### 因果边

- **D3-RC-02** → **OB-010**: 应用会话A执行一个删除表的DDL语句（DROP TABLE），该操作需要获取目标表的AccessExclusiveLock。与此同时，应用会话B正在执行一个对该表的查询（SELECT），该查询已持有AccessShareLock。DDL操作等待查询释放其共享锁，形成锁等待。
- **OB-010** → **OB-012**: 由于查询会话B是一个长时间运行的复杂报表查询，其持有的AccessShareLock长时间不释放。DDL会话A的锁等待时间超过了数据库配置的lock_timeout（例如默认的2分钟），导致会话A因锁等待超时而报错并尝试回滚其事务。
- **OB-012** → **OB-011**: 当DDL会话A因锁等待超时开始回滚时，它需要获取事务回滚相关的内部锁。此时，若有第三个应用会话C（例如一个后台清理任务）也因其他操作在等待相关锁，且其锁获取顺序与回滚事务A形成循环等待，数据库的死锁检测器（deadlock_timeout后）被触发，检测到循环依赖并选择牺牲其中一个事务（通常是会话C），在日志中记录死锁信息。

## 诊断过程

### 告警触发 [T+0m]

监控系统告警显示数据库主节点日志中出现死锁记录（FATAL: deadlock detected）。应用侧反馈部分报表查询偶尔失败，报错为“canceling statement due to lock timeout”。

**观察到的现象**: OB-011

### 排查过程 [T+5m]

DBA登录主库，首先检查最近的数据库日志（pg_log）。发现确实存在死锁记录，但死锁涉及的对象信息不完整。同时，日志中频繁出现“canceling statement due to lock timeout”的报错，涉及对某业务表`t_order`的操作。使用gsql连接数据库，查询当前的锁等待情况。

**观察到的现象**: OB-010, OB-012

**执行的命令**:

```sql
tail -100 /gaussdb/data/db1/pg_log/postgresql-2024-*.log | grep -E "deadlock|lock timeout"
```

```sql
gsql -d postgres -c "SELECT pg_blocking_pids(pid), wait_event_type, wait_event, query FROM dbe_perf.session WHERE state='active';"
```

```sql
gsql -d postgres -c "SELECT locktype, relation::regclass, mode, granted, pid, query FROM dbe_perf.locks l JOIN dbe_perf.session s ON l.pid = s.pid WHERE NOT granted OR mode LIKE '%Exclusive%' ORDER BY relation;"
```

**关键发现**: 1. 日志确认存在死锁和锁超时。2. 当前`dbe_perf.session`视图显示无活跃的阻塞会话。3. 历史锁信息已消失。需要从WAL或更早日志挖掘。检查`pg_stat_statements`寻找高频锁超时语句。

**考虑的假设**: B3-RC-01, B3-RC-02, D3-RC-02
**排除的假设**: B3-RC-01 (长事务未及时提交持锁)：检查`dbe_perf.transaction`视图，未发现异常长事务。, B3-RC-02 (DDL与DML争锁)：是可能的直接原因，但需要确定具体DDL对象和场景。

### 根因确认 [T+25m]

进一步分析应用日志和数据库审计日志（如果开启），定位锁超时报错发生的时间点。回溯该时间点前后的数据库日志，寻找更详细的锁等待和DDL操作记录。使用gsql查询系统表，确认目标表是否存在。

**确认根因**: D3-RC-02
**证据**: 在锁超时发生前约1分钟的日志中，发现一条由应用账号执行的`DROP TABLE t_order_backup`语句。查询`pg_class`系统表确认`t_order_backup`表已不存在。同时，在死锁发生时间点附近，日志显示存在一个对`t_order_backup`的查询（来自报表系统）。根本原因是：运维脚本错误地删除了一个仍被报表系统查询引用的中间表`t_order_backup`。DROP操作被长时间运行的报表查询阻塞并超时，在超时回滚过程中，与系统其他后台任务产生了锁循环，进而触发死锁检测。

### 修复措施

1. 立即停止错误的运维脚本。2. 与开发确认`t_order_backup`表可删除后，在业务低峰期，确保无任何会话访问该表时，重新执行DROP TABLE。3. 优化运维流程，DDL操作前增加检查：查询`dbe_perf.session`和`pg_locks`确认目标表无锁。4. 建议应用端对报表查询增加超时设置，避免长时间持锁。

**修复操作**:

- 停止并审查自动化运维任务
- gsql -d postgres -c "SELECT count(*) FROM dbe_perf.session WHERE query LIKE '%t_order_backup%' OR query LIKE '%t_order_backup%';"  -- 确认无关联查询
- 在维护窗口执行: gsql -d postgres -c 'DROP TABLE IF EXISTS t_order_backup;'
- 修改运维脚本，增加前置锁检查逻辑
