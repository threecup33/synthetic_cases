# 因autoanalyze阈值过高导致统计信息过时，引发全表扫描与查询性能退化

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `B1-RC-02_EP-QRY_L3` |
| 生成模式 | direct |
| 根因 | B1-RC-02 — autoanalyze被禁用或阈值过高致analyze长期未执行 |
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
  - `autovacuum` = `on`
  - `autovacuum_analyze_threshold` = `100000`
  - `autovacuum_analyze_scale_factor` = `1.0`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| B1-RC-02 | RC | autoanalyze被禁用或阈值过高致analyze长期未执行 | root_cause |
| OB-006 | OB | 统计信息严重滞后 | intermediate |
| OB-003 | OB | 执行计划发生突变 | intermediate |
| OB-001 | OB | 全表扫描（Seq Scan） | intermediate |
| OB-028 | OB | 磁盘I/O等待率高（await持续高） | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | surface |

### 因果边

- **B1-RC-02** → **OB-006**: autoanalyze被禁用或阈值过高，导致数据库无法自动更新表的统计信息，使得pg_stat_all_tables.last_analyze时间戳远早于当前时间，统计信息严重过时。
- **OB-006** → **OB-003**: 优化器基于过时、不准确的统计信息（如行数、数据分布）进行代价估算，导致生成了与数据现状不匹配的执行计划，例如错误地选择了全表扫描而非索引扫描。
- **OB-003** → **OB-001**: 执行计划突变，导致原本应走索引的范围查询或点查询，错误地选择了对全表进行顺序扫描，访问大量数据页。
- **OB-001** → **OB-028**: 全表扫描需要从磁盘读取大量数据页，产生大量随机I/O请求，导致磁盘I/O队列堆积，await时间（平均I/O等待时间）持续升高。
- **OB-028** → **OB-004**: 高磁盘I/O等待时间直接增加了每个查询的物理I/O延迟，导致查询的整体响应时间（包括CPU时间和I/O等待时间）异常升高，用户感知变慢。

## 误导假设

### 假设 1: B1-RC-01 — 缺少必要索引

- 支持该假设的 OB: OB-001, OB-004
- 排除证据: DBA通过gsql连接数据库，使用`\d+`命令检查了慢查询涉及的核心表，确认相关查询字段上已存在B-tree索引。进一步使用`EXPLAIN (ANALYZE, BUFFERS)`执行原查询，发现执行计划中确实显示了索引的存在，但优化器估算使用索引的代价过高而选择了全表扫描，这指向了统计信息问题而非索引缺失。

## 诊断过程

### 告警触发 [T+0m]

DBA收到应用监控告警及用户投诉，称核心交易系统的多个报表查询响应时间从平时的秒级骤增至分钟级，部分查询超时。通过gsql连接到主库，查询`dbe_perf.session_history`或`pg_stat_activity`，观察到多个长时间运行的SELECT语句。

**观察到的现象**: OB-004

### 排查过程 [T+15m]

DBA开始系统性排查。首先，抓取一个典型慢查询的SQL文本，使用`EXPLAIN (ANALYZE, BUFFERS)`分析其执行计划。发现计划中出现了全表扫描（Seq Scan），且估算的行数与实际返回行数差异巨大（估算几千行，实际返回数百万行）。这首先让人怀疑是否缺少索引（B1-RC-01）。

**观察到的现象**: OB-001, OB-003

**执行的命令**:

```sql
gsql -d postgres -c "SELECT query, state, now()-query_start as duration FROM pg_stat_activity WHERE state='active' AND query NOT LIKE '%pg_stat_activity%' ORDER BY duration DESC LIMIT 5;"
```

```sql
gsql -d postgres -c "EXPLAIN (ANALYZE, BUFFERS) SELECT * FROM order_detail WHERE create_date > '2024-01-01' AND region = 'EAST';"
```

```sql
gsql -d postgres -c "\d+ order_detail"
```

**关键发现**: 1. 存在多个活跃的慢查询。2. 关键查询的执行计划显示为`Seq Scan on order_detail`，且`Rows Removed by Filter`很高。3. 确认`order_detail`表的`create_date`和`region`字段上均存在复合索引。

**考虑的假设**: B1-RC-01
**排除的假设**: B1-RC-01 (通过检查表定义确认索引存在，且执行计划显示优化器评估了索引但未使用，指向代价估算问题)

### 排查过程 [T+30m]

排除索引缺失后，DBA怀疑是统计信息问题。检查系统I/O状态和表统计信息。使用`iostat -x 1`发现数据库数据盘`await`指标持续在100ms以上，表明I/O繁忙。接着检查问题表的统计信息最后更新时间。

**观察到的现象**: OB-006, OB-028

**执行的命令**:

```sql
iostat -x 1
```

```sql
gsql -d postgres -c "SELECT schemaname, relname, n_live_tup, n_dead_tup, last_autoanalyze, last_analyze FROM pg_stat_all_tables WHERE relname = 'order_detail';"
```

```sql
gsql -d postgres -c "SHOW autovacuum_analyze_threshold; SHOW autovacuum_analyze_scale_factor;"
```

**关键发现**: 1. 磁盘`await`指标异常高，与全表扫描现象吻合。2. `order_detail`表的`last_analyze`时间是一周前，而该表每日新增约50万行。3. `autovacuum_analyze_threshold`为100000，`autovacuum_analyze_scale_factor`为1.0。这意味着只有当表的变化行数超过`100000 + 1.0 * 表大小`时才会触发autoanalyze。对于已很大的表，这个阈值极高，导致近期的大量数据插入未触发统计信息更新。

**考虑的假设**: B1-RC-02, B1-RC-11

### 根因确认 [T+45m]

综合所有证据，确认根因。过高的`autovacuum_analyze_scale_factor`配置，使得autoanalyze触发条件过于苛刻，在表数据量快速增长期间，统计信息更新严重滞后。

**确认根因**: B1-RC-02
**证据**: 关键证据链：1. 表`last_analyze`时间严重滞后于数据变更时间（OB-006）。2. 执行计划因过时统计信息而发生突变，错误选择全表扫描（OB-003）。3. 全表扫描导致磁盘I/O负载激增（OB-028）。4. 最终表现为查询响应时间飙升（OB-004）。配置参数`autovacuum_analyze_scale_factor=1.0`是导致统计信息无法及时更新的直接原因。

### 修复措施

临时修复与长期优化。

**修复操作**:

- 1. 立即对`order_detail`及相关大表执行手动ANALYZE：`gsql -d postgres -c 'ANALYZE VERBOSE order_detail;'`。
- 2. 优化autoanalyze配置，降低触发阈值和比例因子，例如在`postgresql.conf`中设置：`autovacuum_analyze_scale_factor = 0.05` 和 `autovacuum_analyze_threshold = 50000`，并执行`gs_ctl reload`使配置生效。
- 3. 考虑对大表设置基于表级别的、更激进的analyze参数。
- 4. 监控`pg_stat_all_tables`中`last_autoanalyze`的时间，确保统计信息及时性。
