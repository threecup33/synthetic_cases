# 批量导入长事务持锁导致业务查询大面积超时

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `B3-RC-01_EP-QRY_L1` |
| 生成模式 | direct |
| 根因 | B3-RC-01 — 长事务未及时提交持锁 |
| 表象入口 | OB-004 — 查询响应时间异常升高 |
| 入口组 | EP-QRY |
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
  - `lock_timeout` = `1min`
  - `max_connections` = `1000`
  - `shared_buffers` = `16GB`
  - `work_mem` = `64MB`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| B3-RC-01 | RC | 长事务未及时提交持锁 | root_cause |
| OB-010 | OB | 锁等待出现 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | surface |

### 因果边

- **B3-RC-01** → **OB-010**: 一个长时间运行的事务（例如，一个未提交的批量数据导入或分析任务）持有了某些表或行的排他锁（如 AccessExclusiveLock 或 RowExclusiveLock）。其他并发的事务在尝试访问这些被锁定的资源时，必须等待该长事务释放锁，从而在数据库内部形成锁等待队列。
- **OB-010** → **OB-004**: 由于锁等待，后续的查询（如常规的业务DML或SELECT操作）无法立即获取所需的锁资源，其执行被阻塞。这种阻塞导致查询的响应时间从正常的毫秒级急剧上升到数秒甚至数十秒，表现为应用端超时或用户投诉查询变慢。

## 诊断过程

### 告警触发 [T+0m]

DBA收到应用监控告警，显示核心交易系统的多个查询接口响应时间（P99）从平时的50ms内飙升至5秒以上，大量请求超时。应用日志显示数据库连接池中出现大量等待数据库响应的线程。

**观察到的现象**: OB-004

### 排查过程 [T+5m]

DBA首先登录主库，使用gsql检查数据库整体状态和活跃会话。

**观察到的现象**: OB-010

**执行的命令**:

```sql
gsql -d postgres -p 5432 -c "SELECT count(*) FROM pg_stat_activity WHERE state='active';"
```

```sql
gsql -d postgres -p 5432 -c "SELECT datname, usename, application_name, client_addr, state, query FROM pg_stat_activity WHERE state='active' ORDER BY query_start LIMIT 20;"
```

```sql
gsql -d postgres -p 5432 -c "SELECT locktype, relation::regclass, mode, granted, pid, query FROM pg_locks l JOIN pg_stat_activity a ON l.pid = a.pid WHERE NOT granted ORDER BY query_start;"
```

```sql
gsql -d postgres -p 5432 -c "SELECT waiting_pid, waiting_query, blocking_pid, blocking_query, wait_event_type, wait_event FROM dbe_perf.waiting_on_lock;"
```

**关键发现**: 1. 活跃会话数正常（约50个）。2. 发现一个来自ETL工具的会话（pid=7890）正在执行一个复杂的多表关联UPDATE语句，已运行超过2小时。3. `pg_locks`视图显示该会话持有了多个表的`AccessExclusiveLock`。4. `dbe_perf.waiting_on_lock`视图显示有超过30个其他会话正在等待pid=7890持有的锁，等待事件为`Lock`。

**考虑的假设**: B1-RC-01, C1-RC-01, B3-RC-01
**排除的假设**: B1-RC-01（缺少必要索引）：检查了被阻塞查询的执行计划（通过`EXPLAIN ANALYZE`），发现它们本身有合适的索引，但在等待锁的阶段就被阻塞了，并未进入实际扫描阶段。, C1-RC-01（CPU使用率高）：通过`top`命令查看数据库节点CPU使用率约为40%，并未达到瓶颈阈值。

### 根因确认 [T+15m]

进一步分析长事务的上下文和锁依赖关系，确认根因。

**确认根因**: B3-RC-01
**证据**: 1. 查询长事务详情：`gsql -c "SELECT xmin, xmax, * FROM pg_stat_activity WHERE pid=7890;"` 显示该事务的虚拟事务ID（`xmin`）已存在很久。2. 查询事务开始时间：`gsql -c "SELECT pg_stat_get_xact_start(7890);"` 确认该事务开始于2小时前。3. 结合`dbe_perf.waiting_on_lock`的输出，清晰地展示了因果链：pid=7890的长事务（一个未完成的批量UPDATE）持有了关键业务表的排他锁，导致后续所有需要访问这些表的业务查询（如订单查询、库存更新）全部被阻塞在锁等待上，从而引发了全局性的查询响应时间升高。

### 修复措施

与业务方（ETL团队）沟通后，确认该长事务可以中断。DBA采取措施终止长事务以释放锁。

**修复操作**:

- 使用`SELECT pg_terminate_backend(7890);`命令终止阻塞源头进程。
- 监控`dbe_perf.waiting_on_lock`视图，确认锁等待链消失。
- 观察应用监控，确认查询响应时间在1分钟内恢复到正常水平。
- 事后与开发团队复盘，建议将大批量更新操作拆分为小批次提交，并设置合理的语句超时（`statement_timeout`），避免单个事务长时间持锁。
