# 报表系统上线后大量并发分析查询导致主库CPU过载

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `C1-RC-05_EP-QRY_L2` |
| 生成模式 | direct |
| 根因 | C1-RC-05 — 大量复杂排序/聚合并发执行 |
| 表象入口 | OB-004 — 查询响应时间异常升高 |
| 入口组 | EP-QRY |
| 复杂度等级 | L2 (score=5) |
| 链路深度 | 3 |
| 涉及 OB 数 | 3 |
| 误导假设数 | 0 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 主备
- 节点数: 2
- 数据库版本: openGauss 5.0.0
- 关键配置:
  - `max_process_memory` = `32GB`
  - `work_mem` = `64MB`
  - `max_connections` = `1000`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| C1-RC-05 | RC | 大量复杂排序/聚合并发执行 | root_cause |
| OB-016 | OB | CPU使用率持续超过90% | intermediate |
| OB-017 | OB | load average超过CPU核数 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | surface |

### 因果边

- **C1-RC-05** → **OB-016**: 多个查询同时执行包含 ORDER BY、GROUP BY 或窗口函数的复杂操作，这些操作在内存中进行排序和聚合计算，属于 CPU 密集型任务，导致 CPU 使用率持续高位运行。
- **C1-RC-05** → **OB-017**: 大量并发执行的复杂排序/聚合查询产生大量可运行进程，这些进程在 CPU 队列中等待调度，导致系统负载平均值（load average）显著升高，超过 CPU 核心数。
- **OB-016** → **OB-004**: CPU 资源饱和，导致所有正在执行的查询（包括新发起的查询）的 CPU 时间片分配减少，每个查询的处理速度变慢，整体响应时间升高。
- **OB-017** → **OB-004**: 高系统负载意味着进程在运行队列中等待时间变长，查询从开始执行到获得 CPU 资源的时间间隔增加，进一步加剧了查询响应时间的延迟。

## 诊断过程

### 告警触发 [T+0m]

上午10点，DBA收到应用团队告警，称核心报表系统的多个查询接口响应时间从平时的秒级飙升至数十秒，部分前端页面超时。用户投诉无法及时获取数据。

**观察到的现象**: OB-004

### 排查过程 [T+5m]

DBA首先登录主库，检查当前活动会话和系统资源使用情况。

**观察到的现象**: OB-016, OB-017, OB-018

**执行的命令**:

```sql
top -c -u omm
```

```sql
gsql -d postgres -c "SELECT pid, query_start, state, query FROM pg_stat_activity WHERE state='active' AND application_name NOT LIKE '%gs_clean%' ORDER BY query_start DESC LIMIT 20;"
```

```sql
gsql -d postgres -c "SELECT datname, usename, client_addr, state, count(*) FROM pg_stat_activity GROUP BY 1,2,3,4;"
```

**关键发现**: 操作系统层面，gaussdb进程的CPU使用率持续在95%以上，系统负载平均值（load avg 1min）达到24（服务器为16核）。数据库活动会话数约80个，状态均为‘active’，查询内容多为包含多表JOIN、GROUP BY和ORDER BY的复杂报表SQL。

**考虑的假设**: C1-RC-01, C1-RC-02, C1-RC-05
**排除的假设**: C1-RC-01：通过检查几个长时间运行查询的执行计划（EXPLAIN ANALYZE），发现它们虽然涉及大表，但主要使用了索引扫描（Index Scan）而非全表扫描（Seq Scan）。, C1-RC-02：观察到的查询并非简单的点查或短事务，而是复杂的分析型查询，单条执行时间本就在秒级，不符合‘高并发短查询’的特征。

### 根因确认 [T+15m]

DBA进一步分析具体查询的资源消耗模式，以确认CPU消耗的来源。

**确认根因**: C1-RC-05
**证据**: 使用 dbe_perf 视图分析查询的等待事件和资源消耗。命令：`gsql -d postgres -c "SELECT query, sum(cpu_time) as total_cpu_ms FROM dbe_perf.statement_history WHERE start_time > now() - interval '30 minutes' GROUP BY query ORDER BY total_cpu_ms DESC LIMIT 10;"`。结果显示，消耗CPU时间最长的Top 10查询全部是来自报表系统的分析查询，特征均为多表关联后按不同维度进行分组聚合（GROUP BY）和排序（ORDER BY）。结合应用团队反馈，确认此时正是业务高峰，多个报表任务同时被触发执行。这证实了根因是‘大量复杂排序/聚合并发执行’（C1-RC-05），这些CPU密集型任务耗尽了系统CPU资源。

### 修复措施

采取临时限流和长期优化相结合的措施。

**修复操作**:

- 【临时措施】与应用团队协调，通过应用层队列控制，将非紧急的报表查询任务错峰执行，立即降低并发度。
- 【监控调整】在数据库监控中增加对 `dbe_perf.session_cpu` 视图的监控，及时发现CPU消耗异常的会话。
- 【长期优化】建议业务方对部分频繁使用的复杂报表结果进行物化视图（MATERIALIZED VIEW）或结果表缓存，避免实时计算。同时，评审 `work_mem` 参数是否足够，避免部分聚合操作因内存不足溢出到磁盘（temp files）带来额外I/O开销。
