# 隐式类型转换致全表扫描，连锁引发DDL锁等待超时

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `D3-RC-03_EP-QRY_L2` |
| 生成模式 | direct |
| 根因 | D3-RC-03 — 数据类型不匹配 |
| 表象入口 | OB-004 — 查询响应时间异常升高 |
| 入口组 | EP-QRY |
| 复杂度等级 | L2 (score=5) |
| 链路深度 | 3 |
| 涉及 OB 数 | 3 |
| 误导假设数 | 0 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 主备
- 节点数: 2
- 数据库版本: openGauss 5.0.0
- 关键配置:
  - `lock_timeout` = `1min`
  - `statement_timeout` = `10min`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| D3-RC-03 | RC | 数据类型不匹配 | root_cause |
| OB-005 | OB | 语句长时间running无进展 | intermediate |
| OB-012 | OB | 锁等待时间超过lock_timeout | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | surface |

### 因果边

- **D3-RC-03** → **OB-005**: 应用层传入的字符串参数与表字段的数值类型不匹配，导致数据库优化器无法使用索引，转而执行隐式类型转换和全表扫描，查询执行时间显著延长，在pg_stat_activity中表现为长时间running状态。
- **OB-005** → **OB-012**: 长时间运行的全表扫描查询持有表上的AccessShareLock，阻塞了后续需要获取AccessExclusiveLock的DDL操作（如ALTER TABLE），导致DDL操作在等待锁时超时（lock_timeout）。
- **OB-012** → **OB-004**: DDL操作因锁等待超时而失败，应用重试DDL操作，但每次重试都因同样的锁冲突而超时。从应用视角看，整个DDL操作的响应时间（包括多次重试等待）异常升高，最终表现为用户操作超时或失败。

## 诊断过程

### 告警触发 [T+0m]

应用运维报告，一个计划在业务低峰期执行的在线表结构变更（ALTER TABLE ADD COLUMN）操作持续失败，前端提示超时。同时，有用户反馈与该表相关的某个查询页面加载缓慢。

**观察到的现象**: OB-004

### 排查过程 [T+5m]

DBA首先检查主库状态和锁信息。使用gsql连接数据库，查询当前活动会话和锁等待情况。

**观察到的现象**: OB-005, OB-012

**执行的命令**:

```sql
gsql -d postgres -p 26000 -c "SELECT pid, query, state, now() - xact_start AS duration FROM pg_stat_activity WHERE state != 'idle' ORDER BY duration DESC LIMIT 10;"
```

```sql
gsql -d postgres -p 26000 -c "SELECT locktype, relation::regclass, mode, granted, pid, pg_blocking_pids(pid) AS blocked_by FROM pg_locks WHERE relation = 'target_table'::regclass OR pid IN (SELECT pid FROM pg_stat_activity WHERE query LIKE '%ALTER TABLE target_table%');"
```

```sql
gsql -d postgres -p 26000 -c "SELECT * FROM dbe_perf.wait_events WHERE wait_event = 'Lock' AND now() - query_start > interval '30 seconds';"
```

**关键发现**: 发现一个查询（SELECT * FROM target_table WHERE numeric_column = '123abc'）已运行超过15分钟，状态为active。同时，一个ALTER TABLE语句正在等待AccessExclusiveLock，且已等待超过配置的lock_timeout（1分钟），在pg_log中能看到超时错误日志。该ALTER语句被那个长时间运行的SELECT查询阻塞。

**考虑的假设**: B2-RC-01, B3-RC-02
**排除的假设**: B2-RC-01：等待行锁被其他事务阻塞。检查pg_locks未发现该SELECT查询持有或等待行锁（tuple锁）。, B3-RC-02：DDL操作与DML争AccessExclusiveLock。这是表面现象，但需要找到SELECT查询长时间运行的根本原因。

### 根因确认 [T+20m]

进一步分析那个长时间运行的SELECT查询。检查其执行计划和表结构。

**确认根因**: D3-RC-03
**证据**: 1. 查看表结构：`\d target_table` 显示 `numeric_column` 的数据类型为 `integer`。
2. 获取该查询的执行计划：`gsql -d postgres -p 26000 -c "EXPLAIN (ANALYZE, BUFFERS) SELECT * FROM target_table WHERE numeric_column = '123abc';"`。结果显示优化器进行了`Seq Scan`（全表扫描），并在Filter条件中出现了`((numeric_column)::text = '123abc'::text)`，表明发生了隐式的类型转换。
3. 检查索引：`\d+ target_table` 确认 `numeric_column` 上存在一个B-tree索引。但由于WHERE条件中传入的是字符串`'123abc'`，与字段的integer类型不匹配，优化器无法直接使用索引，必须将每一行的`numeric_column`转换为text后再进行比较，导致全表扫描和查询长时间运行。这就是数据类型不匹配（D3-RC-03）的根本原因。

### 修复措施

修复措施分为立即止损和长期预防。

**修复操作**:

- 1. 与开发团队确认后，使用 `SELECT pg_terminate_backend(pid)` 终止那个长时间运行的SELECT查询，释放锁，使等待的ALTER TABLE操作得以立即执行完成。
- 2. 通知应用开发团队修复代码，确保传入 `numeric_column` 的查询参数类型为整数（Integer），而非字符串。
- 3. 建议在应用层或数据库连接池配置中增加SQL审计，对出现隐式类型转换的查询进行告警。
- 4. 考虑对核心查询使用绑定变量，并由DBA审核其数据类型匹配性。
