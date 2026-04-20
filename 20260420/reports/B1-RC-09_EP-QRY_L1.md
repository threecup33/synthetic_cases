# 并行度配置过高导致CPU资源耗尽引发查询性能退化

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `B1-RC-09_EP-QRY_L1` |
| 生成模式 | direct |
| 根因 | B1-RC-09 — 并行查询配置不当 |
| 表象入口 | OB-004 — 查询响应时间异常升高 |
| 入口组 | EP-QRY |
| 复杂度等级 | L2 (score=3) |
| 链路深度 | 2 |
| 涉及 OB 数 | 2 |
| 误导假设数 | 0 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 分布式
- 节点数: 3
- 数据库版本: GaussDB 6.0
- 关键配置:
  - `max_parallel_workers_per_gather` = `16`
  - `cpu_cores` = `8`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| B1-RC-09 | RC | 并行查询配置不当 | root_cause |
| OB-016 | OB | CPU使用率持续超过90% | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | surface |

### 因果边

- **B1-RC-09** → **OB-016**: `max_parallel_workers_per_gather` 参数被全局设置为一个过高的值（如16），导致单个复杂分析查询启动过多并行工作进程，这些进程同时执行全表扫描和聚合操作，争抢并耗尽了主DN节点的CPU资源。
- **OB-016** → **OB-004**: 由于CPU资源被大量并行工作进程耗尽，系统调度延迟增加，所有并发查询（包括触发并行查询的语句本身及其他业务查询）的执行时间都因CPU等待而显著变长，整体查询响应时间异常升高。

## 诊断过程

### 告警触发 [T+0m]

业务监控系统触发告警，多个核心报表查询的响应时间从平时的秒级飙升至分钟级，应用出现大量超时，用户投诉系统卡顿。

**观察到的现象**: OB-004

### 排查过程 [T+5m]

DBA登录主CN节点，首先检查当前活跃会话和资源使用情况。

**观察到的现象**: OB-016, OB-017

**执行的命令**:

```sql
gsql -d postgres -c "SELECT pid, query, state, application_name FROM dbe_perf.session_stat WHERE state='active' ORDER BY query_start LIMIT 20;"
```

```sql
gsql -d postgres -c "SELECT * FROM dbe_perf.session_cpu_stat ORDER BY cpu_time DESC LIMIT 10;"
```

```sql
top -H -p `head -1 /proc/`pidof gaussdb`/task/*/comm | awk -F'/' '{print $5}'`
```

**关键发现**: 发现多个会话正在执行相同的复杂报表查询，且每个查询都关联了大量（超过10个）的`gather`工作进程。操作系统层面显示，数据库进程的CPU使用率持续在95%以上，`load average`高达25（远超8核CPU）。

**考虑的假设**: B1-RC-01, B1-RC-10, C1-RC-01
**排除的假设**: B1-RC-01：检查相关表的索引，发现用于过滤和连接的字段均有合适索引，执行计划显示使用了索引扫描，并非全表扫描。, B1-RC-10：检查`pg_stat_activity`和`dbe_perf.thread_wait_status`，活跃连接数并未达到`max_connections`上限，且等待事件主要为`CPU`，而非连接池争抢。, C1-RC-01：虽然有全表扫描，但执行计划显示是并行扫描，且是优化器在并行计划下选择的，根源在于并行度配置。

### 根因确认 [T+15m]

进一步分析问题查询的执行计划和数据库并行相关配置。

**确认根因**: B1-RC-09
**证据**: 1. 使用`gsql`执行`EXPLAIN (ANALYZE, VERBOSE) ...`查看问题报表SQL，发现其执行计划中`Gather`节点的`Workers Planned`数量为16。
2. 检查数据库参数：`gsql -d postgres -c "SHOW max_parallel_workers_per_gather;"`，结果显示为`16`。而该DN节点的物理CPU核数仅为8。
3. 结合`dbe_perf.session_stat`视图，观察到每个并行查询启动的`gather worker`进程数都达到了配置上限16，这些进程共同执行大表的全量扫描和哈希聚合，瞬间将CPU利用率打满。证据链表明，不合理的`max_parallel_workers_per_gather`（远超CPU核数）是导致CPU资源耗尽和查询性能退化的根本原因。

### 修复措施

动态调整并行度参数，并优化相关查询。

**修复操作**:

- 在业务低峰期，通过gsql连接主DN，执行：`ALTER SYSTEM SET max_parallel_workers_per_gather TO 4;` （设置为略小于物理核数）。
- 执行`SELECT pg_reload_conf();`使参数生效。
- 建议业务侧对报表SQL进行优化，考虑增加更有效的过滤条件或使用物化视图，减少全量数据处理。
- 监控调整后的CPU使用率和查询响应时间，确认恢复至正常水平。
