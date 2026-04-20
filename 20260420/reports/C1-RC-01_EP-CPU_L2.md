# 高并发报表查询引发全表扫描导致CPU持续饱和

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `C1-RC-01_EP-CPU_L2` |
| 生成模式 | direct |
| 根因 | C1-RC-01 — 大量并发全表扫描 |
| 表象入口 | OB-016 — CPU使用率持续超过90% |
| 入口组 | EP-CPU |
| 复杂度等级 | L1 (score=4) |
| 链路深度 | 3 |
| 涉及 OB 数 | 3 |
| 误导假设数 | 0 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 主备
- 节点数: 2
- 数据库版本: openGauss 5.0.0
- 关键配置:
  - `max_connections` = `1000`
  - `shared_buffers` = `8GB`
  - `work_mem` = `64MB`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| C1-RC-01 | RC | 大量并发全表扫描 | root_cause |
| OB-001 | OB | 全表扫描（Seq Scan） | intermediate |
| OB-017 | OB | load average超过CPU核数 | intermediate |
| OB-016 | OB | CPU使用率持续超过90% | surface |

### 因果边

- **C1-RC-01** → **OB-001**: 多个应用连接同时执行未经优化的查询，导致数据库优化器选择对多个大表进行全表扫描。全表扫描需要顺序读取表中所有数据页，产生大量I/O和CPU计算请求。
- **OB-001** → **OB-017**: 大量并发全表扫描操作需要顺序读取磁盘数据并进行过滤计算，每个扫描操作都创建一个或多个后端进程/线程，这些进程/线程在CPU上排队等待执行，导致系统负载（load average）急剧上升，超过物理CPU核心数。
- **OB-017** → **OB-016**: 高系统负载意味着大量进程在CPU运行队列中等待。这些全表扫描进程持续消耗CPU周期进行数据页的解码、谓词计算和结果集构建，导致CPU使用率持续处于高位，接近或达到100%。

## 诊断过程

### 告警触发 [T+0m]

监控平台触发CPU使用率告警，显示数据库主节点CPU使用率持续超过95%，持续时间超过15分钟。同时，业务侧反馈多个报表查询响应缓慢。

**观察到的现象**: OB-016

### 排查过程 [T+5m]

登录问题主节点，首先检查系统负载和进程状态，确认CPU高消耗的来源。

**观察到的现象**: OB-017, OB-018

**执行的命令**:

```sql
top -c -u omm
```

```sql
uptime
```

```sql
gsql -d postgres -c "SELECT pid, query_start, state, query FROM dbe_perf.session_statistics WHERE state='active' ORDER BY query_start LIMIT 20;"
```

**关键发现**: 1. `top`命令显示多个`gaussdb`进程CPU占用率合计超过90%。2. `uptime`显示系统1分钟负载为48，远超服务器32个物理核心数。3. `gsql`查询显示有超过30个活跃会话正在执行类似的复杂报表查询。

**考虑的假设**: C1-RC-01, C1-RC-02, C1-RC-03
**排除的假设**: C1-RC-02：活跃查询并非大量短小查询，而是长时间运行的报表查询。, C1-RC-03：检查`pg_stat_activity`和系统进程，未发现autovacuum worker进程占用大量CPU。

### 根因确认 [T+15m]

深入分析正在执行的慢查询，检查其执行计划，确认CPU消耗的根本原因。

**执行的命令**:

```sql
gsql -d postgres -c "SELECT pg_sleep(0.1);" -- 获取一个慢查询的PID，假设为12345
```

```sql
gsql -d postgres -c "SELECT queryid, query, dbname FROM dbe_perf.statement WHERE queryid IN (SELECT queryid FROM dbe_perf.session_statistics WHERE pid=12345);"
```

```sql
gsql -d postgres -c "EXPLAIN (ANALYZE, BUFFERS) <从上面找到的一个典型报表查询SQL>;"
```

**确认根因**: C1-RC-01
**证据**: 对多个活跃会话执行的报表查询进行`EXPLAIN ANALYZE`分析，发现其执行计划中关键的大表关联和过滤步骤均使用了`Seq Scan`（全表扫描），且扫描行数巨大（千万级）。同时，查询`dbe_perf.statement`视图发现，这些高CPU消耗的查询在过去一小时内的执行次数激增，与业务报表定时任务启动时间吻合。确认是大量并发执行的、缺少有效索引的报表查询引发了全表扫描风暴。

### 修复措施

采取紧急限流和长期优化措施。

**修复操作**:

- 1. 紧急措施：通过`gsql`连接数据库，使用`pg_terminate_backend()`函数终止部分非核心业务的报表查询会话，临时降低并发度。
- 2. 优化措施：与开发团队协作，分析高消耗查询语句，在关键过滤字段和关联字段上创建合适的B-tree索引。
- 3. 调度调整：建议业务将报表查询任务错峰执行，避免在业务高峰时段集中触发。
- 4. 配置审视：检查`default_statistics_target`和`autovacuum`相关设置，确保统计信息准确，避免优化器误选全表扫描。
