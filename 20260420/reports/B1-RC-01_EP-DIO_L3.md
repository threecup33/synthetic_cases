# 订单查询全表扫描引发磁盘I/O风暴

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `B1-RC-01_EP-DIO_L3` |
| 生成模式 | direct |
| 根因 | B1-RC-01 — 缺少必要索引 |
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
  - `work_mem` = `4MB`
  - `shared_buffers` = `16GB`
  - `max_connections` = `1000`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| B1-RC-01 | RC | 缺少必要索引 | root_cause |
| OB-001 | OB | 全表扫描（Seq Scan） | intermediate |
| OB-002 | OB | 磁盘排序/Hash溢出（temp files生成） | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | intermediate |
| OB-018 | OB | pg_stat_activity显示大量active查询 | intermediate |
| OB-028 | OB | 磁盘I/O等待率高（await持续高） | surface |

### 因果边

- **B1-RC-01** → **OB-001**: 由于缺少针对高频查询条件（如`user_id`和`create_time`）的索引，优化器无法选择索引扫描，只能选择全表扫描来定位数据。
- **OB-001** → **OB-002**: 全表扫描产生大量中间结果集，当并发执行时，每个会话的`work_mem`不足以容纳排序或Hash操作，导致大量临时文件写入磁盘的`temp_files`目录。
- **OB-002** → **OB-004**: 大量磁盘I/O操作（读取数据页和写入临时文件）导致单个查询的响应时间显著增加，从毫秒级上升到秒级甚至分钟级。
- **OB-004** → **OB-018**: 查询响应时间变慢，导致每个查询占用数据库连接的时间变长，新的查询请求持续到达，使得`pg_stat_activity`中长时间处于`active`状态的查询会话堆积。
- **OB-018** → **OB-028**: 大量并发的慢查询（全表扫描+磁盘排序）同时向存储系统发起密集的随机读和顺序写I/O请求，远超磁盘处理能力，导致I/O队列堆积，`await`时间持续处于高位。

## 误导假设

### 假设 1: B1-RC-02 — autoanalyze被禁用或阈值过高致analyze长期未执行

- 支持该假设的 OB: OB-001, OB-004
- 排除证据: DBA通过`gsql`连接数据库，查询`pg_stat_all_tables`视图，发现关键业务表`t_order`的`last_analyze`和`last_autoanalyze`时间均在1小时内，且`n_mod_since_analyze`值很小。同时，检查`postgresql.conf`确认`autovacuum_analyze_threshold`和`autovacuum_analyze_scale_factor`配置合理，`autovacuum`进程状态正常。这排除了统计信息滞后的假设。

## 诊断过程

### 告警触发 [T+0m]

监控平台触发告警，显示数据库主节点数据盘I/O等待时间（await）持续超过200ms，接近阈值500ms。同时，业务侧反馈订单查询接口响应时间从平均50ms飙升到5秒以上，部分请求超时。

**观察到的现象**: OB-028, OB-004

### 排查过程 [T+5m]

DBA登录主节点，首先使用`iostat -x 1`确认磁盘`await`指标异常高，`%util`接近100%。随后通过`gsql`连接数据库，查询当前活动会话。

**观察到的现象**: OB-018

**执行的命令**:

```sql
iostat -x 1
```

```sql
gsql -d postgres -c "SELECT pid, query, state, wait_event_type, wait_event FROM dbe_perf.session_stat_activity WHERE state='active' AND query NOT LIKE '%dbe_perf%' LIMIT 10;"
```

**关键发现**: 发现大量会话正在执行类似的`SELECT * FROM t_order WHERE user_id=? AND create_time>? ORDER BY order_id DESC LIMIT 20;`查询，且状态为`active`，等待事件多为`DataFileRead`。

**考虑的假设**: B1-RC-01, B1-RC-02
**排除的假设**: B1-RC-02 (通过检查统计信息更新时间和配置排除)

### 根因确认 [T+15m]

针对堆积的慢查询，DBA获取其查询计划进行分析，并检查相关表结构。

**执行的命令**:

```sql
gsql -d postgres -c "EXPLAIN (ANALYZE, BUFFERS) SELECT * FROM t_order WHERE user_id=12345 AND create_time>'2024-10-01' ORDER BY order_id DESC LIMIT 20;"
```

```sql
gsql -d postgres -c "\d+ t_order"
```

```sql
gsql -d postgres -c "SELECT schemaname, tablename, last_analyze, last_autoanalyze, n_mod_since_analyze FROM pg_stat_all_tables WHERE tablename = 't_order';"
```

**确认根因**: B1-RC-01
**证据**: 查询计划显示对`t_order`表（约5亿行）进行了`Seq Scan`（全表扫描），并在排序步骤产生了`Disk`类型的`Sort`，消耗了大量I/O。表结构显示，该表仅在`order_id`上有主键索引，而高频查询条件`user_id`和`create_time`上没有任何索引。统计信息更新正常，排除了B1-RC-02。根因为缺少复合索引`(user_id, create_time, order_id)`。

### 修复措施

在业务低峰期创建缺失的索引，并观察效果。

**修复操作**:

- 在业务低峰期（凌晨2点），使用`gsql`执行`CREATE INDEX CONCURRENTLY idx_t_order_user_time ON t_order(user_id, create_time DESC, order_id DESC);`
- 索引创建完成后，验证关键查询计划已变为`Index Scan using idx_t_order_user_time`，且不再产生`Disk Sort`。
- 次日业务高峰期间监控显示，磁盘`await`恢复正常（<20ms），订单查询接口响应时间恢复至平均30ms。
