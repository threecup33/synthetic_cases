# 因autovacuum配置不当致统计信息滞后引发全表扫描与CPU/I/O过载

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `B1-RC-03_EP-QRY_L3` |
| 生成模式 | direct |
| 根因 | B1-RC-03 — autovacuum被禁用或配置不当 |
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
  - `autovacuum` = `off`
  - `autovacuum_naptime` = `300s`
  - `autovacuum_analyze_threshold` = `1000`
  - `maintenance_work_mem` = `64MB`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| B1-RC-03 | RC | autovacuum被禁用或配置不当 | root_cause |
| OB-006 | OB | 统计信息严重滞后 | intermediate |
| OB-001 | OB | 全表扫描（Seq Scan） | intermediate |
| OB-028 | OB | 磁盘I/O等待率高（await持续高） | intermediate |
| OB-016 | OB | CPU使用率持续超过90% | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | surface |

### 因果边

- **B1-RC-03** → **OB-006**: autovacuum进程负责自动执行ANALYZE以更新统计信息。当autovacuum被禁用或配置不当（如autovacuum_naptime过长、autovacuum_analyze_threshold过高）时，ANALYZE操作无法及时触发，导致表的统计信息（如行数、数据分布）严重滞后于真实数据。
- **OB-006** → **OB-001**: 优化器依赖准确的统计信息来生成高效的执行计划。当统计信息严重滞后时，优化器会错误地低估表的大小或误判数据分布，从而选择成本更低的顺序扫描（Seq Scan）而非索引扫描，导致大量全表扫描。
- **OB-001** → **OB-028**: 大量并发查询执行全表扫描，需要从磁盘读取大量数据页。这导致磁盘I/O请求队列迅速增长，I/O等待时间（await）持续升高，存储读写延迟突增。
- **OB-028** → **OB-016**: 高I/O等待导致大量进程处于D状态（不可中断睡眠），CPU空闲时间减少。同时，当数据从磁盘读入后，CPU需要处理这些数据（如过滤、聚合），高并发全表扫描进一步加剧了CPU的计算负载，使得CPU使用率持续超过90%。
- **OB-016** → **OB-004**: CPU资源成为瓶颈，查询任务在CPU上排队等待执行。同时，高I/O等待也延长了数据获取时间。CPU争抢和I/O延迟共同作用，导致单个查询的响应时间显著升高，应用出现超时。

## 误导假设

### 假设 1: B1-RC-01 — 缺少必要索引

- 支持该假设的 OB: OB-001
- 排除证据: DBA通过gsql连接到数据库，使用`\d+`命令检查了响应慢的核心业务表，发现相关查询字段上已存在B-tree索引。进一步使用`EXPLAIN (ANALYZE, BUFFERS)`分析慢查询，发现执行计划中确实显示了索引的存在，但优化器估算的返回行数极低（例如估算100行，实际扫描1000万行），因此选择了全表扫描。这表明问题根源不是缺少索引，而是优化器基于错误的统计信息做出了错误的计划选择。

## 诊断过程

### 告警触发 [T+0m]

DBA收到应用团队告警，多个核心业务查询响应时间从平时的毫秒级飙升到数十秒，部分请求超时，用户投诉系统卡顿。通过监控系统查看，数据库主节点查询平均响应时间曲线出现陡峭上升。

**观察到的现象**: OB-004

### 排查过程 [T+10m]

DBA首先登录主库，使用gsql检查当前活跃会话和资源使用情况。

**观察到的现象**: OB-016, OB-028, OB-018

**执行的命令**:

```sql
gsql -d postgres -c "SELECT pid, query, state, wait_event_type, wait_event FROM dbe_perf.session WHERE state='active' ORDER BY query_start LIMIT 10;"
```

```sql
gsql -d postgres -c "SELECT * FROM dbe_perf.statement WHERE query like '%核心业务表%' ORDER BY total_time DESC LIMIT 5;"
```

```sql
top -c -p $(head -1 /proc/$(head -1 /opt/gaussdb/data/postmaster.pid)/task/../stat | awk '{print $4}')
```

```sql
iostat -x 1 5
```

**关键发现**: 发现大量活跃会话执行相同的业务查询，状态为‘active’。`dbe_perf.statement`视图显示这些查询总耗时极高。操作系统层面，数据库进程CPU使用率持续在95%以上，`iostat`显示数据盘`await`指标持续超过100ms，util接近100%。

**考虑的假设**: B1-RC-01, B1-RC-03, B1-RC-10
**排除的假设**: B1-RC-01 (通过检查表索引和执行计划排除), B1-RC-10 (通过`gsql -c \"SELECT count(*) FROM dbe_perf.session;\"`发现连接数未超过max_connections，且线程池队列无积压)

### 根因确认 [T+25m]

DBA深入分析执行计划，并检查数据库维护相关配置。

**执行的命令**:

```sql
gsql -d postgres -c "EXPLAIN (ANALYZE, BUFFERS) SELECT * FROM core_business_table WHERE biz_date > '2023-10-01';"
```

```sql
gsql -d postgres -c "SELECT schemaname, relname, n_live_tup, n_dead_tup, last_autovacuum, last_autoanalyze FROM pg_stat_user_tables WHERE relname = 'core_business_table';"
```

```sql
gsql -d postgres -c "SHOW autovacuum;"
```

```sql
gsql -d postgres -c "SHOW autovacuum_analyze_threshold;"
```

```sql
gsql -d postgres -c "SHOW autovacuum_naptime;"
```

```sql
cat /opt/gaussdb/data/postgresql.conf | grep -E "^(autovacuum|track_counts)"
```

**确认根因**: B1-RC-03
**证据**: 1. `EXPLAIN`显示执行计划为`Seq Scan`，优化器估算行数仅为500，但`ANALYZE`实际返回行数为1,200,000。
2. `pg_stat_user_tables`显示目标表`last_autoanalyze`时间为两周前，而该表每日有大量增量更新，`n_dead_tup`比例不高但`n_live_tup`已增长数倍。
3. 关键发现：`SHOW autovacuum;`返回`off`。检查`postgresql.conf`，发现参数`autovacuum = off`，且`autovacuum_analyze_threshold`被设置为一个非常大的值（1000），`autovacuum_naptime`为300秒。这表明autovacuum功能被完全禁用，导致无法自动触发ANALYZE来更新统计信息。

### 修复措施

临时恢复业务并修正配置。

**修复操作**:

- 1. 在业务低峰期，对核心大表手动执行ANALYZE：`gsql -d postgres -c \"ANALYZE VERBOSE core_business_table;\"`。
- 2. 观察手动ANALYZE后，相关查询执行计划立即变更为索引扫描，响应时间恢复正常。
- 3. 修改数据库配置文件`postgresql.conf`，启用autovacuum并调整参数：`autovacuum = on`, `autovacuum_naptime = 1min`, `autovacuum_analyze_threshold = 50`。
- 4. 使用`gs_ctl reload`重载配置，使新参数生效。
- 5. 建立监控，对`pg_stat_user_tables`中的`last_autoanalyze`时间进行定期巡检。
