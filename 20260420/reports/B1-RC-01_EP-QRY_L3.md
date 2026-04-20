# 订单查询因缺少复合索引引发全表扫描，导致系统负载飙升与响应时间恶化

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `B1-RC-01_EP-QRY_L3` |
| 生成模式 | direct |
| 根因 | B1-RC-01 — 缺少必要索引 |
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
  - `shared_buffers` = `8GB`
  - `work_mem` = `64MB`
  - `max_connections` = `1000`
  - `autovacuum` = `on`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| B1-RC-01 | RC | 缺少必要索引 | root_cause |
| OB-001 | OB | 全表扫描（Seq Scan） | intermediate |
| OB-028 | OB | 磁盘I/O等待率高（await持续高） | intermediate |
| OB-016 | OB | CPU使用率持续超过90% | intermediate |
| OB-017 | OB | load average超过CPU核数 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | surface |

### 因果边

- **B1-RC-01** → **OB-001**: 由于缺少针对查询条件（`user_id`和`create_time`）的复合索引，优化器无法选择索引扫描，只能对`order_tbl`大表进行全表扫描以定位符合条件的行。
- **OB-001** → **OB-028**: 全表扫描需要从磁盘顺序读取大量数据页（8GB表），导致磁盘I/O请求队列积压，`iostat`命令显示磁盘`await`（平均I/O等待时间）指标持续超过100ms。
- **OB-028** → **OB-016**: 高I/O等待导致大量进程处于`D`（不可中断睡眠）状态，CPU空闲时间减少。同时，从磁盘读取的大量数据需要在内存中进行过滤和计算，进一步推高了CPU使用率，`top`命令显示`gaussdb`进程CPU使用率持续超过90%。
- **OB-016** → **OB-017**: 高CPU使用率意味着大量进程在等待CPU时间片，导致运行队列长度增加。`uptime`命令显示系统1分钟、5分钟、15分钟平均负载（load average）均超过服务器CPU物理核心数（16核）。
- **OB-017** → **OB-004**: 高系统负载和CPU争抢导致每个查询语句获取CPU时间片的间隔变长，同时I/O等待时间增加，使得原本应在毫秒级返回的查询，其响应时间（从客户端发送到收到最后字节）升高至数十秒，触发应用超时告警。

## 误导假设

### 假设 1: B1-RC-02 — autoanalyze被禁用或阈值过高致analyze长期未执行

- 支持该假设的 OB: OB-001
- 排除证据: 通过`gsql`连接数据库，查询`pg_stat_all_tables`视图，确认`order_tbl`表的`last_analyze`和`last_autoanalyze`时间均在1小时内，且`n_mod_since_analyze`（自上次analyze后的修改行数）远小于`autovacuum_analyze_threshold`（默认为50）加上`autovacuum_analyze_scale_factor`（默认为0.1）乘以表大小的计算结果，说明统计信息是新鲜且自动更新的。同时检查`postgresql.conf`确认`autovacuum`和`track_counts`参数均为`on`。

## 诊断过程

### 告警触发 [T+0m]

DBA收到应用监控告警，核心业务‘用户订单查询’接口平均响应时间从平时的50ms飙升至15秒，大量请求超时，用户投诉激增。通过应用日志定位到超时的SQL语句ID。

**观察到的现象**: OB-004

### 排查过程 [T+5m]

DBA首先登录主库，使用`gsql`检查数据库整体状态和慢查询。发现系统负载极高，大量会话处于‘active’状态。

**观察到的现象**: OB-005, OB-016, OB-017, OB-028

**执行的命令**:

```sql
gsql -d postgres -c "SELECT pid, query_start, state, query FROM pg_stat_activity WHERE state='active' AND query LIKE '%order_tbl%' ORDER BY query_start DESC LIMIT 10;"
```

```sql
gsql -d postgres -c "SELECT schemaname, relname, last_autoanalyze, n_mod_since_analyze FROM pg_stat_all_tables WHERE relname = 'order_tbl';"
```

```sql
top -b -n 1 | head -20
```

```sql
uptime
```

```sql
iostat -x 1 5
```

**关键发现**: 1. `pg_stat_activity`显示多个会话长时间执行同一条查询：`SELECT * FROM order_tbl WHERE user_id = $1 AND create_time > $2 ORDER BY create_time DESC LIMIT 100;`，状态为‘active’。2. `top`显示`gaussdb`进程CPU使用率95%。3. `uptime`显示load average为25, 22, 18（CPU为16核）。4. `iostat`显示数据盘`await`持续在120ms左右。5. `pg_stat_all_tables`显示`order_tbl`表统计信息最近1小时刚更新过。

**考虑的假设**: B1-RC-02, B1-RC-01
**排除的假设**: B1-RC-02 (统计信息过时) — 证据：`last_autoanalyze`时间很近，`n_mod_since_analyze`值很小，且`autovacuum`参数已开启。

### 根因确认 [T+15m]

排除统计信息问题后，DBA分析该慢查询的执行计划，以确定性能瓶颈的根本原因。

**确认根因**: B1-RC-01
**证据**: 使用`gsql`的`EXPLAIN (ANALYZE, BUFFERS)`命令分析问题SQL。执行计划显示对`order_tbl`表（约8GB，1亿行）进行了`Seq Scan`（全表扫描），过滤条件`user_id`和`create_time`。计划中`Rows Removed by Filter: 99999900`表明过滤掉了绝大部分行，效率极低。进一步检查`order_tbl`表索引：`\d+ order_tbl` 显示仅有主键`id`上的索引，没有在`(user_id, create_time)`上的复合索引。这证实了由于缺少必要索引，优化器被迫选择全表扫描。

### 修复措施

为缺失的查询条件创建复合索引，并观察系统恢复情况。

**修复操作**:

- 在业务低峰期，使用`gsql`执行：`CREATE INDEX CONCURRENTLY idx_order_user_time ON order_tbl(user_id, create_time DESC);`
- 索引创建完成后，再次执行`EXPLAIN`验证新查询计划已使用索引扫描（Index Scan using idx_order_user_time）。
- 观察应用监控，订单查询接口响应时间恢复至正常水平（<100ms），系统CPU使用率和load average逐渐回落。
