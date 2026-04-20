# 因autoanalyze阈值过高导致统计信息滞后，引发全表扫描与磁盘I/O饱和

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `B1-RC-02_EP-DIO_L3` |
| 生成模式 | direct |
| 根因 | B1-RC-02 — autoanalyze被禁用或阈值过高致analyze长期未执行 |
| 表象入口 | OB-028 — 磁盘I/O等待率高（await持续高） |
| 入口组 | EP-DIO |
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
| OB-004 | OB | 查询响应时间异常升高 | intermediate |
| OB-028 | OB | 磁盘I/O等待率高（await持续高） | surface |

### 因果边

- **B1-RC-02** → **OB-006**: autoanalyze被禁用或触发阈值过高，导致系统无法自动更新表的统计信息，使得pg_stat_all_tables中的last_analyze时间戳严重滞后于当前时间。
- **OB-006** → **OB-003**: 优化器基于过时、不准确的统计信息（如行数、数据分布）进行代价估算，导致其选择了与数据现状不匹配的执行计划，例如本该使用索引的查询选择了全表扫描。
- **OB-003** → **OB-001**: 由于统计信息显示表很小或索引代价过高，优化器错误地生成了全表扫描（Seq Scan）的执行计划，放弃了更高效的索引扫描。
- **OB-001** → **OB-004**: 全表扫描需要读取表的全部数据页，I/O操作量巨大，导致查询执行时间从毫秒级骤增至秒级甚至分钟级，响应时间显著升高。
- **OB-004** → **OB-028**: 大量并发执行的慢查询（全表扫描）持续产生高强度的磁盘读取请求，超出了存储设备的处理能力，导致I/O队列堆积，磁盘await（平均I/O等待时间）指标持续处于高位。

## 误导假设

### 假设 1: B1-RC-01 — 缺少必要索引

- 支持该假设的 OB: OB-001, OB-004
- 排除证据: DBA通过gsql连接数据库，使用`\d+`命令检查相关业务表，确认表上已存在针对查询条件的B-tree索引。进一步使用`EXPLAIN (ANALYZE, BUFFERS) SELECT ...`对慢SQL进行分析，发现执行计划中确实列出了可用索引，但优化器估算的索引扫描代价异常高，因此选择了全表扫描。这表明问题不在于索引缺失，而在于优化器基于错误的代价估算做出了次优选择。

## 诊断过程

### 告警触发 [T+0m]

监控平台触发告警，显示数据库主节点（Primary）所在服务器的磁盘I/O等待时间（await）持续超过200ms，远高于正常基线（<20ms）。同时，业务系统反馈多个核心查询接口响应缓慢。

**观察到的现象**: OB-028, OB-004

### 排查过程 [T+10m]

DBA登录主节点，首先使用`iostat -x 1`确认磁盘await指标确实持续高位。随后通过gsql连接数据库，查询`dbe_perf.session_stat_activity`视图，发现大量活跃会话的`state`为'active'，且`query`字段显示为相同的几个业务查询语句，执行时间已超过30秒。对其中一个慢查询执行`EXPLAIN (ANALYZE, BUFFERS)`，发现其执行计划为全表扫描（Seq Scan），且实际行数（Actual Rows）远大于计划行数（Plan Rows）。

**观察到的现象**: OB-018, OB-005, OB-001, OB-003

**执行的命令**:

```sql
iostat -x 1
```

```sql
gsql -d postgres -c "SELECT datname, pid, usename, application_name, state, query, query_start FROM dbe_perf.session_stat_activity WHERE state='active' ORDER BY query_start;"
```

```sql
gsql -d mydb -c "EXPLAIN (ANALYZE, BUFFERS) SELECT * FROM order_table WHERE create_date > '2024-01-01' AND status='PENDING';"
```

```sql
gsql -d mydb -c "\d+ order_table"
```

**关键发现**: 1. 磁盘I/O await持续高。2. 多个相同业务查询长时间运行。3. 关键查询的执行计划为全表扫描，且优化器估算严重失准（计划行数1000，实际行数500万）。4. 表`order_table`上存在`create_date`和`status`的复合索引。

**考虑的假设**: B1-RC-01, B1-RC-02
**排除的假设**: B1-RC-01：检查表结构确认索引存在，且EXPLAIN显示优化器考虑了索引但因其估算代价过高而放弃，故排除索引缺失问题。

### 根因确认 [T+25m]

DBA怀疑统计信息不准确。查询`pg_stat_all_tables`视图，检查`order_table`的统计信息更新时间。同时检查数据库的自动分析配置。

**确认根因**: B1-RC-02
**证据**: 执行命令`gsql -d mydb -c "SELECT schemaname, relname, last_analyze, n_mod_since_analyze FROM pg_stat_all_tables WHERE relname = 'order_table';"`，结果显示`last_analyze`为3个月前。`n_mod_since_analyze`（自上次analyze后的修改行数）高达800万。进一步检查参数：`gsql -d postgres -c "SHOW autovacuum_analyze_threshold; SHOW autovacuum_analyze_scale_factor;"`，结果显示`autovacuum_analyze_threshold`为100000，`autovacuum_analyze_scale_factor`为1.0。触发自动分析的条件是`n_mod_since_analyze > autovacuum_analyze_threshold + autovacuum_analyze_scale_factor * reltuples`。经计算，`order_table`的`reltuples`约为1000万，触发阈值高达1010万，而`n_mod_since_analyze`为800万，未达到阈值，因此autoanalyze长期未触发，导致统计信息严重过期。

### 修复措施

立即手动更新统计信息以恢复业务，并调整自动分析参数防止复发。

**修复操作**:

- 1. 在业务低峰期，对`order_table`执行手动分析：`gsql -d mydb -c "ANALYZE VERBOSE order_table;"`。
- 2. 观察业务查询，确认执行计划恢复为索引扫描，响应时间和磁盘I/O等待恢复正常。
- 3. 根据表规模和更新频率，动态调整`autovacuum_analyze_scale_factor`为更敏感的值（如0.05）：`gsql -d postgres -c "ALTER SYSTEM SET autovacuum_analyze_scale_factor TO 0.05;"`，并执行`gs_ctl reload`使配置生效。
- 4. 将相关表的统计信息监控纳入日常巡检。
