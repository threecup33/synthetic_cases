# 绑定变量偏斜引发大量低效索引扫描，导致磁盘I/O等待率飙升

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `B1-RC-13_EP-DIO_L1` |
| 生成模式 | direct |
| 根因 | B1-RC-13 — 绑定变量偏斜（bind peeking） |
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
  - `shared_buffers` = `32GB`
  - `work_mem` = `64MB`
  - `max_connections` = `1000`
  - `enable_auto_analyze` = `on`
  - `plan_cache_mode` = `auto`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| B1-RC-13 | RC | 绑定变量偏斜（bind peeking） | root_cause |
| OB-001 | OB | 全表扫描（Seq Scan） | intermediate |
| OB-028 | OB | 磁盘I/O等待率高（await持续高） | surface |

### 因果边

- **B1-RC-13** → **OB-001**: 绑定变量偏斜导致优化器基于首次传入的变量值（如高选择性值）生成了索引扫描计划，并缓存该计划。当后续传入低选择性变量值时，仍使用缓存的计划，导致本应使用全表扫描的查询错误地使用了低效的索引扫描，进而退化为大量随机I/O，其效果等同于全表扫描，但性能更差。
- **OB-001** → **OB-028**: 大量并发查询错误地执行低效的索引扫描（退化为大量随机I/O）或被迫进行全表扫描，导致磁盘I/O请求队列积压，iostat显示await（平均I/O等待时间）指标持续处于高位。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发磁盘I/O延迟告警。登录主机使用iostat检查，发现数据库数据盘（/dev/sdb）的await指标持续在100ms以上，远高于正常基线（<10ms）。数据库整体响应时间变慢，应用端开始报超时错误。

**观察到的现象**: OB-028

### 排查过程 [T+10m]

首先怀疑是存储硬件问题或并发写入压力过大。检查后台进程和WAL写入情况。

**观察到的现象**: OB-004, OB-005

**执行的命令**:

```sql
iostat -x 1
```

```sql
gsql -d postgres -c "SELECT pid, query, state FROM dbe_perf.session_stat WHERE state='active' AND query NOT LIKE '%dbe_perf%' LIMIT 10;"
```

```sql
gsql -d postgres -c "SELECT * FROM dbe_perf.wait_events WHERE wait_status='waiting' AND wait_event LIKE '%IO%';"
```

**关键发现**: iostat显示await高但%util并未达到100%，排除硬件带宽瓶颈。wait_events视图显示大量会话在等待DataFileRead。活动会话中大量执行相似的SELECT语句，查询条件为`WHERE status = $1`。

**考虑的假设**: C4-RC-01, C4-RC-02
**排除的假设**: C, 4, -, R, C, -, 0, 1, （, 随, 机, 读, 负, 载, 突, 增, ）, ：, 检, 查, p, g, _, s, t, a, t, _, s, t, a, t, e, m, e, n, t, s, 未, 发, 现, 新, 的, 高, 频, 查, 询, 模, 式, 。, C, 4, -, R, C, -, 0, 2, （, c, h, e, c, k, p, o, i, n, t, 影, 响, ）, ：, 检, 查, p, g, _, s, t, a, t, _, b, g, w, r, i, t, e, r, ，, c, h, e, c, k, p, o, i, n, t, 写, 入, 频, 率, 正, 常, ，, 且, 告, 警, 时, 间, 点, 与, c, h, e, c, k, p, o, i, n, t, 周, 期, 不, 匹, 配, 。

### 根因确认 [T+30m]

聚焦于高频的`WHERE status = $1`查询。分析其执行计划缓存和实际执行情况。

**确认根因**: B1-RC-13
**证据**: 1. 使用gsql提取该语句的缓存计划：`gsql -d mydb -c "EXPLAIN (ANALYZE, BUFFERS) SELECT * FROM orders WHERE status = 'shipped';"` 显示使用了索引扫描。
2. 查询表`orders`中`status`列的分布：`SELECT status, count(*) FROM orders GROUP BY status;` 发现'shipped'占比仅1%，而'pending'占比70%。
3. 清空计划缓存后，使用'pending'值执行：`gsql -d mydb -c "EXPLAIN (ANALYZE, BUFFERS) SELECT * FROM orders WHERE status = 'pending';"` 显示优化器选择了全表扫描，且代价更低。
4. 检查pg_plan_cache视图，确认该预备语句仅缓存了一个计划（基于首次执行的'shipped'值生成）。当应用传入'pending'值时，仍强制使用索引扫描，导致对70%的数据进行低效的索引随机读取，产生大量I/O等待。这符合绑定变量偏斜（bind peeking）的特征。

### 修复措施

解决绑定变量导致的计划选择错误。

**修复操作**:

- 短期：在应用层对`status='pending'`的查询使用独立的、不带绑定变量的SQL文本，或使用Hint强制全表扫描。
- 长期：评估并调整数据库参数`plan_cache_mode`。对于数据分布极不均匀的列，考虑使用`plan_cache_mode = 'force_custom_plan'`，让优化器每次都为该语句生成定制计划，但会增加CPU开销。
- 在业务低峰期，对受影响的预备语句执行`DEALLOCATE ALL;`以清空所有缓存计划，让后续执行重新进行绑定变量窥视。
