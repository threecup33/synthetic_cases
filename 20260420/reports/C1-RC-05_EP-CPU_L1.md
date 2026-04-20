# 报表系统上线后数据库CPU持续告警

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `C1-RC-05_EP-CPU_L1` |
| 生成模式 | direct |
| 根因 | C1-RC-05 — 大量复杂排序/聚合并发执行 |
| 表象入口 | OB-016 — CPU使用率持续超过90% |
| 入口组 | EP-CPU |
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
  - `max_connections` = `1000`
  - `work_mem` = `64MB`
  - `shared_buffers` = `8GB`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| C1-RC-05 | RC | 大量复杂排序/聚合并发执行 | root_cause |
| OB-004 | OB | 查询响应时间异常升高 | intermediate |
| OB-016 | OB | CPU使用率持续超过90% | surface |

### 因果边

- **C1-RC-05** → **OB-004**: 多个并发查询同时执行涉及大量数据排序（ORDER BY）和聚合（GROUP BY）的复杂操作，这些操作是CPU密集型任务，导致单个查询的执行时间显著增加。
- **OB-004** → **OB-016**: 大量长时间运行的复杂查询持续占用CPU资源，导致数据库进程的CPU使用率总和持续处于高位，超过了90%的告警阈值。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发CPU使用率告警，显示数据库主节点CPU使用率持续超过95%，持续时间超过15分钟。

**观察到的现象**: OB-016

### 排查过程 [T+5m]

登录数据库主节点，使用gsql连接数据库，首先检查当前活跃会话和正在执行的SQL。

**观察到的现象**: OB-004, OB-018

**执行的命令**:

```sql
gsql -d postgres -p 5432 -c "SELECT pid, usename, application_name, state, query, query_start FROM pg_stat_activity WHERE state='active' ORDER BY query_start;"
```

```sql
gsql -d postgres -p 5432 -c "SELECT datname, pid, usename, application_name, state, wait_event_type, wait_event, query FROM dbe_perf.session WHERE state='active';"
```

**关键发现**: 发现当前有超过30个活跃会话，其执行的SQL语句均包含复杂的ORDER BY和GROUP BY子句，涉及对百万级数据表的聚合计算。查询状态均为‘active’，且已运行较长时间。

**考虑的假设**: C1-RC-01, C1-RC-02, C1-RC-05
**排除的假设**: C1-RC-01：检查执行计划（EXPLAIN ANALYZE）发现，相关查询虽然数据量大，但都使用了索引扫描（Index Scan），并非全表扫描。, C1-RC-02：查询并非高并发的简单短查询，而是长时间运行的复杂分析型查询，不符合短查询特征。

### 根因确认 [T+20m]

进一步分析查询特征和系统负载，确认根因。

**确认根因**: C1-RC-05
**证据**: 1. 通过操作系统命令（top -p `pgrep -d, -f gaussdb`）确认GaussDB进程的CPU占用率极高，且用户态（us%）占主导。2. 分析业务日志，确认此时正是新上线的报表系统批量生成日报的时间窗口，该任务会并发发起数十个复杂的数据汇总和排序查询。3. 检查`dbe_perf.statement`视图，确认这些复杂查询的平均执行时间比平时增长了5倍以上，且CPU时间占比极高。

### 修复措施

与业务方沟通后，采取临时限流和长期优化相结合的措施。

**修复操作**:

- 临时措施：通过应用层配置，将报表生成的并发任务数从30个降低到10个，错峰执行。
- 长期优化：建议业务方对报表查询进行优化，例如增加汇总表、优化聚合逻辑；评估并调整数据库的`work_mem`参数，确保复杂排序和聚合操作能在内存中完成，避免使用临时文件（temp files）增加额外I/O开销。
