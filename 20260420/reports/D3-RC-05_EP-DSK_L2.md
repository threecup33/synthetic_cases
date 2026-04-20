# 因statement_timeout未设限导致误操作语句耗尽磁盘空间

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `D3-RC-05_EP-DSK_L2` |
| 生成模式 | direct |
| 根因 | D3-RC-05 — 资源限制触发（statement_timeout/memory limit） |
| 表象入口 | OB-024 — 磁盘使用率超过阈值 |
| 入口组 | EP-DSK |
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
  - `statement_timeout` = `0`
  - `autovacuum` = `on`
  - `shared_buffers` = `32GB`
  - `work_mem` = `64MB`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| D3-RC-05 | RC | 资源限制触发（statement_timeout/memory limit） | root_cause |
| OB-005 | OB | 语句长时间running无进展 | intermediate |
| OB-027 | OB | pg_database_size突增 | intermediate |
| OB-024 | OB | 磁盘使用率超过阈值 | surface |

### 因果边

- **D3-RC-05** → **OB-005**: 由于statement_timeout参数被设置为0（无限制），一个执行计划错误的批量UPDATE语句（缺少WHERE条件）开始执行，导致全表更新。该语句因需要修改海量数据而长时间运行，无法自动终止。
- **OB-005** → **OB-027**: 长时间运行的UPDATE语句持续生成大量新元组（新版本行），同时产生大量死元组。由于事务未提交，这些死元组无法被清理，导致表文件物理大小（pg_database_size）在短时间内急剧增长。
- **OB-027** → **OB-024**: 数据库数据目录（pgdata）所在的磁盘分区，因表文件（数据文件）的异常快速膨胀，可用空间迅速耗尽，触发磁盘使用率超过预设的90%告警阈值。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发告警，显示数据库主节点（Primary）所在服务器的 /data 分区磁盘使用率达到 92%，超过 90% 的告警阈值。

**观察到的现象**: OB-024

### 排查过程 [T+5m]

DBA登录服务器，确认磁盘使用情况，并定位到是数据库数据目录占用空间异常增长。随后连接数据库，检查数据库总体大小和活跃会话。

**观察到的现象**: OB-027, OB-005

**执行的命令**:

```sql
df -h /data
```

```sql
du -sh /data/pgdata/base/* | sort -rh | head -10
```

```sql
gsql -p 26000 -d postgres -c "SELECT pg_database.datname, pg_size_pretty(pg_database_size(pg_database.datname)) AS size FROM pg_database ORDER BY pg_database_size(pg_database.datname) DESC;"
```

```sql
gsql -p 26000 -d postgres -c "SELECT pid, query_start, state, query, application_name FROM dbe_perf.session WHERE state = 'active' ORDER BY query_start;"
```

```sql
gsql -p 26000 -d postgres -c "SELECT schemaname, relname, n_live_tup, n_dead_tup, last_autovacuum FROM pg_stat_user_tables WHERE n_dead_tup > 100000 ORDER BY n_dead_tup DESC LIMIT 5;"
```

**关键发现**: 1. /data/pgdata/base/16384 目录（业务数据库）大小在过去一小时内增长了约 200GB。2. 数据库总大小显示业务库异常增大。3. 发现一个已运行超过50分钟的活跃UPDATE会话，其SQL文本为 `UPDATE large_table SET status = 'processed';`，该表有数亿行数据，且没有WHERE条件。4. 该large_table的n_dead_tup已超过5000万，但last_autovacuum为空，因为更新事务未提交，autovacuum无法清理死元组。

**考虑的假设**: C3-RC-03, B1-RC-06
**排除的假设**: C3-RC-03: 表/索引膨胀致空间持续增长。排除原因：空间增长是近一小时内发生的，而非长期缓慢膨胀，且n_dead_tup激增与一个明确的长时间运行UPDATE语句直接相关。, B1-RC-06: autovacuum清理速率追不上写入产生死元组速率。排除原因：当前问题是单个事务产生巨量死元组且未提交，autovacuum进程因无法获得锁而根本未启动，而非速率问题。

### 根因确认 [T+30m]

DBA检查数据库参数配置，并分析该问题语句为何能长时间运行而不被终止。

**确认根因**: D3-RC-05
**证据**: 执行 `gsql -p 26000 -d postgres -c 'SHOW statement_timeout;'`，结果显示 `statement_timeout` 参数值为 `0`，表示语句执行没有时间限制。结合调查阶段发现的、缺少WHERE条件的误操作UPDATE语句，确认根因为：资源限制（statement_timeout）未被设置，导致一个本应被及时终止的误操作语句长时间运行，持续产生死元组并占用磁盘空间。

### 修复措施

首先终止问题会话以阻止空间进一步增长，然后清理死元组回收空间，最后修正配置防止类似问题。

**修复操作**:

- 1. 使用 `SELECT pg_terminate_backend(pid);` 终止长时间运行的UPDATE会话。
- 2. 在业务低峰期，对 `large_table` 执行 `VACUUM FULL` 以回收物理空间。
- 3. 修改数据库参数，设置合理的 `statement_timeout`（例如 `10min`）：`gs_guc reload -Z datanode -N all -I all -c "statement_timeout=600000"`。
- 4. 建议开发规范中增加对无WHERE条件的UPDATE/DELETE语句的审核要求，并在测试环境设置更短的statement_timeout。
