# 因autovacuum配置不当导致死元组堆积引发全表扫描和磁盘I/O饱和

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `B1-RC-03_EP-DIO_L2` |
| 生成模式 | direct |
| 根因 | B1-RC-03 — autovacuum被禁用或配置不当 |
| 表象入口 | OB-028 — 磁盘I/O等待率高（await持续高） |
| 入口组 | EP-DIO |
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
  - `autovacuum` = `off`
  - `autovacuum_vacuum_threshold` = `10000`
  - `autovacuum_analyze_threshold` = `10000`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| B1-RC-03 | RC | autovacuum被禁用或配置不当 | root_cause |
| OB-007 | OB | 死元组比例超过阈值 | intermediate |
| OB-001 | OB | 全表扫描（Seq Scan） | intermediate |
| OB-028 | OB | 磁盘I/O等待率高（await持续高） | surface |

### 因果边

- **B1-RC-03** → **OB-007**: autovacuum进程被禁用或配置的触发阈值过高，导致无法及时清理UPDATE/DELETE操作产生的死元组，死元组在表中持续累积。
- **OB-007** → **OB-001**: 表中死元组比例过高，导致优化器认为全表扫描的成本低于使用索引扫描（因为需要访问大量无效数据页），执行计划选择全表扫描。
- **OB-001** → **OB-028**: 大量并发查询执行全表扫描，产生密集的随机I/O和顺序I/O，远超磁盘处理能力，导致I/O队列堆积，磁盘await指标持续升高。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发磁盘I/O延迟告警。DBA登录主机，使用 `iostat -x 1` 命令观察到数据库数据盘（/dev/sdb）的 await 指标持续在 200ms 以上，util 接近 100%。

**观察到的现象**: OB-028

### 排查过程 [T+5m]

DBA首先怀疑是业务查询压力突增。使用 gsql 连接数据库，查询当前活跃会话。

**观察到的现象**: OB-004, OB-005

**执行的命令**:

```sql
gsql -d postgres -c "SELECT pid, query, state, wait_event_type, wait_event FROM dbe_perf.session WHERE state='active';"
```

```sql
gsql -d postgres -c "SELECT query, calls, total_time, rows, shared_blks_hit, shared_blks_read FROM dbe_perf.statement ORDER BY total_time DESC LIMIT 10;"
```

**关键发现**: 发现大量活跃会话在执行相同的几个报表查询，状态为 'active'，等待事件为 'DataFileRead'。TOP SQL 显示这些查询执行时间很长，且 shared_blks_read（从磁盘读取的块数）异常高。

**考虑的假设**: C4-RC-01, B1-RC-01
**排除的假设**: C4-RC-01: 存储硬件性能退化。但同一磁盘上的其他非数据库文件读写测试正常，排除硬件问题。, B1-RC-01: 缺少必要索引。通过 `\d+ table_name` 检查相关表，发现存在相关索引。

### 根因确认 [T+20m]

DBA分析慢查询的执行计划，并检查表的状态。

**执行的命令**:

```sql
gsql -d postgres -c "EXPLAIN (ANALYZE, BUFFERS) SELECT ... FROM report_table WHERE ...;"
```

```sql
gsql -d postgres -c "SELECT schemaname, relname, n_live_tup, n_dead_tup, last_autovacuum, last_autoanalyze FROM pg_stat_all_tables WHERE relname LIKE 'report_%' ORDER BY n_dead_tup DESC;"
```

**确认根因**: B1-RC-03
**证据**: 1. 执行计划显示关键查询对 `report_table` 使用了 Seq Scan（全表扫描），而非预期的索引扫描。
2. `pg_stat_all_tables` 显示 `report_table` 的 `n_dead_tup`（死元组数）高达 1.2 亿，`n_live_tup`（活元组）约为 3000 万，死元组比例超过 80%。`last_autovacuum` 和 `last_autoanalyze` 时间均为数月前。
3. 检查数据库参数：`gsql -d postgres -c 'SHOW autovacuum;'` 返回 `off`。`SHOW autovacuum_vacuum_threshold;` 返回 `10000`。结合高死元组比例和全表扫描，确认根因为 autovacuum 被禁用且阈值配置不当，导致死元组无法清理，进而影响优化器决策。

### 修复措施

启用autovacuum并调整参数，对问题表进行手动清理以快速恢复。

**修复操作**:

- 1. 在业务低峰期，使用 gsql 执行 `VACUUM (VERBOSE, ANALYZE) report_table;` 手动清理该表死元组并更新统计信息。
- 2. 修改 postgresql.conf 配置文件，设置 `autovacuum = on`，并调低 `autovacuum_vacuum_threshold = 50` 和 `autovacuum_vacuum_scale_factor = 0.1`，以更积极地触发清理。
- 3. 执行 `gs_ctl reload` 使配置生效。
- 4. 建议业务侧对核心大表建立定期手动VACUUM维护窗口。
