# 数据库升级后优化器行为变更与连接数激增共同导致CPU持续饱和

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `B1-RC-14_EP-CPU_L4` |
| 生成模式 | direct |
| 根因 | B1-RC-14 — 优化器跨版本行为变更 |
| 表象入口 | OB-016 — CPU使用率持续超过90% |
| 入口组 | EP-CPU |
| 复杂度等级 | L3 (score=11) |
| 链路深度 | 5 |
| 涉及 OB 数 | 7 |
| 误导假设数 | 2 |
| 根因汇聚数 | 2 |

## 环境信息

- 集群类型: 分布式
- 节点数: 6
- 数据库版本: GaussDB 6.0
- 关键配置:
  - `max_connections` = `5000`
  - `autovacuum` = `on`
  - `autoanalyze` = `on`
  - `shared_buffers` = `32GB`
  - `work_mem` = `64MB`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| B1-RC-14 | RC | 优化器跨版本行为变更 | root_cause |
| B1-RC-10 | RC | 连接数过高致资源争抢 | root_cause |
| OB-003 | OB | 执行计划发生突变 | intermediate |
| OB-001 | OB | 全表扫描（Seq Scan） | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | intermediate |
| OB-005 | OB | 语句长时间running无进展 | intermediate |
| OB-018 | OB | pg_stat_activity显示大量active查询 | intermediate |
| OB-017 | OB | load average超过CPU核数 | intermediate |
| OB-016 | OB | CPU使用率持续超过90% | surface |

### 因果边

- **B1-RC-14** → **OB-003**: 数据库从5.x版本升级到6.x后，优化器对包含多个OR条件的复杂查询的成本估算模型发生变更，导致对某些表的查询错误地选择了全表扫描而非索引扫描。
- **OB-003** → **OB-001**: 执行计划从高效的索引扫描变为全表扫描，导致每次查询都需要读取整张表的数据。
- **OB-001** → **OB-004**: 全表扫描需要处理的数据量远大于索引扫描，导致单个查询的响应时间显著增加。
- **OB-004** → **OB-005**: 查询响应时间变长，使得在相同并发下，更多的查询处于长时间运行状态，看起来像是卡住无进展。
- **B1-RC-10** → **OB-018**: 应用端连接池配置过大，在业务高峰时段创建了远超正常需求的数据库连接，每个连接都在执行查询。
- **OB-018** → **OB-017**: 大量活跃查询在操作系统层面表现为大量进程/线程争抢CPU资源，导致系统负载（load average）持续超过CPU核心数。
- **OB-005** → **OB-017**: 大量长时间运行的慢查询持续占用CPU时间片，进一步加剧了CPU资源的争抢，推高了系统负载。
- **OB-017** → **OB-016**: 系统负载持续高位，CPU队列过长，导致CPU使用率持续处于饱和状态（超过90%）。

## 误导假设

### 假设 1: B1-RC-01 — 缺少必要索引

- 支持该假设的 OB: OB-001, OB-004
- 排除证据: DBA使用gsql连接数据库，查询`dbe_perf.statement`视图，找到慢SQL后使用`EXPLAIN (VERBOSE, COSTS ON)`分析其执行计划。发现相关表上已存在针对查询条件的复合索引（例如`idx_user_status_time`）。进一步使用`\d+ table_name`命令确认索引状态为有效（Index valid: true），排除了索引缺失或失效的可能性。

### 假设 2: B1-RC-02 — autoanalyze被禁用或阈值过高致analyze长期未执行

- 支持该假设的 OB: OB-003
- 排除证据: DBA检查`postgresql.conf`，确认`autovacuum`和`autoanalyze`均为开启状态。查询`pg_stat_all_tables`视图，确认相关表的`last_analyze`和`last_autoanalyze`时间均在最近几小时内，且`n_mod_since_analyze`（自上次analyze后的修改行数）远未达到触发阈值（`autovacuum_analyze_threshold` + `autovacuum_analyze_scale_factor` * reltuples）。统计信息是最新的，因此排除了统计信息滞后导致计划突变的假设。

## 诊断过程

### 告警触发 [T+0m]

监控平台触发CPU使用率告警，显示某业务CN节点的CPU使用率持续超过95%，持续时间超过15分钟。同时，load average达到48（该节点CPU核数为16）。

**观察到的现象**: OB-016, OB-017

### 排查过程 [T+10m]

DBA登录告警CN节点，首先使用`top`命令确认是`gaussdb`进程占用大量CPU。随后使用gsql连接数据库，查询当前活跃会话。

**观察到的现象**: OB-005, OB-018

**执行的命令**:

```sql
top -c -u gaussdb
```

```sql
gsql -p 25308 -d postgres -c "SELECT datname, usename, state, query, query_start, now()-query_start as duration FROM dbe_perf.session WHERE state='active' ORDER BY duration DESC LIMIT 20;"
```

**关键发现**: 发现大量`active`状态的会话，执行时间超过数十秒甚至数分钟，执行的SQL模式相似，均涉及对同一张用户行为日志表（`user_action_log`）的复杂条件查询（包含多个`OR`条件）。

**考虑的假设**: B1-RC-01, B1-RC-02, B1-RC-10
**排除的假设**: B1-RC-01 (通过检查索引状态排除), B1-RC-02 (通过检查统计信息收集时间排除)

### 根因确认 [T+45m]

DBA对其中一个慢查询进行执行计划分析，并与一周前（升级前）的历史执行计划（从运维记录中查找）进行对比。同时，检查应用服务器的连接池配置。

**执行的命令**:

```sql
gsql -p 25308 -d mydb -c "EXPLAIN (VERBOSE, COSTS ON) SELECT ... FROM user_action_log WHERE (condition1) OR (condition2) OR (condition3);"
```

```sql
gsql -p 25308 -d postgres -c "SELECT count(*) FROM dbe_perf.session WHERE state='active';"
```

**确认根因**: B1-RC-14, B1-RC-10
**证据**: 1. 执行计划对比显示，升级前该查询使用`Index Scan using idx_user_composite on user_action_log`，升级后变为`Seq Scan on user_action_log`。表大小超过10GB，全表扫描代价极高。此现象与版本发布说明中提到的“优化器对OR子句成本估算优化”的描述相符。2. 同时，`dbe_perf.session`显示活跃连接数高达800+，远超正常业务水平（约200）。与应用团队确认，其在新版本应用发布时错误放大了连接池最大大小配置。两个因素叠加：单个查询因计划变差消耗更多CPU，同时并发执行的查询数量激增，导致CPU资源被迅速耗尽。

### 修复措施

采取短期规避和长期优化结合的修复措施。

**修复操作**:

- 短期：在业务低峰期，对问题SQL使用`CREATE PLAN GUIDE`强制指定使用旧版本（升级前）的索引扫描执行计划，以快速恢复性能。
- 短期：协调应用团队立即回滚连接池配置，将最大连接数调整至合理范围。
- 长期：将问题反馈给研发团队，确认优化器行为变更的详细场景。根据建议，考虑调整表统计信息收集的`default_statistics_target`或使用扩展统计信息（CREATE STATISTICS）来帮助优化器做出更准确的选择。
- 长期：建立数据库版本升级前后的核心业务SQL执行计划比对流程。
