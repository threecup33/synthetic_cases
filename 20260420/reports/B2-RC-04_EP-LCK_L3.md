# 存储过程死循环引发连锁锁超时与死锁告警

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `B2-RC-04_EP-LCK_L3` |
| 生成模式 | direct |
| 根因 | B2-RC-04 — 函数/存储过程内部死循环 |
| 表象入口 | OB-011 — 死锁日志出现 |
| 入口组 | EP-LCK |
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
  - `deadlock_timeout` = `1s`
  - `max_connections` = `500`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| B2-RC-04 | RC | 函数/存储过程内部死循环 | root_cause |
| OB-005 | OB | 语句长时间running无进展 | intermediate |
| OB-012 | OB | 锁等待时间超过lock_timeout | intermediate |
| OB-010 | OB | 锁等待出现 | intermediate |
| OB-013 | OB | 事务平均持续时间异常长 | intermediate |
| OB-011 | OB | 死锁日志出现 | surface |

### 因果边

- **B2-RC-04** → **OB-005**: 存储过程内部存在死循环逻辑，导致其执行的SQL语句无法完成，在pg_stat_activity中持续显示为active状态。
- **OB-005** → **OB-012**: 长时间运行的存储过程持有事务和锁，其他并发事务尝试获取相同资源的锁时，会进入等待状态，等待时间最终超过数据库配置的lock_timeout参数。
- **OB-012** → **OB-010**: lock_timeout超时后，数据库会取消等待锁的语句，并抛出错误。但此时死循环存储过程的事务仍在运行并持锁，导致新的并发事务继续进入锁等待状态，形成持续的锁等待现象。
- **OB-010** → **OB-013**: 由于死循环事务永不提交，其事务持续时间无限增长，拉高了整个数据库的事务平均持续时间。同时，被其阻塞的其他事务也无法完成，进一步加剧了这一现象。
- **OB-013** → **OB-011**: 多个被阻塞的事务长时间持有并等待不同的锁资源，当它们之间形成循环等待依赖关系（如A等B，B等C，C等A）时，GaussDB的死锁检测机制被触发，在pg_log中记录死锁信息并回滚其中一个事务。

## 误导假设

### 假设 1: B2-RC-01 — 等待行锁被其他事务阻塞

- 支持该假设的 OB: OB-010, OB-011
- 排除证据: 通过查询dbe_perf.wait_events视图和pg_locks，发现阻塞链的源头事务状态为‘idle in transaction’或‘active’，且其等待事件为空，并非在等待其他行锁。使用`SELECT pg_blocking_pids(pid)`追溯阻塞源头，最终定位到一个执行存储过程的会话，其查询计划简单，但已运行数小时，不符合普通行锁阻塞的特征。

## 诊断过程

### 告警触发 [T+0m]

监控平台连续收到数据库死锁告警。检查主节点pg_log日志，发现频繁出现‘deadlock detected’错误记录，涉及多张业务表。同时，应用侧反馈部分订单更新接口响应时间显著变慢，并偶现锁超时错误。

**观察到的现象**: OB-011

### 排查过程 [T+10m]

DBA登录主库，首先排查锁竞争情况。
1. 检查当前锁等待：`SELECT * FROM dbe_perf.wait_events WHERE wait_event LIKE '%lock%';` 发现大量Lock等待。
2. 查看活跃会话与锁信息：`SELECT pid, state, query, pg_blocking_pids(pid) FROM pg_stat_activity WHERE state NOT IN ('idle') AND pid <> pg_backend_pid();` 结合 `SELECT * FROM pg_locks WHERE granted = false;` 发现一个共同的阻塞源头会话（pid=8848）。
3. 初步假设是某个长事务持锁不释放（B2-RC-01）。检查pid=8848的事务：`SELECT xact_start, state, query FROM pg_stat_activity WHERE pid = 8848;` 发现其状态为‘active’，已运行超过2小时，执行的是一个名为`proc_batch_adjust_inventory`的存储过程。
4. 检查该会话的等待事件和锁持有情况，发现它没有在等待任何锁，但持有多张表的RowExclusiveLock。被它阻塞的其他会话则在等待这些锁。这符合一个“静止”的持锁者特征，暂时支持B2-RC-01的假设。

**观察到的现象**: OB-010, OB-012, OB-005

**执行的命令**:

```sql
SELECT * FROM dbe_perf.wait_events WHERE wait_event LIKE '%lock%';
```

```sql
SELECT pid, state, query, pg_blocking_pids(pid) FROM pg_stat_activity WHERE state NOT IN ('idle') AND pid <> pg_backend_pid();
```

```sql
SELECT * FROM pg_locks WHERE granted = false;
```

```sql
SELECT xact_start, state, query FROM pg_stat_activity WHERE pid = 8848;
```

**关键发现**: 发现一个执行存储过程的会话（pid=8848）长时间active，持有多表锁，是阻塞链源头。大量会话在等待它持有的锁。

**考虑的假设**: B2-RC-01
**排除的假设**: B2-RC-01（等待行锁被其他事务阻塞）被排除，因为阻塞源头会话自身并未等待任何锁，不符合“等待行锁”的定义。它是在主动运行中持锁，需要探究其长时间运行的原因。

### 根因确认 [T+25m]

深入分析长时间运行的存储过程。
1. 获取存储过程定义：`\sf proc_batch_adjust_inventory`。
2. 分析其逻辑，发现其中包含一个循环更新库存的代码块，循环条件依赖于一个游标查询。手动模拟游标查询条件，发现由于数据逻辑问题，该游标返回的结果集在特定业务数据状态下会无限循环。
3. 为了验证，在测试环境构造相同数据并执行该存储过程，观察其CPU使用率和运行时间，确认其进入死循环状态。
4. 同时，在主库上查询事务年龄：`SELECT pid, now() - xact_start AS duration FROM pg_stat_activity WHERE pid = 8848;` 确认事务持续时间异常长。
5. 死锁的发生机制得以还原：死循环事务T1持锁不释放 -> 事务T2等待T1的锁超时（OB-012）后失败，但T1仍在 -> 新事务T3、T4...继续被T1阻塞，并在争夺其他相关资源时形成循环等待，触发死锁检测（OB-011）。

**执行的命令**:

```sql
\sf proc_batch_adjust_inventory
```

```sql
SELECT pid, now() - xact_start AS duration FROM pg_stat_activity WHERE pid = 8848;
```

**确认根因**: B2-RC-04
**证据**: 1. 存储过程源码中存在基于游标的循环，且循环退出条件在特定数据下永不满足。2. 阻塞源头会话（pid=8848）长时间处于‘active’状态，但CPU使用率很低（表明非计算密集型循环，而是在做简单的数据库循环操作），符合“数据库调用层面的死循环”特征。3. 在测试环境复现了无限循环现象。

### 修复措施

1. **紧急处理**：在业务低峰期，使用`SELECT pg_terminate_backend(8848);`终止死循环会话，立即解除锁阻塞。
2. **修复根本**：协同开发人员修复`proc_batch_adjust_inventory`存储过程的逻辑缺陷，增加循环安全计数器或修正游标查询条件，确保循环可正常退出。修复后的存储过程在测试环境充分验证。
3. **预防措施**：在数据库层面，为类似批处理任务设置语句级超时：`SET statement_timeout = '30min';`。并建议在存储过程内部增加超时或最大循环次数判断逻辑。

**修复操作**:

- 使用 pg_terminate_backend 终止阻塞源头会话。
- 修复存储过程逻辑，增加循环退出保障。
- 为批量作业设置 statement_timeout。
