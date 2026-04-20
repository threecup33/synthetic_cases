# Hint失效引发全表扫描风暴导致磁盘I/O饱和

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `B1-RC-12_EP-DIO_L3` |
| 生成模式 | direct |
| 根因 | B1-RC-12 — Hint或Plan guide失效 |
| 表象入口 | OB-028 — 磁盘I/O等待率高（await持续高） |
| 入口组 | EP-DIO |
| 复杂度等级 | L2 (score=7) |
| 链路深度 | 4 |
| 涉及 OB 数 | 5 |
| 误导假设数 | 1 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 主备
- 节点数: 3
- 数据库版本: openGauss 5.0.0
- 关键配置:
  - `plan_mode_seed` = `0`
  - `enable_hint` = `on`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| B1-RC-12 | RC | Hint或Plan guide失效 | root_cause |
| OB-003 | OB | 执行计划发生突变 | intermediate |
| OB-001 | OB | 全表扫描（Seq Scan） | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | intermediate |
| OB-018 | OB | pg_stat_activity显示大量active查询 | intermediate |
| OB-028 | OB | 磁盘I/O等待率高（await持续高） | surface |

### 因果边

- **B1-RC-12** → **OB-003**: 由于Hint失效，优化器不再遵循强制索引扫描的指令，转而根据统计信息生成了新的执行计划，导致计划突变。
- **OB-003** → **OB-001**: 新的执行计划放弃了原本高效的索引扫描，选择了对整张大表进行全表扫描。
- **OB-001** → **OB-004**: 全表扫描需要读取大量数据页，导致单个查询的响应时间从毫秒级骤增至分钟级。
- **OB-004** → **OB-018**: 大量并发执行的慢查询（全表扫描）长时间处于active状态，无法快速完成，导致pg_stat_activity中积压了大量运行中的会话。
- **OB-018** → **OB-028**: 大量并发全表扫描操作同时向磁盘发起大量随机I/O请求，远超磁盘处理能力，导致I/O队列堆积，磁盘await指标持续飙高。

## 误导假设

### 假设 1: B1-RC-01 — 缺少必要索引

- 支持该假设的 OB: OB-001, OB-004
- 排除证据: DBA通过gsql连接数据库，使用`\d+ table_name`命令检查表结构，确认目标列上存在一个名为`idx_order_date`的BTREE索引。进一步使用`SELECT * FROM dbe_perf.statement_history WHERE query LIKE '%table_name%' ORDER BY start_time DESC LIMIT 10;`查看历史执行计划，发现故障前该查询一直使用`idx_order_date`索引进行扫描，性能良好。因此，索引是存在的，并非缺失。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发磁盘I/O await持续超过100ms的告警，告警对象为主数据库节点。同时，业务侧反馈核心订单查询接口响应时间从平均50ms飙升至超过30秒，大量请求超时。

**观察到的现象**: OB-028, OB-004

### 排查过程 [T+5m]

DBA登录主库节点，首先使用`iostat -x 1`确认磁盘await指标持续在150ms以上，%util接近100%。随后通过gsql连接数据库，查询当前活动会话。

**观察到的现象**: OB-018, OB-005

**执行的命令**:

```sql
iostat -x 1
```

```sql
gsql -d postgres -c "SELECT datname, usename, application_name, state, query FROM pg_stat_activity WHERE state='active' ORDER BY query_start;"
```

```sql
gsql -d postgres -c "SELECT pg_sleep(0.1);\watch 1"
```

**关键发现**: 发现大量活跃会话（约50个）都在执行同一条SQL：`SELECT * FROM orders WHERE order_date > $1 AND order_date < $2 /*+ indexscan(orders idx_order_date) */`。这些会话状态均为‘active’，且已运行数分钟。初步判断是大量慢查询并发导致I/O瓶颈。

**考虑的假设**: B1-RC-01, B1-RC-12
**排除的假设**: B1-RC-01 (通过检查确认索引存在，历史执行计划曾使用该索引)

### 根因确认 [T+25m]

为了探究为何SQL没有使用索引，DBA获取了其中一个会话的详细执行计划。同时，检查了数据库的Hint相关配置和可能的干扰因素。

**执行的命令**:

```sql
gsql -d postgres -c "EXPLAIN (ANALYZE, BUFFERS) SELECT * FROM orders WHERE order_date > '2023-01-01' AND order_date < '2023-01-02' /*+ indexscan(orders idx_order_date) */;"
```

```sql
gsql -d postgres -c "SHOW enable_hint;"
```

```sql
gsql -d postgres -c "SHOW plan_mode_seed;"
```

```sql
gsql -d postgres -c "SELECT schemaname, tablename, attname, n_distinct, correlation FROM pg_stats WHERE tablename='orders' AND attname='order_date';"
```

```sql
gsql -d postgres -c "SELECT * FROM dbe_perf.statement_history WHERE query LIKE '%orders%' AND query LIKE '%idx_order_date%' ORDER BY start_time DESC LIMIT 5;"
```

**确认根因**: B1-RC-12
**证据**: 1. `EXPLAIN`结果显示，当前执行计划为`Seq Scan on orders`，完全忽略了Hint中的`indexscan`指令。2. `enable_hint`参数为on，说明Hint功能已开启。3. 关键发现：`plan_mode_seed`参数被设置为`0`（默认值为-1）。查阅文档得知，当`plan_mode_seed`设置为非负整数时，优化器会进入‘计划测试模式’，此模式下Hint会被强制忽略，以便测试不同执行计划。4. 对比`dbe_perf.statement_history`，发现在`plan_mode_seed`被修改前，该SQL一直使用`Index Scan using idx_order_date`。因此，根因是`plan_mode_seed`参数被误设，导致Hint失效，执行计划突变为全表扫描。

### 修复措施

立即修改`plan_mode_seed`参数恢复Hint功能，并终止部分阻塞的慢查询以快速恢复业务。

**修复操作**:

- 使用gsql执行：`ALTER SYSTEM SET plan_mode_seed TO -1;`
- `SELECT pg_reload_conf();` 使参数生效
- `SELECT pg_terminate_backend(pid) FROM pg_stat_activity WHERE query LIKE '%orders WHERE order_date%' AND state='active' AND pid <> pg_backend_pid() LIMIT 20;` 终止部分最老的慢查询会话以缓解I/O压力
- 通知业务方检查近期是否有运维操作修改了此参数
