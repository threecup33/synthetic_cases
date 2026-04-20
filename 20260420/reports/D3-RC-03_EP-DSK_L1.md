# 批量插入数据类型错误导致表膨胀与磁盘空间告警

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `D3-RC-03_EP-DSK_L1` |
| 生成模式 | direct |
| 根因 | D3-RC-03 — 数据类型不匹配 |
| 表象入口 | OB-024 — 磁盘使用率超过阈值 |
| 入口组 | EP-DSK |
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
  - `autovacuum` = `on`
  - `autovacuum_vacuum_scale_factor` = `0.2`
  - `autovacuum_vacuum_cost_delay` = `20ms`
  - `maintenance_work_mem` = `64MB`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| D3-RC-03 | RC | 数据类型不匹配 | root_cause |
| OB-027 | OB | pg_database_size突增 | intermediate |
| OB-024 | OB | 磁盘使用率超过阈值 | surface |

### 因果边

- **D3-RC-03** → **OB-027**: 应用程序在批量插入数据时，由于数据类型不匹配（如将字符串插入整数列），导致大量插入操作失败并回滚。每次回滚都会在表中产生大量死元组，但autovacuum进程因配置不当未能及时清理，导致表空间持续膨胀，pg_database_size监控值快速上升。
- **OB-027** → **OB-024**: 由于表空间持续膨胀，数据文件（.dat）占用的磁盘空间不断增长，最终导致数据库所在分区的磁盘使用率超过告警阈值（如90%）。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发磁盘使用率告警，显示数据库主节点（Primary）的 `/data` 分区使用率已达到 92%，超过 90% 的告警阈值。

**观察到的现象**: OB-024

### 排查过程 [T+10m]

DBA 登录主节点，首先检查数据库整体大小和增长最快的对象。

**观察到的现象**: OB-027, OB-007

**执行的命令**:

```sql
gsql -d postgres -c "SELECT datname, pg_database_size(datname) FROM pg_database ORDER BY 2 DESC;"
```

```sql
gsql -d myappdb -c "SELECT schemaname, tablename, pg_relation_size(schemaname||'.'||tablename) as size FROM dbe_perf.tables WHERE schemaname NOT IN ('pg_catalog', 'dbe_perf') ORDER BY size DESC LIMIT 5;"
```

```sql
gsql -d myappdb -c "SELECT schemaname, relname, n_dead_tup, n_live_tup, last_autovacuum FROM dbe_perf.stat_all_tables WHERE schemaname='public' AND relname='order_log' ORDER BY n_dead_tup DESC;"
```

```sql
gsql -d myappdb -c "SELECT pid, query_start, state, query FROM dbe_perf.session_history WHERE query LIKE '%INSERT INTO order_log%' AND state='idle in transaction' ORDER BY query_start DESC LIMIT 5;"
```

**关键发现**: 1. 数据库 `myappdb` 大小在过去2小时内增长了约 50GB，远超正常业务增量。2. 表 `public.order_log` 是最大的表，且其 `n_dead_tup`（死元组数）高达 1.2 亿，而 `n_live_tup`（活元组数）仅为 8000 万，`last_autovacuum` 时间为2天前。3. 会话历史中未发现长时间运行的 `INSERT` 事务。

**考虑的假设**: C3-RC-03, B1-RC-03
**排除的假设**: C3-RC-03 (表/索引膨胀致空间持续增长) 和 B1-RC-03 (autovacuum被禁用或配置不当) 是相关现象，但需要找到导致死元组激增的源头。

### 根因确认 [T+30m]

进一步检查应用日志和数据库错误日志，寻找导致大量回滚的操作。

**确认根因**: D3-RC-03
**证据**: 1. 检查数据库日志 `pg_log/postgresql-*.log`，发现大量错误：`ERROR: invalid input syntax for type integer: "ABC123"`。2. 错误日志的时间戳与磁盘空间开始快速增长的时间点吻合。3. 与应用团队确认，其新上线的批量数据导入程序，在向 `order_log` 表的 `user_id`（integer类型）字段插入数据时，错误地将部分包含字母的字符串数据传入，导致每次批量插入（约10万条）中，只要有1条数据格式错误，整个事务就会回滚，产生10万条死元组。由于 `autovacuum_vacuum_scale_factor=0.2`，需要死元组占比达到20%才触发清理，而短时间内大量回滚产生的死元组比例迅速超过阈值，但autovacuum清理速度跟不上产生速度，导致死元组堆积和表空间膨胀。

### 修复措施

修复措施包括立即清理空间、修正应用逻辑和优化autovacuum配置。

**修复操作**:

- 1. 在业务低峰期，对 `order_log` 表执行手动VACUUM FULL以立即回收空间：`gsql -d myappdb -c "VACUUM FULL VERBOSE public.order_log;"`。
- 2. 紧急联系应用团队修复数据导入程序，在应用层或使用存储过程进行严格的数据类型校验和转换。
- 3. 临时调低 `order_log` 表的autovacuum阈值，加速清理：`gsql -d myappdb -c "ALTER TABLE public.order_log SET (autovacuum_vacuum_scale_factor = 0.05);"`。
- 4. 增加对关键业务表的死元组监控告警。
