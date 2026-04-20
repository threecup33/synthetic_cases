# 核心业务表缺少索引导致全表扫描，引发CPU和I/O双重压力

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `B1-RC-01_EP-CPU_L2` |
| 生成模式 | direct |
| 根因 | B1-RC-01 — 缺少必要索引 |
| 表象入口 | OB-016 — CPU使用率持续超过90% |
| 入口组 | EP-CPU |
| 复杂度等级 | L2 (score=4) |
| 链路深度 | 3 |
| 涉及 OB 数 | 3 |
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

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| B1-RC-01 | RC | 缺少必要索引 | root_cause |
| OB-001 | OB | 全表扫描（Seq Scan） | intermediate |
| OB-028 | OB | 磁盘I/O等待率高（await持续高） | intermediate |
| OB-016 | OB | CPU使用率持续超过90% | surface |

### 因果边

- **B1-RC-01** → **OB-001**: 由于核心业务表缺少针对高频查询条件的索引，优化器无法生成高效的索引扫描计划，只能选择全表扫描来定位数据。
- **OB-001** → **OB-028**: 全表扫描需要从磁盘读取大量数据页，产生密集的随机I/O操作。当大量并发查询都执行全表扫描时，磁盘I/O队列迅速积压，导致I/O等待时间（await）持续升高。
- **OB-028** → **OB-016**: 高I/O等待导致大量进程处于D状态（不可中断睡眠），CPU空闲时间减少。同时，当数据页最终被读入内存后，数据库进程需要对这些大量数据进行过滤、计算和聚合，消耗大量CPU资源，最终导致CPU使用率持续超过90%。

## 诊断过程

### 告警触发 [T+0m]

监控平台触发CPU使用率告警，显示数据库主节点CPU使用率持续超过95%，load average达到32（服务器为16核）。业务侧反馈多个关键查询响应缓慢。

**观察到的现象**: OB-016, OB-017

### 排查过程 [T+5m]

登录主节点，首先使用操作系统命令和数据库视图检查当前活动会话和资源消耗。

**观察到的现象**: OB-018, OB-028

**执行的命令**:

```sql
top -c -u omm
```

```sql
gsql -d postgres -c "SELECT pid, query_start, state, query FROM dbe_perf.session_stat ORDER BY query_start DESC LIMIT 20;"
```

```sql
gsql -d postgres -c "SELECT datname, pid, usename, application_name, client_addr, state, query FROM pg_stat_activity WHERE state != 'idle' ORDER BY query_start;"
```

**关键发现**: 发现大量活跃会话（state='active'）在执行相似的SELECT语句，查询条件都包含`user_id`和`create_time`字段。这些语句的执行时间都已超过10秒。使用`iostat -x 1`观察磁盘，发现`await`指标持续在100ms以上，%util接近100%。

**考虑的假设**: C1-RC-01, C4-RC-01
**排除的假设**: C1-RC-01（大量并发全表扫描）：CPU高的直接原因确实是全表扫描，但需要找到为什么优化器选择全表扫描。, C4-RC-01（随机读负载突增）：I/O等待高是现象，不是根因，需要找到I/O负载的来源。

### 根因确认 [T+15m]

针对执行缓慢的典型查询，获取其执行计划进行分析。

**确认根因**: B1-RC-01
**证据**: 使用`EXPLAIN (ANALYZE, BUFFERS)`分析一个典型慢查询的执行计划。结果显示，该查询对一张数千万行的大表`t_order`进行了全表扫描（Seq Scan），过滤条件为`WHERE user_id = $1 AND create_time > $2`。检查该表索引：`\d+ t_order` 显示只有主键索引，没有在`(user_id, create_time)`上的复合索引。查询`pg_stat_user_tables`确认该表近期有大量顺序扫描（seq_scan）且扫描行数（seq_tup_read）极高。这证实了由于缺少必要索引，所有相关查询都触发了全表扫描，是引发I/O和CPU压力的根本原因。

### 修复措施

创建缺失的复合索引以消除全表扫描。

**修复操作**:

- 在业务低峰期，使用gsql连接数据库，在`t_order`表上创建索引：`CREATE INDEX CONCURRENTLY idx_order_user_time ON t_order(user_id, create_time);`
- 索引创建完成后，观察监控指标，CPU使用率和磁盘I/O等待迅速下降至正常水平。
- 通知业务方验证查询性能，确认响应时间恢复正常。
- 建立定期索引审查机制，避免类似问题再次发生。
