# 数据库升级后关键查询计划突变引发磁盘I/O风暴

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `B1-RC-14_EP-DIO_L2` |
| 生成模式 | direct |
| 根因 | B1-RC-14 — 优化器跨版本行为变更 |
| 表象入口 | OB-028 — 磁盘I/O等待率高（await持续高） |
| 入口组 | EP-DIO |
| 复杂度等级 | L2 (score=4) |
| 链路深度 | 3 |
| 涉及 OB 数 | 3 |
| 误导假设数 | 0 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 主备
- 节点数: 3
- 数据库版本: GaussDB 6.0
- 关键配置:
  - `work_mem` = `64MB`
  - `shared_buffers` = `32GB`
  - `maintenance_work_mem` = `2GB`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| B1-RC-14 | RC | 优化器跨版本行为变更 | root_cause |
| OB-001 | OB | 全表扫描（Seq Scan） | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | intermediate |
| OB-028 | OB | 磁盘I/O等待率高（await持续高） | surface |

### 因果边

- **B1-RC-14** → **OB-001**: 数据库从5.x版本升级到6.x版本后，优化器对于包含复杂OR条件和函数调用的查询，其成本估算模型发生变更，导致原本使用索引扫描的查询计划被错误估算为全表扫描成本更低，从而生成了全表扫描的执行计划。
- **OB-001** → **OB-004**: 关键业务表数据量巨大（数亿行），全表扫描需要读取大量数据页，导致单个查询的执行时间从毫秒级骤增至分钟级，业务监控显示大量查询响应时间P99指标异常升高。
- **OB-004** → **OB-028**: 大量并发执行的慢查询（全表扫描）持续产生高强度的顺序I/O读请求，远超存储设备的IOPS处理能力，导致I/O队列堆积，操作系统监控显示磁盘await指标持续超过100ms，I/O等待成为系统瓶颈。

## 诊断过程

### 告警触发 [T+0m]

监控平台触发磁盘I/O延迟告警。DBA检查操作系统监控，发现主数据库节点数据盘（/gaussdb/data）的await指标持续在150ms以上，util接近100%，而其他节点正常。业务侧同时反馈多个核心应用接口响应超时。

**观察到的现象**: OB-028

### 排查过程 [T+10m]

DBA登录主节点，首先使用gsql连接数据库，检查当前活跃会话和慢查询。

**观察到的现象**: OB-004, OB-005

**执行的命令**:

```sql
gsql -d postgres -c "SELECT pid, usename, application_name, state, query, now()-query_start as duration FROM dbe_perf.session WHERE state='active' AND now()-query_start > interval '10 seconds' ORDER BY duration DESC;"
```

```sql
iostat -xmt 1
```

**关键发现**: 发现大量长时间运行的活跃会话，执行的SQL语句均为针对同一张大表（`orders`）的查询，且WHERE条件类似。iostat确认磁盘await高企主要由该节点的读请求导致。

**考虑的假设**: B1-RC-01, B1-RC-02, C4-RC-01
**排除的假设**: B1-RC-01（缺少必要索引）：检查表结构发现相关字段存在索引。, B1-RC-02（统计信息滞后）：手动执行`ANALYZE orders;`后问题依旧，且`pg_stat_all_tables`显示该表最近已分析。, C4-RC-01（随机读负载突增）：通过`pg_stat_statements`发现这些慢查询的物理读（shared_blks_read+local_blks_read）异常高，指向全表扫描，而非随机读。

### 根因确认 [T+45m]

DBA对其中一个慢查询获取其执行计划，并与一周前的历史计划（从运维记录中查找）进行对比。

**执行的命令**:

```sql
gsql -d postgres -c "EXPLAIN (ANALYZE, BUFFERS) SELECT * FROM orders WHERE (customer_id = 12345 AND status = 'active') OR (update_time > now() - interval '7 days' AND func_check_eligibility(order_id));"
```

```sql
gsql -d postgres -c "SELECT schemaname, tablename, indexname FROM pg_catalog.pg_indexes WHERE tablename = 'orders';"
```

**确认根因**: B1-RC-14
**证据**: 当前执行计划显示对`orders`表进行了全表扫描（Seq Scan）。而历史记录显示，在升级前（GaussDB 5.0），相同的查询使用了`idx_orders_customer_status`索引进行索引扫描。检查索引完好，统计信息最新。对比升级日志，确认一周前完成了从GaussDB 5.0到6.0的原地升级。根本原因是6.0版本优化器对包含OR条件和自定义函数`func_check_eligibility`的成本估算逻辑变更，错误地低估了全表扫描的成本，导致计划回退。

### 修复措施

由于是优化器行为变更导致的计划回退，采取临时规避与长期优化结合的策略。

**修复操作**:

- 【临时修复】对受影响的查询使用`pg_hint_plan`扩展，在SQL中添加`/*+ IndexScan(orders idx_orders_customer_status) */`提示，强制其使用索引扫描。业务响应时间立即恢复正常，磁盘I/O等待下降。
- 【长期修复】将案例反馈给研发团队。在测试环境评估优化器相关参数（如`enable_seqscan`, `cpu_index_tuple_cost`）的调整是否可全局改善此类查询计划。同时，考虑重构业务查询逻辑，将OR条件拆分为UNION ALL，以提供更稳定的计划选择。
