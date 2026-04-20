# 报表应用并发查询引发全表扫描，导致数据库节点CPU持续饱和

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `C1-RC-01_EP-CPU_L3` |
| 生成模式 | direct |
| 根因 | C1-RC-01 — 大量并发全表扫描 |
| 表象入口 | OB-016 — CPU使用率持续超过90% |
| 入口组 | EP-CPU |
| 复杂度等级 | L3 (score=7) |
| 链路深度 | 4 |
| 涉及 OB 数 | 5 |
| 误导假设数 | 1 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 分布式
- 节点数: 3
- 数据库版本: GaussDB 6.0
- 关键配置:
  - `max_connections` = `1000`
  - `shared_buffers` = `32GB`
  - `work_mem` = `64MB`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| C1-RC-01 | RC | 大量并发全表扫描 | root_cause |
| OB-001 | OB | 全表扫描（Seq Scan） | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | intermediate |
| OB-018 | OB | pg_stat_activity显示大量active查询 | intermediate |
| OB-017 | OB | load average超过CPU核数 | intermediate |
| OB-016 | OB | CPU使用率持续超过90% | surface |

### 因果边

- **C1-RC-01** → **OB-001**: 业务应用并发执行多个查询，这些查询由于缺少有效索引或统计信息失真，优化器选择了全表扫描的执行计划。
- **OB-001** → **OB-004**: 全表扫描需要顺序读取整个表的数据页，I/O和CPU消耗巨大，导致单个查询的执行时间显著变长。
- **OB-004** → **OB-018**: 大量查询执行时间变长，导致它们长时间处于active状态，在pg_stat_activity视图中堆积，无法快速完成。
- **OB-018** → **OB-017**: 大量长时间运行的active查询持续消耗CPU资源，导致系统负载（load average）不断累积，超过了CPU物理核心数。
- **OB-017** → **OB-016**: 系统负载持续高位，意味着CPU运行队列中有大量等待执行的进程/线程，CPU资源被持续高强度占用，使用率超过90%。

## 误导假设

### 假设 1: C1-RC-02 — 高并发短查询CPU争抢

- 支持该假设的 OB: OB-016, OB-017, OB-018
- 排除证据: 通过 gsql 连接到数据库，执行 `SELECT query, state, now() - query_start AS duration FROM dbe_perf.session_stat_activity WHERE state = 'active' AND application_name != 'gs_clean';` 观察发现，大量active状态的查询执行时间（duration）都长达数十秒甚至数分钟，并非毫秒级的短查询。同时，使用 `top -H -p <gaussdb_pid>` 观察数据库进程的线程，发现多个后端线程CPU占用率持续很高，符合长查询特征，而非大量短查询快速切换的模式。

## 诊断过程

### 告警触发 [T+0m]

监控平台触发告警，显示生产环境GaussDB集群中一个DN节点的CPU使用率持续超过95%，持续时间超过10分钟。

**观察到的现象**: OB-016

### 排查过程 [T+5m]

DBA登录告警节点，首先检查系统负载和数据库活跃会话。

**观察到的现象**: OB-017, OB-018

**执行的命令**:

```sql
uptime
```

```sql
gsql -d postgres -c "SELECT count(*), state FROM dbe_perf.session_stat_activity WHERE application_name != 'gs_clean' GROUP BY state;"
```

**关键发现**: 系统 load average 达到 48（该节点CPU为16核）。数据库有超过80个活跃（active）会话，远高于平时水平。

**考虑的假设**: C1-RC-01, C1-RC-02
**排除的假设**: C1-RC-02 — 高并发短查询CPU争抢。因为观察到活跃查询的执行时间都很长，不符合短查询特征。

### 根因确认 [T+15m]

深入分析活跃会话正在执行的SQL语句及其执行计划。

**确认根因**: C1-RC-01
**证据**: 执行 `gsql -d postgres -c "SELECT query, now() - query_start AS duration FROM dbe_perf.session_stat_activity WHERE state = 'active' ORDER BY duration DESC LIMIT 10;"` 发现多个长时间运行的查询都涉及同一张大表 `report_data`。对其中一个查询执行 `EXPLAIN (ANALYZE, BUFFERS) ...`，显示其执行计划为 `Seq Scan on report_data`，且实际行数（rows）与计划行数（plan rows）偏差巨大。进一步检查 `pg_stat_user_tables`，发现 `report_data` 表的 `last_analyze` 是3天前，而该表在过去一天内被批量插入了大量数据。业务确认此时有多个报表任务并发启动，均查询此表。

### 修复措施

临时规避与根本解决。

**修复操作**:

- 1. 紧急联系业务方，暂时停止触发新的报表任务，让现有任务执行完毕以降低负载。
- 2. 在业务低峰期，对 `report_data` 表执行 `ANALYZE` 更新统计信息。
- 3. 与开发团队 review 报表SQL，在 `report_data` 表的常用查询条件列上创建合适的索引。
- 4. 考虑优化报表生成逻辑，避免在高峰时段并发全量拉取大表数据。
