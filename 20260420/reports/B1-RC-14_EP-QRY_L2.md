# 数据库升级后关键查询性能退化

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `B1-RC-14_EP-QRY_L2` |
| 生成模式 | direct |
| 根因 | B1-RC-14 — 优化器跨版本行为变更 |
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
- 数据库版本: openGauss 5.1.0
- 关键配置:
  - `enable_autoanalyze` = `on`
  - `autovacuum` = `on`
  - `work_mem` = `64MB`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| B1-RC-14 | RC | 优化器跨版本行为变更 | root_cause |
| OB-003 | OB | 执行计划发生突变 | intermediate |
| OB-001 | OB | 全表扫描（Seq Scan） | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | surface |

### 因果边

- **B1-RC-14** → **OB-003**: 数据库版本从 openGauss 5.0.0 升级到 5.1.0 后，优化器对于包含多个 OR 条件的查询的成本估算模型发生变更，导致对特定数据分布的查询选择了不同的执行计划。
- **OB-003** → **OB-001**: 新的执行计划错误地认为使用索引扫描的成本高于全表扫描，因此放弃了原本有效的复合索引，改为对主表进行全表扫描。
- **OB-001** → **OB-004**: 全表扫描需要读取大量数据页，导致 I/O 和 CPU 消耗急剧增加，查询执行时间从毫秒级增长到秒级，应用端出现超时。

## 诊断过程

### 告警触发 [T+0m]

应用监控系统告警，显示核心交易页面的查询接口平均响应时间从 50ms 飙升至 5s，大量用户请求超时。DBA 收到应用团队投诉。

**观察到的现象**: OB-004

### 排查过程 [T+10m]

DBA 登录主库，使用 gsql 连接到数据库，首先检查当前活跃会话和慢查询。

**观察到的现象**: OB-004

**执行的命令**:

```sql
gsql -d postgres -p 5432 -c "SELECT pid, query_start, state, query FROM dbe_perf.session WHERE state='active' AND query NOT LIKE '%dbe_perf%' ORDER BY query_start;"
```

```sql
gsql -d postgres -p 5432 -c "SELECT query, calls, total_time, mean_time FROM dbe_perf.statement_history WHERE dbname='prod_db' AND mean_time > 1000 ORDER BY mean_time DESC LIMIT 5;"
```

**关键发现**: 发现一个高频执行的 SELECT 语句平均执行时间异常高。该语句用于根据多个条件筛选用户订单。

**考虑的假设**: B1-RC-01, B1-RC-02, B1-RC-06
**排除的假设**: B1-RC-01：检查表结构，确认查询条件涉及的字段上存在复合索引。, B1-RC-02：检查 pg_stat_user_tables，目标表的 last_analyze 和 last_autoanalyze 时间均为近期，统计信息新鲜。, B1-RC-06：检查 pg_stat_user_tables，表的 n_dead_tup 比例正常，未触发 autovacuum 阈值。

### 排查过程 [T+25m]

DBA 对问题查询进行 EXPLAIN 分析，并与历史执行计划（通过 gs_wlm_session_history 或运维记录）进行对比。

**观察到的现象**: OB-003, OB-001

**执行的命令**:

```sql
gsql -d prod_db -p 5432 -c "EXPLAIN (ANALYZE, BUFFERS) SELECT * FROM orders WHERE (status = 'PENDING' AND user_id = 1001) OR (status = 'SHIPPED' AND warehouse_id = 5);"
```

```sql
gsql -d prod_db -p 5432 -c "SELECT query_plan FROM dbe_perf.statement_history WHERE queryid = '问题查询的queryid' AND start_time < '升级时间' ORDER BY start_time DESC LIMIT 1;"
```

**关键发现**: 当前执行计划显示为对 `orders` 表的 Seq Scan（全表扫描）。而升级前的历史执行计划显示使用了 `idx_order_status_user_warehouse` 复合索引进行 Bitmap Index Scan。确认执行计划发生了根本性变化。

**考虑的假设**: B1-RC-12, B1-RC-14
**排除的假设**: B1-RC-12：检查确认该 SQL 未使用任何优化器 Hint 或 Plan Guide。

### 根因确认 [T+40m]

DBA 回顾近期变更记录，发现数据库在一天前从 openGauss 5.0.0 滚动升级到了 5.1.0。查阅 5.1.0 的 release notes，发现优化器部分有关于“改进多条件 OR 查询的成本估算”的说明。结合执行计划突变的现象，确认根因。

**确认根因**: B1-RC-14
**证据**: 1. 问题时间线与数据库版本升级时间完全吻合。2. 问题查询恰好是包含多个 OR 条件的复杂查询。3. 升级前后同一查询的执行计划发生突变，从索引扫描退化为全表扫描。4. 新版本 release notes 证实了优化器相关变更。

### 修复措施

临时使用优化器 Hint 强制指定索引，并评估长期方案。

**修复操作**:

- 在应用 SQL 中添加 Hint：`/*+ indexscan(orders idx_order_status_user_warehouse) */` 以强制使用原索引。
- 验证添加 Hint 后，查询性能恢复至升级前水平。
- 向开发团队同步信息，评估是否需要优化查询写法或调整索引设计以适应新版本的优化器行为。
- 将案例归档，作为未来版本升级前性能回归测试的重点场景。
