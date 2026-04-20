# 参数类型隐式转换引发全表扫描与锁等待，导致业务查询大面积超时

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `D3-RC-03_EP-QRY_L3` |
| 生成模式 | direct |
| 根因 | D3-RC-03 — 数据类型不匹配 |
| 表象入口 | OB-004 — 查询响应时间异常升高 |
| 入口组 | EP-QRY |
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
  - `lock_timeout` = `5min`
  - `statement_timeout` = `0`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| D3-RC-03 | RC | 数据类型不匹配 | root_cause |
| OB-005 | OB | 语句长时间running无进展 | intermediate |
| OB-012 | OB | 锁等待时间超过lock_timeout | intermediate |
| OB-010 | OB | 锁等待出现 | intermediate |
| OB-018 | OB | pg_stat_activity显示大量active查询 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | surface |

### 因果边

- **D3-RC-03** → **OB-005**: 应用层传入的字符串参数与表字段的整数类型不匹配，导致优化器无法使用索引，生成全表扫描的执行计划。该查询需要扫描数千万行数据，执行时间从毫秒级变为分钟级，在pg_stat_activity中长时间处于‘active’状态。
- **OB-005** → **OB-012**: 该慢查询长时间运行，持有事务ID和可能的数据页锁。后续其他需要访问相同数据行的DML操作（如UPDATE）因等待该事务释放锁而被阻塞，等待时间超过了数据库配置的lock_timeout（默认5分钟）。
- **OB-012** → **OB-010**: 超过lock_timeout的会话被强制取消，但在其等待期间，pg_stat_activity中会记录这些会话处于‘waiting’状态，锁等待视图（pg_locks）显示大量会话在等待同一个锁。
- **OB-010** → **OB-018**: 锁等待导致大量并发查询（包括被阻塞的DML和后续的查询）无法完成，它们都堆积在pg_stat_activity中，显示为‘active’或‘idle in transaction’状态，活跃会话数远高于正常水平。
- **OB-018** → **OB-004**: 大量活跃查询堆积消耗了数据库连接池和计算资源，导致新的业务查询请求无法及时获取资源执行，整体查询响应时间（P99）从正常的几十毫秒飙升至数秒甚至超时。

## 误导假设

### 假设 1: D3-RC-01 — 

- 支持该假设的 OB: OB-004, OB-018
- 排除证据: DBA使用gsql连接数据库，执行`\du`命令检查应用账号权限，确认其拥有对目标表的SELECT权限。同时，在pg_stat_activity中观察到慢查询语句本身是‘active’状态而非‘idle’，且错误日志（pg_log）中没有出现‘permission denied’类的错误。权限问题通常会导致查询立即失败，而非长时间运行后引发连锁阻塞。

## 诊断过程

### 告警触发 [T+0m]

业务监控系统触发告警，显示核心交易接口的数据库查询P99响应时间从平均50ms突增至5s以上，大量前端请求超时。用户投诉无法完成交易。

**观察到的现象**: OB-004

### 排查过程 [T+5m]

DBA登录主库，首先检查数据库整体状态和活跃会话。

**观察到的现象**: OB-018, OB-010, OB-012

**执行的命令**:

```sql
gsql -d postgres -c "SELECT count(*), state FROM pg_stat_activity WHERE application_name = 'myapp' GROUP BY state;"
```

```sql
gsql -d postgres -c "SELECT datname, pid, usename, application_name, client_addr, state, query, query_start FROM pg_stat_activity WHERE state = 'active' ORDER BY query_start;"
```

```sql
gsql -d postgres -c "SELECT locktype, relation::regclass, mode, granted, pid, query FROM pg_locks l JOIN pg_stat_activity a ON l.pid = a.pid WHERE NOT granted ORDER BY query_start;"
```

**关键发现**: 1. 发现超过30个活跃会话，其中数个核心查询已运行超过10分钟（正常应<1s）。2. 锁视图显示大量UPDATE语句在等待`AccessShareLock`和行锁，被阻塞的会话等待时间已接近5分钟。3. 初步怀疑是锁竞争导致。

**考虑的假设**: D3-RC-01, B2-RC-01
**排除的假设**: D3-RC-01: 检查应用账号权限正常，且慢查询本身在执行，非权限错误。

### 根因确认 [T+25m]

聚焦分析运行时间最长的几个源头查询。使用explain分析其执行计划，并与历史计划对比。

**执行的命令**:

```sql
gsql -d mydb -c "EXPLAIN (ANALYZE, BUFFERS) SELECT * FROM orders WHERE user_id = '10086' AND status = 'PAID';"
```

```sql
gsql -d mydb -c "EXPLAIN (ANALYZE, BUFFERS) SELECT * FROM orders WHERE user_id = 10086 AND status = 'PAID';"
```

```sql
gsql -d mydb -c "\d+ orders"
```

```sql
gsql -d mydb -c "SELECT schemaname, tablename, attname, typname FROM pg_catalog.pg_attribute a JOIN pg_catalog.pg_class c ON a.attrelid = c.oid JOIN pg_catalog.pg_type t ON a.atttypid = t.oid WHERE c.relname = 'orders' AND a.attname = 'user_id';"
```

**确认根因**: D3-RC-03
**证据**: 1. `EXPLAIN`显示，当`user_id`条件为字符串`'10086'`时，执行计划为`Seq Scan`（全表扫描），耗时极长。2. 当`user_id`条件为整数`10086`时，执行计划为`Index Scan`（索引扫描），耗时<10ms。3. 表结构确认`orders.user_id`字段类型为`integer`。4. 与应用开发确认，新上线的代码版本错误地将整数参数以字符串形式传入。数据类型不匹配导致优化器无法使用`user_id`上的B-tree索引，引发全表扫描。该慢查询持有了事务锁，进而阻塞了后续大量更新操作。

### 修复措施

紧急修复应用代码并重启服务，同时kill阻塞源头会话以快速恢复。

**修复操作**:

- 使用`SELECT pg_terminate_backend(pid) FROM pg_stat_activity WHERE query LIKE '%user_id = \'10086\'%' AND state = 'active';`终止问题源头会话。
- 通知开发团队修复代码，确保传入参数类型与数据库字段类型一致。
- 建议开发环境增加SQL审核，对WHERE条件中的类型隐式转换进行告警。
