# 新版本应用触发全表扫描导致存储随机读负载突增与I/O延迟告警

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `C4-RC-01_EP-DIO_L3` |
| 生成模式 | direct |
| 根因 | C4-RC-01 — 随机读负载突增 |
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
  - `shared_buffers` = `32GB`
  - `work_mem` = `64MB`
  - `max_connections` = `1000`
  - `checkpoint_timeout` = `5min`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| C4-RC-01 | RC | 随机读负载突增 | root_cause |
| OB-001 | OB | 全表扫描（Seq Scan） | intermediate |
| OB-031 | OB | 存储读写延迟突增 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | intermediate |
| OB-005 | OB | 语句长时间running无进展 | intermediate |
| OB-028 | OB | 磁盘I/O等待率高（await持续高） | surface |

### 因果边

- **C4-RC-01** → **OB-001**: 业务应用发布新版本，其核心查询因缺少索引而触发全表扫描，导致大量随机I/O请求发往存储层。
- **OB-001** → **OB-031**: 大量并发全表扫描产生海量随机读I/O请求，远超存储设备（如SATA SSD）的IOPS处理能力，导致平均读写延迟（await）急剧上升。
- **OB-031** → **OB-004**: 存储延迟升高直接导致依赖磁盘I/O的查询（包括触发全表扫描的查询和其他正常查询）的执行时间显著增加，表现为查询响应时间（RT）异常升高。
- **OB-004** → **OB-005**: 部分复杂查询因等待I/O响应时间过长，在应用端和数据库活动视图中均显示为长时间处于‘running’状态，但实际进展缓慢。
- **OB-005** → **OB-028**: 大量查询因等待I/O而长时间运行，持续占用数据库连接和线程资源，导致系统整体I/O等待队列增长，OS监控（如iostat）显示磁盘await指标持续处于高位。

## 误导假设

### 假设 1: C4-RC-02 — checkpoint期间full_page_writes致I/O突发

- 支持该假设的 OB: OB-028, OB-029
- 排除证据: 通过查询`dbe_perf.checkpoint`视图，发现最近几次checkpoint的间隔和持续时间均在正常范围内（约5分钟）。同时，检查`pg_stat_bgwriter`视图，`buffers_checkpoint`和`checkpoints_timed`指标未出现异常尖峰。结合`iostat`监控，高I/O等待是持续性的，而非周期性的与checkpoint时间点重合，因此排除了checkpoint导致的I/O突发。

## 诊断过程

### 告警触发 [T+0m]

监控平台触发磁盘I/O等待率（await）持续超过50ms的告警，持续时间超过15分钟。同时，业务侧反馈多个核心交易页面响应缓慢。

**观察到的现象**: OB-028, OB-004

### 排查过程 [T+10m]

DBA登录主库节点，首先检查操作系统和数据库整体状态。使用iostat确认磁盘await指标持续高位，%util接近100%。检查数据库活动会话，发现大量活跃查询。初步怀疑是checkpoint或大量写入导致。

**观察到的现象**: OB-028, OB-018

**执行的命令**:

```sql
iostat -x 1
```

```sql
gsql -c "SELECT count(*) FROM pg_stat_activity WHERE state='active';"
```

```sql
gsql -c "SELECT * FROM dbe_perf.checkpoint ORDER BY ckpt_start_tli, ckpt_start_loc DESC LIMIT 5;"
```

**关键发现**: 1. iostat显示磁盘await持续在80-120ms，%util 95%以上，读请求（rkB/s）异常高。2. 活动会话数超过300。3. 最近checkpoint记录正常，未发现异常密集的checkpoint。

**考虑的假设**: C4-RC-02
**排除的假设**: C4-RC-02 (证据见red_herrings)

### 根因确认 [T+25m]

排除checkpoint因素后，聚焦于高读负载的来源。通过分析`pg_stat_statements`和当前执行计划，定位到数个高消耗的SQL语句。发现这些语句的执行计划都发生了突变，从索引扫描变成了全表扫描。进一步与研发沟通，确认半小时前刚发布了新版本应用。

**执行的命令**:

```sql
gsql -c "SELECT query, calls, total_time, rows, shared_blks_hit, shared_blks_read FROM dbe_perf.statement ORDER BY total_time DESC LIMIT 10;"
```

```sql
gsql -c "EXPLAIN (ANALYZE, BUFFERS) SELECT * FROM order_table WHERE status = 'PENDING' AND create_time > now() - interval '1 day';"
```

```sql
gsql -c "SELECT schemaname, tablename, attname FROM pg_stats WHERE tablename='order_table' AND attname='status';"
```

```sql
ssh app-server "grep 'deploy' /opt/app/logs/application.log | tail -5"
```

**确认根因**: C4-RC-01
**证据**: 1. `pg_stat_statements`显示，几个高`total_time`和`shared_blks_read`的SQL都涉及`order_table`表的查询。2. 对其中一个关键查询执行`EXPLAIN`，显示其执行计划为`Seq Scan on order_table`，过滤条件为`status = 'PENDING'`。3. 检查`pg_stats`发现`status`列上无统计信息（因新版本引入了新的状态值‘PENDING’，而该列此前只有少数几个固定值，统计信息未及时更新，且该列上无索引）。4. 应用日志证实新版本在告警前25分钟完成部署。根因为新版本引入的查询模式（按新状态值过滤）触发了全表扫描，导致随机读负载突增。

### 修复措施

立即采取紧急措施缓解I/O压力，并从根本上解决问题。

**修复操作**:

- 1. 紧急联系研发回滚有问题的应用版本。
- 2. 在业务低峰期，为`order_table`表的`status`列创建索引：`CREATE INDEX idx_order_status ON order_table(status);`。
- 3. 对`order_table`执行手动Analyze以更新统计信息：`ANALYZE VERBOSE order_table;`。
- 4. 建议研发团队将数据库执行计划审查纳入上线流程，并对高频查询字段确保索引覆盖。
