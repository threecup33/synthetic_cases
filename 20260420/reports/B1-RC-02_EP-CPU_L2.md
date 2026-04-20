# 因autoanalyze配置不当导致统计信息滞后，引发全表扫描致CPU持续高负载

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `B1-RC-02_EP-CPU_L2` |
| 生成模式 | direct |
| 根因 | B1-RC-02 — autoanalyze被禁用或阈值过高致analyze长期未执行 |
| 表象入口 | OB-016 — CPU使用率持续超过90% |
| 入口组 | EP-CPU |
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
  - `autovacuum` = `on`
  - `autovacuum_analyze_threshold` = `100000`
  - `autovacuum_analyze_scale_factor` = `0.5`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| B1-RC-02 | RC | autoanalyze被禁用或阈值过高致analyze长期未执行 | root_cause |
| OB-006 | OB | 统计信息严重滞后 | intermediate |
| OB-003 | OB | 执行计划发生突变 | intermediate |
| OB-016 | OB | CPU使用率持续超过90% | surface |

### 因果边

- **B1-RC-02** → **OB-006**: autoanalyze被禁用或触发阈值（autovacuum_analyze_threshold/scale_factor）设置过高，导致表数据发生大量变更后，统计信息收集任务未能及时触发，使得pg_stat_all_tables中的last_analyze时间戳远早于当前时间，统计信息严重过时。
- **OB-006** → **OB-003**: 优化器基于过时、不准确的统计信息（如行数、数据分布）进行代价估算，导致为原本应走索引范围扫描的查询生成了错误的执行计划，选择了全表扫描（Seq Scan）或低效的索引扫描。
- **OB-003** → **OB-016**: 大量查询的执行计划从高效的索引扫描退化为全表扫描，需要读取和处理的数据量剧增，导致每个查询的CPU消耗大幅增加。在高并发场景下，大量此类低效查询并发执行，迅速将数据库主节点的CPU使用率推高至90%以上并持续。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发CPU使用率告警，显示数据库主节点CPU使用率持续超过95%，持续15分钟。同时，业务侧反馈核心交易查询响应时间变慢。

**观察到的现象**: OB-016

### 排查过程 [T+10m]

登录主节点，首先使用gsql连接数据库，检查当前活跃会话和资源消耗。

**观察到的现象**: OB-018, OB-004

**执行的命令**:

```sql
gsql -d postgres -p 5432 -c "SELECT pid, query, state, wait_event_type, wait_event FROM dbe_perf.session WHERE state='active' ORDER BY query_start LIMIT 20;"
```

```sql
gsql -d postgres -p 5432 -c "SELECT datname, pid, usename, application_name, client_addr, query_start, query FROM pg_stat_activity WHERE state='active' AND query NOT LIKE '%pg_stat_activity%' ORDER BY query_start;"
```

```sql
top -c -p `head -1 /proc/`pidof gaussdb`/task/ | awk '{print $2}'`
```

**关键发现**: 发现大量活跃查询状态为‘active’，且执行时间较长。top命令显示gaussdb进程CPU占用率极高。进一步检查这些慢查询的执行计划，发现多个核心交易表上的查询都使用了全表扫描（Seq Scan），而表上存在相关索引。

**考虑的假设**: C1-RC-01, B1-RC-01
**排除的假设**: C1-RC-01：虽然现象是CPU高，但根因是大量全表扫描导致，而非单纯的并发扫描负载。B1-RC-01：表上已存在相关索引，排除索引缺失。

### 根因确认 [T+30m]

怀疑是统计信息问题导致优化器选错计划。检查相关表的统计信息最后收集时间。

**确认根因**: B1-RC-02
**证据**: 执行命令：`gsql -d postgres -p 5432 -c "SELECT schemaname, relname, last_analyze, n_tup_ins, n_tup_upd, n_tup_del FROM pg_stat_all_tables WHERE schemaname NOT IN ('pg_catalog', 'information_schema') AND relname IN ('order_tbl', 'trans_log');"`。发现核心表`order_tbl`的`last_analyze`是7天前，而`n_tup_ins`和`n_tup_upd`自上次analyze后已累计超过80万行。检查autoanalyze配置：`gsql -d postgres -p 5432 -c "SHOW autovacuum_analyze_threshold; SHOW autovacuum_analyze_scale_factor;"`。结果显示`autovacuum_analyze_threshold=100000`，`autovacuum_analyze_scale_factor=0.5`。对于`order_tbl`（总行数约200万），触发analyze的变更行数阈值需要达到 100000 + 2000000 * 0.5 = 110万行。过去7天的80万变更未达到此阈值，因此autoanalyze未触发，统计信息严重滞后，导致优化器误判。

### 修复措施

立即手动更新统计信息，并调整autoanalyze配置以避免长期未更新。

**修复操作**:

- 对关键表执行手动analyze：`gsql -d postgres -p 5432 -c "ANALYZE VERBOSE order_tbl; ANALYZE VERBOSE trans_log;"`
- 动态调整autoanalyze阈值，降低scale_factor以更敏感地触发：`gsql -d postgres -p 5432 -c "ALTER SYSTEM SET autovacuum_analyze_scale_factor TO 0.1;"`
- 重载配置：`gsql -d postgres -p 5432 -c "SELECT pg_reload_conf();"`
- 观察CPU使用率在手动analyze完成后5分钟内逐渐回落至正常水平（30%以下），查询执行计划恢复为索引扫描。
