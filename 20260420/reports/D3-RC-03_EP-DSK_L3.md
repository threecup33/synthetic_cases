# 隐式类型转换引发长事务锁阻塞，间接导致磁盘空间告警

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `D3-RC-03_EP-DSK_L3` |
| 生成模式 | direct |
| 根因 | D3-RC-03 — 数据类型不匹配 |
| 表象入口 | OB-024 — 磁盘使用率超过阈值 |
| 入口组 | EP-DSK |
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
  - `lock_timeout` = `1min`
  - `autovacuum` = `on`
  - `shared_buffers` = `8GB`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| D3-RC-03 | RC | 数据类型不匹配 | root_cause |
| OB-004 | OB | 查询响应时间异常升高 | intermediate |
| OB-005 | OB | 语句长时间running无进展 | intermediate |
| OB-012 | OB | 锁等待时间超过lock_timeout | intermediate |
| OB-027 | OB | pg_database_size突增 | intermediate |
| OB-024 | OB | 磁盘使用率超过阈值 | surface |

### 因果边

- **D3-RC-03** → **OB-004**: 应用层批量更新语句因数据类型不匹配（如将字符串隐式转换为数值）导致大量行级转换失败，触发逐行错误处理，查询执行效率极低，整体响应时间飙升。
- **OB-004** → **OB-005**: 由于查询响应时间异常升高，单个事务执行时间远超预期，在pg_stat_activity中表现为长时间处于‘active’状态且无进展。
- **OB-005** → **OB-012**: 长时间运行的更新事务持有目标表的行锁，阻塞了后续依赖该表的其他DML操作（如autovacuum对死元组的清理），导致被阻塞会话的锁等待时间超过lock_timeout设置。
- **OB-012** → **OB-027**: 被阻塞的autovacuum进程无法清理死元组，导致表膨胀，数据库物理文件（数据文件）持续增长，反映为pg_database_size函数返回的数据库总大小突增。
- **OB-027** → **OB-024**: 数据库物理文件的异常增长直接消耗了数据目录所在分区的磁盘空间，导致磁盘使用率超过预设的告警阈值（如85%）。

## 误导假设

### 假设 1: D3-RC-01 — 权限配置错误

- 支持该假设的 OB: OB-005, OB-012
- 排除证据: DBA使用gsql连接数据库执行`\du`和`SELECT * FROM pg_roles WHERE rolname = 'app_user';`检查应用账号权限，确认其拥有对目标表的INSERT、UPDATE、DELETE权限。同时，检查pg_hba.conf确认客户端IP连接策略正确。权限配置无误，排除了此假设。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发告警，显示数据库主节点（Primary）数据盘使用率达到92%，超过85%的阈值。告警信息包含分区挂载点和当前使用量。

**观察到的现象**: OB-024

### 排查过程 [T+5m]

DBA登录主节点，首先确认磁盘使用情况，并定位增长最快的目录。随后检查数据库总体大小和表级空间使用。

**观察到的现象**: OB-027

**执行的命令**:

```sql
df -h /gaussdb/data
```

```sql
du -sh /gaussdb/data/pg_log/ /gaussdb/data/pg_xlog/ /gaussdb/data/base/
```

```sql
gsql -d postgres -c "SELECT pg_database_size('my_app_db');"
```

```sql
gsql -d my_app_db -c "SELECT schemaname, tablename, pg_total_relation_size(schemaname||'.'||tablename) as size FROM pg_tables WHERE schemaname NOT IN ('pg_catalog', 'information_schema') ORDER BY size DESC LIMIT 5;"
```

**关键发现**: 数据目录`/gaussdb/data/base`占用空间最大且增长迅速。`pg_database_size`显示应用数据库`my_app_db`大小在过去2小时内增长了约30GB。空间占用最大的是一张业务核心表`t_order_detail`。

**考虑的假设**: D3-RC-01, B1-RC-03, C3-RC-03
**排除的假设**: B1-RC-03 (autovacuum配置不当)：检查`pg_stat_all_tables`发现`t_order_detail`表的`n_dead_tup`很高但`last_autovacuum`是很久之前，初步怀疑autovacuum未工作。但进一步检查`pg_stat_activity`发现autovacuum worker进程状态为‘active’，并非未启动。

### 排查过程 [T+25m]

DBA深入检查当前活动会话，发现长事务和锁等待。尝试分析可能阻塞autovacuum的源头。

**观察到的现象**: OB-005, OB-012

**执行的命令**:

```sql
gsql -d my_app_db -c "SELECT pid, usename, application_name, state, query, now() - xact_start as duration FROM pg_stat_activity WHERE state = 'active' AND query NOT LIKE '%pg_stat_activity%' ORDER BY duration DESC;"
```

```sql
gsql -d my_app_db -c "SELECT blocked_locks.pid AS blocked_pid, blocked_activity.query AS blocked_query, blocking_locks.pid AS blocking_pid, blocking_activity.query AS blocking_query, now() - blocking_activity.xact_start AS blocking_duration FROM pg_catalog.pg_locks blocked_locks JOIN pg_catalog.pg_stat_activity blocked_activity ON blocked_activity.pid = blocked_locks.pid JOIN pg_catalog.pg_locks blocking_locks ON blocking_locks.locktype = blocked_locks.locktype AND blocking_locks.DATABASE IS NOT DISTINCT FROM blocked_locks.DATABASE AND blocking_locks.relation IS NOT DISTINCT FROM blocked_locks.relation AND blocking_locks.page IS NOT DISTINCT FROM blocked_locks.page AND blocking_locks.tuple IS NOT DISTINCT FROM blocked_locks.tuple AND blocking_locks.virtualxid IS NOT DISTINCT FROM blocked_locks.virtualxid AND blocking_locks.transactionid IS NOT DISTINCT FROM blocked_locks.transactionid AND blocking_locks.classid IS NOT DISTINCT FROM blocked_locks.classid AND blocking_locks.objid IS NOT DISTINCT FROM blocked_locks.objid AND blocking_locks.objsubid IS NOT DISTINCT FROM blocked_locks.objsubid AND blocking_locks.pid != blocked_locks.pid JOIN pg_catalog.pg_stat_activity blocking_activity ON blocking_activity.pid = blocking_locks.pid WHERE NOT blocked_locks.granted;"
```

**关键发现**: 发现一个来自应用`app_server`的UPDATE会话（pid 8876）已运行超过50分钟，其查询为批量更新`t_order_detail`表。一个autovacuum worker进程（pid 9921）正在等待该UPDATE会话持有的锁。UPDATE会话状态为‘active’但无进度。

**考虑的假设**: D3-RC-01
**排除的假设**: D3-RC-01 (权限配置错误)：检查应用账号权限和连接规则，均正常，排除权限问题。

### 根因确认 [T+40m]

DBA分析长UPDATE语句的执行细节，并检查数据库日志（pg_log）寻找线索。

**执行的命令**:

```sql
gsql -d my_app_db -c "SELECT query FROM pg_stat_activity WHERE pid = 8876;"
```

```sql
tail -100 /gaussdb/data/pg_log/postgresql-$(date +%Y-%m-%d).log | grep -A5 -B5 "8876"
```

```sql
gsql -d my_app_db -c "EXPLAIN (VERBOSE, ANALYZE, BUFFERS) <将上面查到的UPDATE语句原样放入，但加上LIMIT 1000以安全执行>"
```

**确认根因**: D3-RC-03
**证据**: UPDATE语句为`UPDATE t_order_detail SET amount = amount + '100' WHERE status = 'pending';`。日志中频繁出现`WARNING:  invalid input syntax for type numeric: ""`的警告，但事务未回滚。EXPLAIN显示计划中有大量`Filter: ((status)::text = 'pending'::text)`和隐式的`((amount + '100'::text))`转换。调查发现，`amount`字段为numeric类型，而`'100'`是字符串。虽然openGauss支持隐式转换，但表中存在大量`amount`字段为`''`（空字符串）的历史脏数据，导致每次转换尝试都失败并记录警告，使得更新操作极其缓慢。这个慢查询变成长事务，阻塞了autovacuum，最终引发表膨胀和磁盘空间告警。

### 修复措施

采取紧急措施清理脏数据并修复应用逻辑，随后手动回收空间。

**修复操作**:

- 1. 在业务低峰期，通过`gsql`在单独事务中执行`UPDATE t_order_detail SET amount = 0 WHERE amount = '';` 清理脏数据。
- 2. 与应用开发团队沟通，修复应用代码，确保传递给`amount`字段的增量值为数值类型（如100），而非字符串`'100'`。
- 3. 在清理脏数据后，对`t_order_detail`表执行`VACUUM FULL`以回收膨胀的磁盘空间（需申请维护窗口）。
- 4. 建议对`amount`字段添加CHECK约束防止未来插入非数值数据。
