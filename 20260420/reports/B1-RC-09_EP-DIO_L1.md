# 并行度配置过高引发全表扫描风暴导致磁盘I/O饱和

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `B1-RC-09_EP-DIO_L1` |
| 生成模式 | direct |
| 根因 | B1-RC-09 — 并行查询配置不当 |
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
  - `max_connections` = `1000`
  - `shared_buffers` = `32GB`
  - `work_mem` = `64MB`
  - `max_parallel_workers_per_gather` = `16`
  - `max_parallel_workers` = `64`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| B1-RC-09 | RC | 并行查询配置不当 | root_cause |
| OB-001 | OB | 全表扫描（Seq Scan） | intermediate |
| OB-028 | OB | 磁盘I/O等待率高（await持续高） | surface |

### 因果边

- **B1-RC-09** → **OB-001**: 全局并行度参数 `max_parallel_workers_per_gather` 被设置为一个过高的值（如16），导致优化器为大量本应使用索引扫描的中等规模查询错误地选择了并行全表扫描计划，因为优化器认为并行扫描能更快完成。
- **OB-001** → **OB-028**: 大量并发执行的并行全表扫描操作，每个查询都启动多个工作进程并行读取数据，导致对底层存储产生远超正常水平的、高并发的随机I/O请求，使得磁盘I/O队列深度激增，平均等待时间（await）持续处于高位。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发磁盘I/O延迟告警。DBA登录主机，使用 `iostat -x 1` 命令观察到数据库数据盘（如 `/dev/sdb`）的 `await` 指标持续在 150ms 以上，远高于平时的 5-10ms，`%util` 接近 100%。

**观察到的现象**: OB-028

### 排查过程 [T+5m]

DBA首先怀疑是业务查询负载突增或存在慢查询。使用 gsql 连接数据库，查询当前活跃会话。

**观察到的现象**: OB-001, OB-005

**执行的命令**:

```sql
gsql -d postgres -p 26000 -c "SELECT pid, query, state, wait_event_type, wait_event FROM dbe_perf.session WHERE state='active' LIMIT 20;"
```

```sql
gsql -d postgres -p 26000 -c "SELECT datname, pid, usename, application_name, client_addr, query_start, state, query FROM pg_stat_activity WHERE state='active' AND query NOT LIKE '%pg_stat_activity%' ORDER BY query_start;"
```

**关键发现**: 发现大量（超过50个）活跃查询，其 SQL 模式相似，均为对几个核心业务表的分析型查询，且执行时间都已超过30秒。查询计划显示它们都在进行 `Gather` 操作，其下的子计划是 `Parallel Seq Scan`。

**考虑的假设**: C4-RC-01, B1-RC-01
**排除的假设**: C4-RC-01 (随机读负载突增)：检查表结构，相关查询涉及的字段上存在索引。理论上应走索引扫描，而非随机读突增的表扫描。, B1-RC-01 (缺少必要索引)：使用 `\d+ table_name` 确认相关表在查询条件字段上已建有B-tree索引。

### 根因确认 [T+15m]

DBA深入分析为何优化器放弃索引而选择并行全表扫描。检查数据库的并行查询相关参数，并与历史正常时期的配置进行对比。

**执行的命令**:

```sql
gsql -d postgres -p 26000 -c "SHOW max_parallel_workers_per_gather;"
```

```sql
gsql -d postgres -p 26000 -c "SHOW max_parallel_workers;"
```

```sql
gsql -d postgres -p 26000 -c "EXPLAIN (ANALYZE, BUFFERS) SELECT * FROM large_table WHERE key_column = 'value';"
```

```sql
gsql -d postgres -p 26000 -c "SET max_parallel_workers_per_gather = 0; EXPLAIN (ANALYZE, BUFFERS) SELECT * FROM large_table WHERE key_column = 'value';"
```

**确认根因**: B1-RC-09
**证据**: 参数 `max_parallel_workers_per_gather` 被设置为16（而该主机CPU核数为32）。当将此参数临时设为0（禁用并行）后，同一查询的执行计划立即变为高效的 `Index Scan`，且预估成本和时间大幅下降。这表明过高的并行度配置误导了优化器的成本估算，使其为大量本不适合并行的点查询/范围查询错误地选择了并行全表扫描，从而引发了I/O风暴。

### 修复措施

将并行度参数调整至合理范围，并考虑对特定语句使用Hint或Plan Guide进行干预。

**修复操作**:

- 在线动态调整参数：`gsql -d postgres -p 26000 -c 'ALTER SYSTEM SET max_parallel_workers_per_gather TO 4;'`
- 重载配置：`gsql -d postgres -p 26000 -c 'SELECT pg_reload_conf();'`
- 观察 `iostat` 和活跃会话，确认 `await` 指标迅速下降，活跃的并行全表扫描会话数减少，查询恢复使用索引扫描。
- 制定参数变更流程，避免未来因不当的全局参数调整引发类似问题。
