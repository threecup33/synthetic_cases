# 高并发写入导致表膨胀与全表扫描，引发磁盘I/O饱和

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `B1-RC-06_EP-DIO_L2` |
| 生成模式 | direct |
| 根因 | B1-RC-06 — autovacuum清理速率追不上写入产生死元组速率 |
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
  - `autovacuum` = `on`
  - `autovacuum_vacuum_cost_limit` = `200`
  - `autovacuum_max_workers` = `3`
  - `maintenance_work_mem` = `64MB`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| B1-RC-06 | RC | autovacuum清理速率追不上写入产生死元组速率 | root_cause |
| OB-007 | OB | 死元组比例超过阈值 | intermediate |
| OB-001 | OB | 全表扫描（Seq Scan） | intermediate |
| OB-028 | OB | 磁盘I/O等待率高（await持续高） | surface |

### 因果边

- **B1-RC-06** → **OB-007**: 由于业务写入量巨大且持续，而autovacuum的清理速度（受限于autovacuum_vacuum_cost_limit和autovacuum_max_workers）无法及时清理产生的死元组，导致表中死元组比例持续累积并超过健康阈值。
- **OB-007** → **OB-001**: 表中死元组比例过高，导致表的物理大小（包含大量无效数据）远大于有效数据量。当查询需要扫描该表时，即使存在索引，优化器基于膨胀后的表大小计算出的索引扫描成本可能高于全表扫描成本，从而错误地选择全表扫描计划。
- **OB-001** → **OB-028**: 全表扫描需要从磁盘读取大量数据页（包括大量无效的死元组页面），产生密集的随机I/O和顺序I/O。当多个此类查询并发执行时，磁盘I/O队列迅速积压，导致I/O等待时间（await）持续升高。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发磁盘I/O等待时间（await）持续高于100ms的告警，对应数据库主节点数据盘。同时，业务侧反馈多个核心查询响应时间变慢。

**观察到的现象**: OB-028

### 排查过程 [T+10m]

登录主节点，使用iostat确认磁盘await指标异常。通过gsql连接数据库，检查当前活跃会话和慢查询。

**观察到的现象**: OB-001, OB-005

**执行的命令**:

```sql
iostat -x 1
```

```sql
gsql -d postgres -c "SELECT pid, query, state, wait_event_type, wait_event FROM dbe_perf.session WHERE state='active' AND wait_event_type='IO';"
```

```sql
gsql -d postgres -c "SELECT query, start_time FROM dbe_perf.session_history WHERE duration > 10000 ORDER BY start_time DESC LIMIT 5;"
```

**关键发现**: iostat显示数据盘await持续在150ms以上。数据库会话中发现多个长时间运行的SELECT语句，其等待事件为DataFileRead。慢查询历史中，这些语句的执行计划显示为对某张核心业务表（order_items）的全表扫描（Seq Scan）。

**考虑的假设**: B1-RC-01, B1-RC-02
**排除的假设**: B1-RC-01（缺少必要索引）：检查order_items表，发现存在多个B-tree索引，包括在查询条件列上的索引。, B1-RC-02（统计信息滞后）：手动执行ANALYZE order_items后，查询计划仍未改变，排除统计信息不准。

### 根因确认 [T+45m]

深入分析表状态和autovacuum活动，确认表膨胀是根本原因。

**确认根因**: B1-RC-06
**证据**: 1. 查询表膨胀情况：`SELECT schemaname, relname, n_live_tup, n_dead_tup, round(n_dead_tup::numeric/(n_live_tup+n_dead_tup),4) as dead_ratio FROM pg_stat_user_tables WHERE relname='order_items';` 结果显示死元组比例(dead_ratio)高达0.65，远超10%的常见健康阈值（OB-007）。
2. 查询autovacuum活动：`SELECT relname, last_autovacuum, autovacuum_count FROM pg_stat_user_tables WHERE relname='order_items';` 发现last_autovacuum在近期频繁发生，但每次持续时间很短。
3. 结合业务确认：该表对应一个高并发下单业务，近期有促销活动，写入TPS是平时的5倍。而autovacuum配置（cost_limit=200, max_workers=3）相对保守，清理速度远跟不上死元组的产生速度，导致表持续膨胀。膨胀的表大小误导优化器选择了全表扫描，进而引发大量磁盘I/O。

### 修复措施

临时缓解与长期优化结合。

**修复操作**:

- 【临时】在业务低峰期，对order_items表执行手动VACUUM FULL，快速回收空间并消除死元组。命令：`gsql -d postgres -c "VACUUM FULL VERBOSE order_items;"`
- 【调整】根据服务器I/O能力，动态调高autovacuum_vacuum_cost_limit（例如从200调整到1000），并适当增加autovacuum_max_workers（例如从3调整到5），以加速清理。命令：`gsql -d postgres -c "ALTER SYSTEM SET autovacuum_vacuum_cost_limit=1000;"` 和 `gsql -d postgres -c "ALTER SYSTEM SET autovacuum_max_workers=5;"`，然后重启生效或使用`SELECT pg_reload_conf();`。
- 【监控】加强对关键业务表死元组比例和autovacuum进度的监控告警。
