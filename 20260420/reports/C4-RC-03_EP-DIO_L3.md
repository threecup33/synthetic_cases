# shared_buffers配置过小引发缓存命中率雪崩，导致全表扫描激增与磁盘I/O饱和

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `C4-RC-03_EP-DIO_L3` |
| 生成模式 | direct |
| 根因 | C4-RC-03 — shared_buffers过小致cache miss频繁 |
| 表象入口 | OB-028 — 磁盘I/O等待率高（await持续高） |
| 入口组 | EP-DIO |
| 复杂度等级 | L3 (score=7) |
| 链路深度 | 4 |
| 涉及 OB 数 | 5 |
| 误导假设数 | 1 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 主备
- 节点数: 2
- 数据库版本: openGauss 5.0.0
- 关键配置:
  - `shared_buffers` = `128MB`
  - `work_mem` = `4MB`
  - `maintenance_work_mem` = `64MB`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| C4-RC-03 | RC | shared_buffers过小致cache miss频繁 | root_cause |
| OB-001 | OB | 全表扫描（Seq Scan） | intermediate |
| OB-003 | OB | 执行计划发生突变 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | intermediate |
| OB-005 | OB | 语句长时间running无进展 | intermediate |
| OB-028 | OB | 磁盘I/O等待率高（await持续高） | surface |

### 因果边

- **C4-RC-03** → **OB-001**: shared_buffers过小，导致数据库无法缓存足够的热数据页。当查询需要访问这些数据时，由于缓存命中率低，优化器倾向于选择全表扫描，因为随机I/O的成本被高估，而顺序扫描的成本相对较低。
- **OB-001** → **OB-003**: 由于缓存命中率低，优化器对I/O成本的估算出现偏差，导致原本应走索引扫描的查询计划，在统计信息未变的情况下，执行计划突变为全表扫描。
- **OB-003** → **OB-004**: 执行计划从高效的索引扫描突变为低效的全表扫描，需要从磁盘读取大量数据，导致单个查询的响应时间显著升高。
- **OB-004** → **OB-005**: 大量查询响应时间升高，导致这些查询在数据库中的执行时间变长，在pg_stat_activity视图中表现为大量语句长时间处于‘active’状态，看起来像是‘running无进展’。
- **OB-005** → **OB-028**: 大量并发执行的慢查询（全表扫描）持续产生密集的磁盘读取请求，超出了存储子系统的处理能力，导致I/O队列堆积，操作系统监控（如iostat）显示磁盘await（平均I/O等待时间）指标持续处于高位。

## 误导假设

### 假设 1: C4-RC-01 — 随机读负载突增

- 支持该假设的 OB: OB-028, OB-004
- 排除证据: 通过分析dbe_perf.statement_history和pg_stat_statements，发现导致高I/O的TOP SQL在执行计划上均显示为‘Seq Scan’（全表扫描），而非‘Index Scan’或‘Index Only Scan’产生的随机读。同时，检查业务侧日志和应用监控，确认在告警时段前后，并未上线新的、会产生大量随机读点查的业务功能。因此，随机读负载并未突增，而是扫描模式发生了变化。

## 诊断过程

### 告警触发 [T+0m]

监控平台触发磁盘I/O延迟告警。显示主库数据盘await指标持续超过200ms（阈值50ms），ioutil接近100%。同时，业务侧反馈多个关键查询响应变慢，应用日志出现超时错误。

**观察到的现象**: OB-028, OB-004

### 排查过程 [T+10m]

登录主库，首先检查当前活跃会话和慢SQL。使用gsql连接数据库，查询系统视图。

**观察到的现象**: OB-005, OB-001

**执行的命令**:

```sql
gsql -d postgres -p 5432 -c "SELECT pid, query_start, state, query FROM pg_stat_activity WHERE state='active' AND backend_type='client backend' ORDER BY query_start LIMIT 20;"
```

```sql
gsql -d postgres -p 5432 -c "SELECT query, calls, total_time, rows, shared_blks_hit, shared_blks_read FROM dbe_perf.statement_history WHERE dbname='myapp' AND total_time > 10000 ORDER BY total_time DESC LIMIT 10;"
```

**关键发现**: 发现pg_stat_activity中有大量会话处于‘active’状态，执行时间超过数分钟。从dbe_perf.statement_history中提取的慢SQL，其shared_blks_read（从磁盘读取的块数）异常高，而shared_blks_hit（从缓存命中的块数）比例极低。进一步分析这些SQL的执行计划，发现它们都使用了全表扫描。

**考虑的假设**: C4-RC-01, C4-RC-03
**排除的假设**: C4-RC-01 — 通过分析慢SQL执行计划均为‘Seq Scan’，且确认无新业务上线，排除随机读负载突增。

### 根因确认 [T+30m]

怀疑是缓存问题导致优化器选择错误计划。检查数据库缓存相关配置和命中率。

**确认根因**: C4-RC-03
**证据**: 执行命令 `gsql -d postgres -p 5432 -c "SELECT name, setting FROM pg_settings WHERE name IN ('shared_buffers', 'effective_cache_size');"` 发现shared_buffers仅配置为128MB。查询缓存命中率：`gsql -d postgres -p 5432 -c "SELECT sum(blks_hit)*100/(sum(blks_hit)+sum(blks_read)) AS cache_hit_ratio FROM pg_stat_database;"` 结果显示全局缓存命中率已从平时的99%以上暴跌至65%。结合之前观察到的全表扫描和极低的shared_blks_hit，确认根本原因是shared_buffers配置过小，无法容纳工作集，导致缓存频繁失效，优化器被迫选择全表扫描，从而引发密集的顺序I/O，压垮磁盘。

### 修复措施

动态调整shared_buffers参数并观察，后续修改配置文件永久生效。

**修复操作**:

- 在业务低峰期，使用gsql以超级用户连接，动态调整shared_buffers（需要重启生效的参数，此操作为验证性调整，实际需重启）：`gs_guc reload -D /gaussdb/data/db1 -c "shared_buffers=8GB"`。注意：openGauss 5.0中动态修改shared_buffers可能不生效，此步骤主要为记录。
- 规划停机窗口，修改主备库的postgresql.conf文件，将shared_buffers从128MB调整为8GB（约为系统内存的25%）。
- 重启数据库实例使新配置生效：`gs_ctl restart -D /gaussdb/data/db1 -M primary`。
- 重启后监控显示磁盘await降至正常水平（<20ms），缓存命中率恢复至98%以上，业务查询响应时间恢复正常。
