# 绑定变量偏斜导致订单状态查询计划突变与性能劣化

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `B1-RC-13_EP-QRY_L2` |
| 生成模式 | direct |
| 根因 | B1-RC-13 — 绑定变量偏斜（bind peeking） |
| 表象入口 | OB-004 — 查询响应时间异常升高 |
| 入口组 | EP-QRY |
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
  - `plan_cache_mode` = `auto`
  - `enable_auto_analyze` = `on`
  - `autovacuum` = `on`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| B1-RC-13 | RC | 绑定变量偏斜（bind peeking） | root_cause |
| OB-003 | OB | 执行计划发生突变 | intermediate |
| OB-001 | OB | 全表扫描（Seq Scan） | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | surface |

### 因果边

- **B1-RC-13** → **OB-003**: 应用使用绑定变量（如 `WHERE status = $1`）查询。首次执行时传入了一个高选择性的值（如 `status='ACTIVE'`，仅占1%数据），优化器基于此值生成并缓存了使用索引扫描的高效计划。后续查询传入低选择性值（如 `status='INACTIVE'`，占99%数据），但由于计划已缓存，仍沿用之前的索引扫描计划，导致执行计划与当前实际数据分布不匹配，发生突变。
- **OB-003** → **OB-001**: 当绑定变量偏斜导致优化器为低选择性查询错误地选择了索引扫描计划时，由于需要访问表中绝大部分数据，索引扫描的回表成本变得极高。在某些情况下，优化器在计划执行时，或者由于索引扫描效率过低，实际执行可能退化为对基表的顺序扫描（Seq Scan），或者计划本身就错误地选择了全表扫描来匹配低选择性的谓词。
- **OB-001** → **OB-004**: 对一个大表进行全表扫描需要读取大量数据页，产生极高的磁盘I/O和CPU消耗。相比于高效的索引扫描，全表扫描的处理时间呈数量级增长，导致最终用户感知的查询响应时间异常升高。

## 诊断过程

### 告警触发 [T+0m]

DBA收到应用团队告警，核心业务中查询特定用户历史订单的接口响应时间从平时的毫秒级突增至数十秒，部分请求触发应用超时，用户投诉激增。通过监控系统查看数据库慢查询日志，发现大量针对 `orders` 表的查询执行时间异常。

**观察到的现象**: OB-004

### 排查过程 [T+10m]

DBA登录主库，使用 gsql 连接数据库。首先检查当前活跃会话和慢查询。发现大量会话在执行同一条SQL模板，状态为 active，且已运行较长时间。

**观察到的现象**: OB-005, OB-003

**执行的命令**:

```sql
gsql -d postgres -p 5432 -c "SELECT pid, query_start, now()-query_start AS duration, query FROM dbe_perf.session WHERE state='active' AND query LIKE '%orders%status%' ORDER BY duration DESC LIMIT 10;"
```

```sql
gsql -d postgres -p 5432 -c "SELECT schemaname, relname, last_autoanalyze, last_autovacuum FROM pg_stat_all_tables WHERE relname = 'orders';"
```

```sql
gsql -d postgres -p 5432 -c "EXPLAIN (ANALYZE, BUFFERS) SELECT * FROM orders WHERE user_id = 1001 AND status = 'INACTIVE';"
```

**关键发现**: 1. 发现多个会话执行 `SELECT * FROM orders WHERE user_id=$1 AND status=$2`，参数不同，但执行时间都很长。2. `orders` 表最近有自动分析记录，统计信息应较新。3. 对其中一个慢查询参数（`status='INACTIVE'`）执行 EXPLAIN ANALYZE，发现其执行计划对 `(user_id, status)` 组合索引进行了索引扫描，但返回行数极大（数十万），计划评估的行数与实际行数偏差不大，但执行时间很长。进一步观察发现，该计划对 `orders` 表进行了大量的堆访问（heap fetches）。

**考虑的假设**: B1-RC-01, B1-RC-06, B1-RC-11
**排除的假设**: B, 1, -, R, C, -, 0, 1, （, 缺, 少, 索, 引, ）, ：, 表, 上, 存, 在,  , (, u, s, e, r, _, i, d, ,,  , s, t, a, t, u, s, ),  , 索, 引, 。, B, 1, -, R, C, -, 0, 6, （, a, u, t, o, v, a, c, u, u, m, 问, 题, ）, ：, 表, 上, 有, 近, 期, a, u, t, o, v, a, c, u, u, m, 记, 录, ，, 死, 元, 组, 比, 例, 正, 常, 。, B, 1, -, R, C, -, 1, 1, （, 统, 计, 信, 息, 偏, 差, ）, ：, E, X, P, L, A, I, N, 显, 示, 计, 划, 评, 估, 行, 数, 与, 实, 际, 行, 数, 接, 近, ，, 统, 计, 信, 息, 准, 确, 。

### 根因确认 [T+25m]

DBA怀疑是执行计划缓存问题。检查该查询模板的缓存计划，并对比不同参数值下的计划。通过查询计划缓存和强制解析新计划进行验证。

**执行的命令**:

```sql
gsql -d postgres -p 5432 -c "SELECT query, plan FROM dbe_perf.statement_history WHERE query LIKE '%orders%status%' ORDER BY start_time DESC LIMIT 2;"
```

```sql
gsql -d postgres -p 5432 -c "PREPARE test_plan AS SELECT * FROM orders WHERE user_id=\$1 AND status=\$2;"
```

```sql
gsql -d postgres -p 5432 -c "EXECUTE test_plan(1001, 'ACTIVE');"
```

```sql
gsql -d postgres -p 5432 -c "EXPLAIN EXECUTE test_plan(1001, 'ACTIVE');"
```

```sql
gsql -d postgres -p 5432 -c "EXPLAIN EXECUTE test_plan(1001, 'INACTIVE');"
```

```sql
gsql -d postgres -p 5432 -c "DEALLOCATE test_plan;"
```

```sql
gsql -d postgres -p 5432 -c "SELECT count(*), status FROM orders WHERE user_id=1001 GROUP BY status;"
```

**确认根因**: B1-RC-13
**证据**: 1. 查询 `statement_history` 发现同一SQL模板存在两个不同计划。2. 手动准备语句后，先执行 `EXECUTE ...('ACTIVE')`，该值选择性高（仅少量记录），生成的计划使用索引高效扫描。3. 随后对同一准备语句执行 `EXPLAIN EXECUTE ...('INACTIVE')`，发现其仍沿用为'ACTIVE'生成的索引扫描计划，而'INACTIVE'值占该用户订单的99%。4. 数据分布确认：`user_id=1001`的用户，`status='ACTIVE'`的记录只有10条，而`status='INACTIVE'`的记录有近10万条。绑定变量首次绑定（peek）到高选择性的'ACTIVE'值，导致为低选择性的'INACTIVE'查询缓存并固化了不合适的索引扫描计划，实际执行时因回表量巨大，效率低下，表现为全表扫描的代价。

### 修复措施

解决绑定变量偏斜导致的计划缓存问题。

**修复操作**:

- 短期：在应用侧对 `status='INACTIVE'` 的查询使用Hint强制使用全表扫描或修改SQL文本（如添加注释）使其成为不同的SQL语句，绕过原有缓存计划。例如：`SELECT /*+ SeqScan(orders) */ * FROM orders WHERE user_id=$1 AND status=$2`。
- 长期：评估并调整数据库参数 `plan_cache_mode`。对于数据分布极不均匀的列，考虑设置为 `force_generic_plan` 或 `force_custom_plan`，以平衡计划稳定性和性能。在本案例中，由于`status`列值分布固定且差异大，建议对相关业务模块的查询使用 `force_custom_plan` 或使用连接级参数设置。
- 清理当前错误的缓存计划：重启应用连接池或执行 `gsql -c 'DISCARD PLANS;'`（在业务低峰期）以清空所有会话的计划缓存。
