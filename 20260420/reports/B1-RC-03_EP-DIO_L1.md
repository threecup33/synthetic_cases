# 因autovacuum全局禁用导致表膨胀与I/O等待激增

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `B1-RC-03_EP-DIO_L1` |
| 生成模式 | direct |
| 根因 | B1-RC-03 — autovacuum被禁用或配置不当 |
| 表象入口 | OB-028 — 磁盘I/O等待率高（await持续高） |
| 入口组 | EP-DIO |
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
  - `autovacuum` = `off`
  - `shared_buffers` = `32GB`
  - `work_mem` = `64MB`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| B1-RC-03 | RC | autovacuum被禁用或配置不当 | root_cause |
| OB-007 | OB | 死元组比例超过阈值 | intermediate |
| OB-028 | OB | 磁盘I/O等待率高（await持续高） | surface |

### 因果边

- **B1-RC-03** → **OB-007**: autovacuum进程被全局禁用（autovacuum=off），导致表上的死元组（dead tuples）无法被自动清理，随着业务持续更新/删除，死元组比例持续累积，远超正常阈值。
- **OB-007** → **OB-028**: 高比例的死元组导致表膨胀，查询需要扫描更多的物理数据页（包含大量无效的死元组）。同时，由于autovacuum未运行，清理工作只能由后续的查询在访问时触发惰性清理（lazy vacuum），这带来了大量额外的I/O负载，导致磁盘await指标持续高位。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发磁盘I/O等待率（await）持续超过50ms的告警，对应数据库主节点。同时，业务侧反馈多个核心查询的响应时间（RT）出现明显抖动和升高。

**观察到的现象**: OB-028, OB-004

### 排查过程 [T+10m]

登录主库，首先使用iostat确认磁盘await指标确实持续偏高。然后通过gsql连接数据库，检查当前活跃会话和I/O相关的系统视图。

**观察到的现象**: OB-007, OB-018

**执行的命令**:

```sql
iostat -x 1
```

```sql
gsql -d postgres -c "SELECT * FROM dbe_perf.session_stat_activity WHERE state='active';"
```

```sql
gsql -d postgres -c "SELECT schemaname, relname, n_live_tup, n_dead_tup, round(n_dead_tup::numeric/(n_live_tup+n_dead_tup), 4) as dead_ratio FROM pg_stat_user_tables WHERE n_live_tup > 0 ORDER BY dead_ratio DESC LIMIT 10;"
```

```sql
gsql -d postgres -c "SHOW autovacuum;"
```

```sql
gsql -d postgres -c "SELECT schemaname, relname, last_autovacuum FROM pg_stat_user_tables WHERE relname = 'core_order_table';"
```

**关键发现**: 1. iostat显示磁盘await在70-120ms区间波动。2. session_stat_activity显示多个查询处于‘active’状态，等待类型多为‘DataFileRead’。3. 关键业务表`core_order_table`的死元组比例（dead_ratio）高达0.65（即65%），且`last_autovacuum`列为空。4. 全局参数`autovacuum`的值为‘off’。

**考虑的假设**: C4-RC-01, C4-RC-02, B1-RC-03
**排除的假设**: C4-RC-01 (随机读负载突增)：检查业务日志，未发现新的查询模式或批量数据导出操作，排除了负载突增。, C4-RC-02 (checkpoint致I/O突发)：检查pg_stat_bgwriter，checkpoint写入频率和数量在正常范围，且告警是持续性的，非周期性抖动，排除checkpoint影响。

### 根因确认 [T+25m]

结合高死元组比例、缺失的autovacuum记录以及全局autovacuum参数为off的发现，确认根因。进一步检查postgresql.conf配置文件，确认autovacuum参数被显式设置为off。

**确认根因**: B1-RC-03
**证据**: 1. `SHOW autovacuum;`返回结果为‘off’。2. 关键业务表死元组比例严重超标（65%），且`last_autovacuum`为空，证明长期未进行自动清理。3. 在`$GAUSSHOME/data/postgresql.conf`中找到配置行`autovacuum = off`。该配置导致死元组堆积，引发表膨胀和查询时的额外清理I/O，是磁盘高等待的直接根源。

### 修复措施

在业务低峰期，动态启用autovacuum并针对膨胀严重的表执行手动VACUUM ANALYZE，随后观察系统指标。

**修复操作**:

- 使用gsql执行：`ALTER SYSTEM SET autovacuum TO on;`
- 执行`SELECT pg_reload_conf();`使动态参数生效。
- 对`core_order_table`执行手动清理和统计信息收集：`VACUUM (VERBOSE, ANALYZE) core_order_table;`
- 将`postgresql.conf`中的`autovacuum = off`修改为`autovacuum = on`，并重启数据库实例以持久化配置（在后续维护窗口进行）。
- 增加对表死元组比例的定期监控。
