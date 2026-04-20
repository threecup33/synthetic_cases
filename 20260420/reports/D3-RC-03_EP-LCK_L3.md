# 隐式类型转换引发全表扫描，进而导致锁竞争与死锁

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `D3-RC-03_EP-LCK_L3` |
| 生成模式 | direct |
| 根因 | D3-RC-03 — 数据类型不匹配 |
| 表象入口 | OB-011 — 死锁日志出现 |
| 入口组 | EP-LCK |
| 复杂度等级 | L2 (score=7) |
| 链路深度 | 4 |
| 涉及 OB 数 | 5 |
| 误导假设数 | 1 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 主备
- 节点数: 3
- 数据库版本: openGauss 5.0.0
- 关键配置:
  - `lock_timeout` = `1min`
  - `deadlock_timeout` = `1s`
  - `statement_timeout` = `10min`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| D3-RC-03 | RC | 数据类型不匹配 | root_cause |
| OB-005 | OB | 语句长时间running无进展 | intermediate |
| OB-010 | OB | 锁等待出现 | intermediate |
| OB-012 | OB | 锁等待时间超过lock_timeout | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | intermediate |
| OB-011 | OB | 死锁日志出现 | surface |

### 因果边

- **D3-RC-03** → **OB-005**: 应用层代码错误，将字符串类型数据传入数值类型字段，触发了隐式类型转换。由于表数据量巨大且缺少函数索引，转换过程需要全表扫描并对每一行数据进行类型转换，导致单个UPDATE语句执行极其缓慢，长时间处于running状态。
- **OB-005** → **OB-010**: 该长时间运行的UPDATE事务持有了目标表上大量行的行锁（Row Exclusive Lock）。同时，另一个并发的事务尝试更新同一张表中的某些重叠行，由于需要等待第一个事务释放行锁，从而进入锁等待状态。
- **OB-010** → **OB-012**: 第一个事务因全表扫描转换而长时间运行，锁持有时间远超预期。第二个事务的锁等待时间超过了数据库配置的lock_timeout（例如默认的1分钟），但应用连接池设置了更长的statement_timeout，因此会话并未被终止，而是持续等待。
- **OB-012** → **OB-004**: 大量并发会话因等待同一个或几个长时间运行的事务持有的锁而阻塞。这些被阻塞的会话无法完成其业务逻辑，导致应用端感知的查询响应时间（TP99）异常升高，业务出现卡顿。
- **OB-004** → **OB-011**: 在复杂的业务场景下，多个被阻塞的事务可能以不同的顺序尝试获取多张表上的锁。当锁等待链形成环路时（例如，T1等待T2，T2等待T3，T3又等待T1），GaussDB的死锁检测器（deadlock_timeout后触发）会检测到这一情况，并主动终止其中一个事务以打破死锁，在pg_log中生成死锁报告（deadlock detected）。

## 误导假设

### 假设 1: D3-RC-01 — 权限配置错误

- 支持该假设的 OB: OB-010, OB-011
- 排除证据: DBA首先怀疑是应用账号权限问题导致操作被阻塞。通过gsql连接数据库，查询pg_catalog.pg_roles确认应用账号具有对相关表的UPDATE权限。同时，检查pg_hba.conf确认连接来源IP在白名单内。最关键的是，死锁日志中显示的事务ID均能成功获取锁并进入等待状态，如果是权限错误，事务会在获取锁之前就因权限不足而报错退出，不会形成锁等待链或死锁。因此排除权限问题。

## 诊断过程

### 告警触发 [T+0m]

监控平台触发告警，显示数据库死锁次数在5分钟内激增。同时，应用日志中出现大量‘deadlock detected’错误，导致部分订单更新失败。DBA登录数据库主节点查看pg_log，确认存在近期生成的死锁详细报告。

**观察到的现象**: OB-011

### 排查过程 [T+5m]

DBA首先检查当前锁和等待情况。通过gsql连接数据库，查询dbe_perf.wait_events和pg_catalog.pg_locks视图，发现大量会话在等待`transactionid`和`tuple`锁，且锁定的关系是同一张业务核心表`t_order`。进一步查询pg_catalog.pg_stat_activity，发现有几个会话的`state`为‘active’但持续时间已超过5分钟，查询语句是类似的UPDATE操作。

**观察到的现象**: OB-010, OB-005

**执行的命令**:

```sql
gsql -d postgres -c "SELECT pid, locktype, relation::regclass, mode, granted FROM pg_catalog.pg_locks WHERE relation = 't_order'::regclass AND NOT granted;"
```

```sql
gsql -d postgres -c "SELECT pid, query_start, state, query FROM pg_catalog.pg_stat_activity WHERE query LIKE '%UPDATE t_order%' AND state = 'active' ORDER BY query_start;"
```

```sql
gsql -d postgres -c "SELECT pg_read_file(pg_current_logfile()) WHERE pg_read_file(pg_current_logfile()) LIKE '%deadlock%' LIMIT 1;"
```

**关键发现**: 1. 存在多个会话等待`t_order`表的行锁。2. 有3个UPDATE语句已运行超过300秒。3. 从最新的死锁日志片段看，涉及的事务都在尝试更新`t_order`表。

**考虑的假设**: D3-RC-01, B2-RC-01
**排除的假设**: D3-RC-01 (权限配置错误) - 通过检查角色权限和连接规则排除，具体证据见red_herrings部分。

### 根因确认 [T+15m]

DBA决定分析其中一个长时间运行的UPDATE语句的执行计划。通过pg_catalog.pg_stat_activity获取其完整SQL文本，发现其WHERE子句为`WHERE user_id = '10001'`，而`user_id`字段在表定义中是`INTEGER`类型。这导致了字符串到整型的隐式转换。DBA在测试环境执行`EXPLAIN (VERBOSE, ANALYZE)`，确认该查询没有使用`user_id`上的索引，而是进行了全表扫描（Seq Scan），并在扫描过程中对每一行的`user_id`进行类型转换。正是这个缓慢的全表扫描UPDATE持有了大量锁，成为了锁竞争的源头。

**确认根因**: D3-RC-03
**证据**: 1. 长时间运行的UPDATE语句文本显示：`UPDATE t_order SET status = 'processed' WHERE user_id = '10001';`。2. 表结构确认：`\d+ t_order` 显示`user_id`列为`integer`类型。3. 执行计划确认：在测试库执行该语句的EXPLAIN显示`Seq Scan on t_order`，Filter条件为`((user_id)::text = '10001'::text)`，证明了隐式类型转换的发生和索引失效。

### 修复措施

1. **紧急处理**：使用`SELECT pg_terminate_backend(pid)`终止几个长时间运行的源头UPDATE会话，立即解除锁等待链，恢复业务。2. **根本解决**：联系应用开发团队，修复代码中的数据类型传递错误，确保传入`user_id`字段的值是整数类型而非字符串。3. **预防措施**：建议在数据库层面，对`t_order`表创建函数索引`CREATE INDEX idx_user_id_text ON t_order ((user_id::text));`以容忍此类错误查询（作为临时防护），并考虑开启`transform_null_equals`等参数需评估影响。同时，review应用代码库，查找类似的数据类型不匹配模式。

**修复操作**:

- 终止阻塞源会话
- 修复应用代码数据类型
- 评估创建函数索引的必要性
