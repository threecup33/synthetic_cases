# 核心交易表索引膨胀引发全表扫描风暴导致磁盘I/O饱和

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `B1-RC-05_EP-DIO_L3` |
| 生成模式 | direct |
| 根因 | B1-RC-05 — 索引长期未REINDEX维护 |
| 表象入口 | OB-028 — 磁盘I/O等待率高（await持续高） |
| 入口组 | EP-DIO |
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
  - `work_mem` = `64MB`
  - `shared_buffers` = `16GB`
  - `maintenance_work_mem` = `2GB`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| B1-RC-05 | RC | 索引长期未REINDEX维护 | root_cause |
| OB-008 | OB | 索引bloat ratio过高 | intermediate |
| OB-001 | OB | 全表扫描（Seq Scan） | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | intermediate |
| OB-018 | OB | pg_stat_activity显示大量active查询 | intermediate |
| OB-028 | OB | 磁盘I/O等待率高（await持续高） | surface |

### 因果边

- **B1-RC-05** → **OB-008**: 由于长期未对索引进行REINDEX维护，索引页内存在大量死元组和空间碎片，导致索引物理膨胀，索引扫描效率急剧下降，索引大小与有效数据量之比（bloat ratio）显著升高。
- **OB-008** → **OB-001**: 索引严重膨胀后，优化器估算的索引扫描成本变得极高（因为需要读取的物理页数远超实际有效数据页），导致优化器错误地放弃了低效的索引扫描，转而选择成本看似更低的全表扫描（Seq Scan）。
- **OB-001** → **OB-004**: 原本可以通过高效索引定位少量数据的查询，现在被迫进行全表扫描，需要读取整个表的所有数据页，导致单个查询的响应时间（RT）从毫秒级飙升至秒级甚至分钟级。
- **OB-004** → **OB-018**: 大量慢查询（全表扫描）长时间运行不结束，持续占用数据库连接和后台进程，导致`pg_stat_activity`视图中`state='active'`的会话数持续处于高位，系统并发处理能力下降。
- **OB-018** → **OB-028**: 大量并发的全表扫描操作产生密集的随机I/O读请求，远超存储子系统的处理能力，导致I/O队列深度增加，磁盘`await`时间（I/O等待时间）持续处于高位，表现为磁盘I/O饱和。

## 误导假设

### 假设 1: B1-RC-01 — 缺少必要索引

- 支持该假设的 OB: OB-001, OB-004
- 排除证据: DBA通过`\d+`命令检查表结构，确认相关查询字段上已存在索引。进一步使用`EXPLAIN (ANALYZE, BUFFERS)`分析慢查询，发现执行计划中确实显示了索引名称，但优化器估算的索引扫描行数和成本异常高，最终选择了全表扫描。这表明索引存在，但可能因内部结构问题（如膨胀）导致其未被有效使用，从而排除了'缺少索引'的假设。

## 诊断过程

### 告警触发 [T+0m]

监控平台触发磁盘I/O等待时间（await）持续超过100ms的告警，对应数据库主节点（Primary）的数据盘。同时，业务侧反馈多个核心交易查询响应缓慢，部分页面超时。

**观察到的现象**: OB-028

### 排查过程 [T+10m]

DBA登录主库，首先检查系统负载和活动会话。发现CPU使用率尚可，但大量会话处于活跃状态。使用iostat确认磁盘await指标与告警一致。初步怀疑是大量慢查询导致。

**观察到的现象**: OB-018, OB-028

**执行的命令**:

```sql
gsql -d postgres -c "SELECT pid, query_start, state, query FROM pg_stat_activity WHERE state='active' AND backend_type='client backend' ORDER BY query_start LIMIT 20;"
```

```sql
iostat -x 1 5
```

**关键发现**: `pg_stat_activity`显示超过50个活跃会话，执行的SQL多为针对`t_order`表的条件查询。iostat显示数据盘util接近100%，await在150ms左右徘徊。

**考虑的假设**: B1-RC-01, B1-RC-05
**排除的假设**: B1-RC-01 (通过检查表索引和EXPLAIN分析排除)

### 根因确认 [T+30m]

针对一个典型的慢查询进行深入分析，发现其执行计划异常。检查该查询所用索引的健康状况，发现索引膨胀率极高。

**确认根因**: B1-RC-05
**证据**: 1. 执行`EXPLAIN (ANALYZE, BUFFERS) SELECT * FROM t_order WHERE user_id = 12345 AND create_date > '2024-01-01';`，计划显示优化器估算通过索引`idx_order_user_date`扫描需要返回约50万行（成本极高），因此选择了全表扫描（Seq Scan），实际执行时间长达8秒。
2. 检查索引膨胀率：`SELECT schemaname, tablename, indexname, pg_relation_size(indexrelid::regclass) as index_size, pg_stat_get_live_tuples(relid) as live_tuples FROM pg_stat_user_indexes WHERE indexrelname = 'idx_order_user_date';` 发现该索引大小高达15GB。
3. 使用社区工具估算bloat：`SELECT bloat_ratio FROM dbe_perf.get_index_bloat_estimation WHERE schemaname='public' AND tablename='t_order' AND indexname='idx_order_user_date';` 结果显示bloat ratio超过75%。确认该索引自创建以来从未进行过REINDEX维护，长期的高频更新删除操作导致索引内部结构严重碎片化。

### 修复措施

在业务低峰期，对膨胀的索引执行REINDEX操作，并考虑建立定期的索引维护任务。

**修复操作**:

- 在维护窗口，使用`REINDEX INDEX CONCURRENTLY public.idx_order_user_date;`在线重建索引（openGauss 5.0支持）。
- 监控重建后索引大小降至4GB。
- 将索引健康度检查（通过`dbe_perf.get_index_bloat_estimation`）纳入日常巡检，对膨胀率超过30%的索引制定自动或手动的REINDEX计划。
