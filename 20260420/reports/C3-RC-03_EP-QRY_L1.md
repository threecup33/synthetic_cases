# 核心业务表膨胀导致查询性能急剧下降

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `C3-RC-03_EP-QRY_L1` |
| 生成模式 | direct |
| 根因 | C3-RC-03 — 表/索引膨胀致空间持续增长 |
| 表象入口 | OB-004 — 查询响应时间异常升高 |
| 入口组 | EP-QRY |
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
  - `autovacuum_analyze_scale_factor` = `0.1`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| C3-RC-03 | RC | 表/索引膨胀致空间持续增长 | root_cause |
| OB-027 | OB | pg_database_size突增 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | surface |

### 因果边

- **C3-RC-03** → **OB-027**: 由于表上存在大量UPDATE/DELETE操作，且autovacuum未能及时清理死元组，导致表和索引物理文件膨胀，占用的磁盘空间持续快速增长，反映在pg_database_size视图上就是数据库大小突增。
- **OB-027** → **OB-004**: 表和索引的物理文件膨胀后，即使查询只涉及少量有效数据，数据库引擎也需要扫描更多的数据页（包括大量无效的死元组），导致I/O开销显著增加，查询响应时间从毫秒级上升到秒级甚至分钟级。

## 诊断过程

### 告警触发 [T+0m]

DBA收到应用团队告警，核心业务系统的多个关键查询响应时间从平时的100ms以内飙升至10秒以上，部分查询超时，导致用户操作卡顿和投诉。

**观察到的现象**: OB-004

### 排查过程 [T+10m]

DBA首先通过gsql连接到主库，检查当前活动会话和慢查询。发现多个会话在执行相同的几个业务查询，状态为‘active’，且已运行较长时间。检查系统资源（CPU、内存、I/O）未见明显瓶颈。初步怀疑是执行计划突变或锁等待。

**观察到的现象**: OB-001, OB-004

**执行的命令**:

```sql
gsql -d postgres -c "SELECT pid, query_start, state, query FROM pg_stat_activity WHERE state = 'active' AND query NOT LIKE '%pg_stat_activity%' ORDER BY query_start;"
```

```sql
gsql -d postgres -c "SELECT * FROM dbe_perf.statement WHERE query like '%关键业务表名%' ORDER BY total_time DESC LIMIT 5;"
```

```sql
gsql -d postgres -c "SELECT locktype, relation::regclass, mode, granted FROM pg_locks WHERE pid IN (SELECT pid FROM pg_stat_activity WHERE state = 'active');"
```

**关键发现**: 发现多个慢查询都涉及同一张核心业务表（例如`t_order`）。执行计划显示为顺序扫描（Seq Scan），但该表上存在相关索引。未发现明显的锁等待。

**考虑的假设**: B1-RC-01, B1-RC-02, B3-RC-01
**排除的假设**: B1-RC-01 (缺少必要索引)：检查表结构发现存在相关索引，排除。, B3-RC-01 (锁资源竞争)：检查pg_locks未发现相关表的排他锁等待，排除。

### 根因确认 [T+30m]

DBA进一步检查表的统计信息和物理大小。发现该表的数据文件异常庞大，远超其逻辑数据量。同时检查数据库整体空间使用情况，发现近期增长迅猛。

**执行的命令**:

```sql
gsql -d postgres -c "SELECT schemaname, tablename, n_live_tup, n_dead_tup, last_autovacuum, last_autoanalyze FROM pg_stat_user_tables WHERE tablename = 't_order';"
```

```sql
gsql -d postgres -c "SELECT pg_size_pretty(pg_relation_size('t_order')), pg_size_pretty(pg_total_relation_size('t_order'));"
```

```sql
gsql -d postgres -c "SELECT pg_size_pretty(pg_database_size('业务库名')) as db_size;"
```

```sql
gsql -d postgres -c "SELECT pg_size_pretty(pg_database_size('业务库名')) - (SELECT pg_database_size('业务库名') FROM history_size_table WHERE date = '昨天') as growth;"
```

**确认根因**: C3-RC-03
**证据**: 关键发现：1. 表`t_order`的死元组数量（n_dead_tup）高达数百万，占活元组（n_live_tup）比例超过50%，且`last_autovacuum`时间远早于当前时间，表明autovacuum未能有效清理。2. 该表的物理大小（pg_total_relation_size）是逻辑数据估算大小的3倍以上，存在严重膨胀。3. 数据库总大小（pg_database_size）在过去一周内增长了超过200GB，与业务数据增量严重不符。这些证据共同指向表/索引膨胀是导致查询需要扫描过多无效数据页，进而引发性能下降的根本原因。

### 修复措施

针对表膨胀问题，采取紧急和长期的修复措施。

**修复操作**:

- 紧急措施：在业务低峰期，对膨胀最严重的`t_order`表执行`VACUUM FULL`操作，以回收空间并重建表和索引。命令：`gsql -d postgres -c "VACUUM FULL VERBOSE ANALYZE t_order;"`。
- 参数调优：调整该表的autovacuum参数，降低触发阈值，提高清理积极性。命令：`gsql -d postgres -c "ALTER TABLE t_order SET (autovacuum_vacuum_scale_factor = 0.05, autovacuum_vacuum_cost_limit = 2000);"`。
- 长期监控：将表膨胀率（(pg_relation_size - 估算逻辑大小) / 估算逻辑大小）和死元组比例纳入日常监控告警。
- 应用优化：建议开发团队评估业务逻辑，减少不必要的UPDATE操作，或考虑使用分区表管理历史数据。
