# 促销活动期间因索引缺失与高并发导致全表扫描引发CPU饱和与查询RT飙升

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `C1-RC-01_EP-QRY_L4` |
| 生成模式 | direct |
| 根因 | C1-RC-01 — 大量并发全表扫描 |
| 表象入口 | OB-004 — 查询响应时间异常升高 |
| 入口组 | EP-QRY |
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
  - `max_active_statements` = `100`
  - `thread_pool_attr` = `'16,128,(nobind)'`
  - `cpu_cores` = `32`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| C1-RC-01 | RC | 大量并发全表扫描 | root_cause |
| B1-RC-01 | RC | 缺少必要索引 | root_cause |
| OB-001 | OB | 全表扫描（Seq Scan） | intermediate |
| OB-016 | OB | CPU使用率持续超过90% | intermediate |
| OB-017 | OB | load average超过CPU核数 | intermediate |
| OB-014 | OB | 线程池队列积压 | intermediate |
| OB-015 | OB | 活跃线程数达到配置上限 | intermediate |
| OB-005 | OB | 语句长时间running无进展 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | surface |

### 因果边

- **C1-RC-01** → **OB-001**: 业务应用在促销期间并发执行大量查询，这些查询由于设计或索引问题，大部分需要扫描全表。
- **B1-RC-01** → **OB-001**: 核心业务表上缺少针对高频查询条件的索引，导致优化器无法选择索引扫描，只能选择全表扫描。
- **OB-001** → **OB-016**: 大量并发全表扫描操作需要从磁盘读取大量数据页并进行过滤，属于CPU密集型操作，导致数据库进程CPU使用率飙升。
- **OB-016** → **OB-017**: 数据库进程持续高CPU使用，导致系统负载（load average）中可运行队列长度增加，超过了物理CPU核心数。
- **OB-017** → **OB-014**: 高系统负载和CPU饱和导致线程池中的工作线程处理速度变慢，新到达的查询请求无法立即获得线程资源，开始在队列中积压。
- **OB-014** → **OB-015**: 线程池队列积压，意味着所有配置的工作线程都处于活跃（active）状态，处理积压的请求，导致活跃线程数持续处于配置上限。
- **OB-015** → **OB-005**: 活跃线程数达到上限，新查询即使获得线程，也需要在CPU上排队等待调度执行，表现为语句长时间处于‘running’状态但进展缓慢。
- **OB-005** → **OB-004**: 大量查询执行缓慢，排队等待CPU资源，最终导致从应用视角观察到的端到端查询响应时间（RT）异常升高，触发应用超时告警。

## 误导假设

### 假设 1: C1-RC-02 — 高并发短查询CPU争抢

- 支持该假设的 OB: OB-016, OB-017, OB-004
- 排除证据: 通过 gsql 连接数据库，查询 dbe_perf.session_stat 和 dbe_perf.statement，发现大量长时间运行（超过10秒）的查询，其执行计划显示为 Seq Scan，且扫描行数巨大（百万级以上），不符合‘短查询’特征。同时，监控显示单个查询的CPU时间占比很高。

### 假设 2: C1-RC-03 — autovacuum进程CPU占用过高

- 支持该假设的 OB: OB-016
- 排除证据: 查询 pg_stat_activity 和 dbe_perf.thread_wait_status，过滤进程名，发现高CPU进程主要是大量的客户端后端进程（gsql），而非 autovacuum worker 进程。同时，检查 pg_stat_all_tables 的 n_dead_tup 和 last_autovacuum，未发现异常高的死元组堆积。

## 诊断过程

### 告警触发 [T+0m]

业务大促活动开始后约30分钟，监控平台连续收到大量应用侧数据库查询超时告警（statement_timeout=30s）。DBA dashboard 显示集群平均查询响应时间（P99）从平时的50ms飙升至15秒以上。

**观察到的现象**: OB-004

### 排查过程 [T+5m]

DBA 首先登录到集群的一个CN节点，检查系统资源和数据库整体状态。

**观察到的现象**: OB-016, OB-017, OB-018

**执行的命令**:

```sql
top -H -p `head -1 /proc/`pidof gaussdb`/task/*/comm | grep -v gaussdb | wc -l`
```

```sql
gsql -p 25308 -d postgres -c "SELECT count(*), state FROM pg_stat_activity WHERE application_name != 'JobScheduler' GROUP BY state;"
```

**关键发现**: 操作系统层面，CPU使用率持续在95%以上，load average达到45（机器为32核）。数据库内，pg_stat_activity 显示有超过80个活跃（active）状态的查询。

**考虑的假设**: C1-RC-02, C1-RC-03
**排除的假设**: C1-RC-02 (通过分析慢查询语句特征排除), C1-RC-03 (通过检查进程类型和autovacuum状态排除)

### 排查过程 [T+15m]

深入分析具体是什么查询在消耗CPU。检查线程池状态和慢查询执行计划。

**观察到的现象**: OB-001, OB-014, OB-015, OB-005

**执行的命令**:

```sql
gsql -p 25308 -d postgres -c "SELECT query, query_plan FROM dbe_perf.statement WHERE duration > 10000 ORDER BY duration DESC LIMIT 10;"
```

```sql
gsql -p 25308 -d postgres -c "SELECT * FROM dbe_perf.thread_pool_status;"
```

**关键发现**: 1. 排名前10的慢查询，其执行计划（query_plan）均显示对同一张核心订单表（order_tbl）进行了全表扫描（Seq Scan），扫描行数达数千万。2. thread_pool_status 显示，所有工作线程（16个）状态均为‘active’，且等待队列长度（waiting_queue_len）持续在50以上。

**考虑的假设**: B1-RC-01

### 根因确认 [T+25m]

确认根因。检查表结构，并分析业务SQL模式。

**执行的命令**:

```sql
gsql -p 25308 -d postgres -d business_db -c "\d+ order_tbl"
```

```sql
gsql -p 25308 -d postgres -c "SELECT schemaname, tablename, attname FROM pg_stats WHERE tablename = 'order_tbl' AND n_distinct > 1000;"
```

**确认根因**: C1-RC-01, B1-RC-01
**证据**: 1. 表 order_tbl 上存在索引，但缺失针对促销活动高频查询条件 `activity_id = $1 AND status = 'pending'` 的复合索引。2. 应用日志显示，在促销开始瞬间，有数百个并发请求同时执行基于此条件的查询，每个查询都触发了全表扫描。两个根因汇聚：索引缺失（B1-RC-01）导致单次查询走全表扫描；促销高并发（C1-RC-01）导致大量此类查询同时执行，瞬间耗尽CPU和线程池资源。

### 修复措施

采取紧急措施缓解并根本修复。

**修复操作**:

- 1. 紧急优化：通过 gsql 在业务低峰窗口，于 order_tbl 表上创建复合索引 `CREATE INDEX CONCURRENTLY idx_order_activity_status ON order_tbl(activity_id, status);`。
- 2. 临时限流：与业务侧协调，通过应用层或配置连接池参数，对触发该查询的入口进行限流，降低并发压力。
- 3. 长期优化：建立索引设计评审流程，对核心业务表的高频查询路径进行索引覆盖度检查。
