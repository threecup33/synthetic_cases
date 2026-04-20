# 数据库升级后核心报表查询执行计划突变导致CPU持续高负载

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `B1-RC-14_EP-CPU_L2` |
| 生成模式 | direct |
| 根因 | B1-RC-14 — 优化器跨版本行为变更 |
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
  - `work_mem` = `64MB`
  - `shared_buffers` = `32GB`
  - `max_connections` = `1000`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| B1-RC-14 | RC | 优化器跨版本行为变更 | root_cause |
| OB-003 | OB | 执行计划发生突变 | intermediate |
| OB-001 | OB | 全表扫描（Seq Scan） | intermediate |
| OB-016 | OB | CPU使用率持续超过90% | surface |

### 因果边

- **B1-RC-14** → **OB-003**: 数据库从openGauss 3.1.0升级至5.0.0后，新版本优化器对特定复杂查询（如包含多个OR条件和子查询）的成本估算模型发生变更，导致对某些索引的选择性判断出现偏差，生成了与旧版本不同的执行计划。
- **OB-003** → **OB-001**: 优化器错误地低估了使用复合索引的成本，转而选择对主表进行全表扫描，认为其成本更低，导致原本应走索引范围扫描的查询变成了全表扫描。
- **OB-001** → **OB-016**: 大量并发执行的业务查询（如报表生成）因执行计划突变而进行全表扫描，需要遍历和过滤海量数据行，导致CPU密集型操作（如数据行解析、条件判断）急剧增加，CPU使用率持续高位运行。

## 诊断过程

### 告警触发 [T+0m]

监控平台触发CPU使用率告警，显示主库节点CPU使用率持续超过95%，持续时间超过30分钟。系统Load Average（OB-017）也达到16（8核CPU）。通过gsql连接数据库，发现大量活跃查询（OB-018），且查询响应时间（OB-004）普遍升高。

**观察到的现象**: OB-016, OB-017, OB-018, OB-004

### 排查过程 [T+15m]

首先排查是否为资源竞争或锁等待问题。使用gsql查询dbe_perf.session_stat_activity视图，未发现明显的锁等待（OB-010）或长事务（OB-013）。检查磁盘I/O（iostat），await值正常，排除I/O瓶颈（OB-028）。

聚焦于高CPU的SQL语句。通过dbe_perf.statement视图，定位到多个消耗大量CPU时间的报表查询语句。使用gsql的EXPLAIN ANALYZE分析其中一个典型查询，发现其执行计划对核心大表`report_data`进行了全表扫描（Seq Scan），而非使用现有的复合索引`idx_report_type_time`。

**观察到的现象**: OB-001, OB-003

**执行的命令**:

```sql
gsql -d postgres -c "SELECT pid, query, state, wait_event_type, wait_event FROM dbe_perf.session_stat_activity WHERE state='active';"
```

```sql
gsql -d postgres -c "SELECT query, total_time, cpu_time FROM dbe_perf.statement ORDER BY cpu_time DESC LIMIT 10;"
```

```sql
gsql -d postgres -c "EXPLAIN (ANALYZE, BUFFERS) SELECT * FROM report_data WHERE report_type IN ('A','B','C') AND create_time > '2024-01-01' ORDER BY create_time DESC LIMIT 1000;"
```

**关键发现**: 1. 无显著锁等待。2. 高CPU消耗的SQL均为业务报表查询。3. 关键查询对`report_data`表（约5亿行）执行了全表扫描（OB-001），执行计划与预期不符（OB-003）。

**考虑的假设**: B1-RC-01, B1-RC-02, B1-RC-14
**排除的假设**: B1-RC-01（缺少必要索引）：表上已存在复合索引`idx_report_type_time (report_type, create_time)`，索引结构完整。, B1-RC-02（统计信息滞后）：对`report_data`表手动执行`ANALYZE`后，执行计划未改变，统计信息为最新。

### 根因确认 [T+45m]

与开发团队沟通得知，该报表查询在数据库版本为openGauss 3.1.0时性能正常，执行计划使用索引扫描。近期完成了数据库升级至5.0.0。

在测试环境中，使用相同的数据集，分别在3.1.0和5.0.0版本上执行同一查询。通过`EXPLAIN (VERBOSE)`对比发现，5.0.0版本的优化器对`report_type IN (...)`这种多值列表的条件，以及结合时间范围过滤的成本估算方式发生了改变，错误地认为全表扫描过滤后排序的成本低于索引扫描后回表的成本，导致计划突变。

**确认根因**: B1-RC-14
**证据**: 1. 问题在版本升级后出现。2. 在低版本（3.1.0）和高版本（5.0.0）的相同数据环境上，同一SQL生成了不同的执行计划（低版本走索引，高版本走全表扫描）。3. 手动分析（ANALYZE）和索引重建（REINDEX）均无法改变5.0.0版本下的执行计划选择，排除了统计信息和索引损坏的原因。确认是优化器跨版本行为变更导致。

### 修复措施

作为临时解决方案，对受影响的SQL语句使用Plan Hint进行干预，强制其使用正确的索引。长期方案是评估优化器新行为，考虑调整查询写法或等待官方补丁。

**修复操作**:

- 使用gsql修改应用SQL，添加Hint：`SELECT /*+ indexscan(report_data idx_report_type_time) */ * FROM report_data WHERE ...`
- 在测试环境对更多受影响的查询进行验证和Hint添加。
- 向openGauss社区提交issue，反馈该优化器行为变更带来的性能回退问题。
