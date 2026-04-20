# 高并发短查询导致CPU争抢与线程池队列积压

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `C1-RC-02_EP-THR_L3` |
| 生成模式 | direct |
| 根因 | C1-RC-02 — 高并发短查询CPU争抢 |
| 表象入口 | OB-014 — 线程池队列积压 |
| 入口组 | EP-THR |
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
  - `thread_pool_attr` = `'16, 256'`
  - `max_connections` = `1000`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| C1-RC-02 | RC | 高并发短查询CPU争抢 | root_cause |
| OB-016 | OB | CPU使用率持续超过90% | intermediate |
| OB-017 | OB | load average超过CPU核数 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | intermediate |
| OB-015 | OB | 活跃线程数达到配置上限 | intermediate |
| OB-014 | OB | 线程池队列积压 | surface |

### 因果边

- **C1-RC-02** → **OB-016**: 大量短查询并发执行，每个查询都需要解析、优化、执行，这些步骤主要由CPU完成，导致CPU使用率持续高位运行。
- **C1-RC-02** → **OB-017**: 大量短查询进程在CPU上排队等待调度，导致系统负载平均值（load average）显著上升，超过物理CPU核心数。
- **OB-016** → **OB-004**: CPU资源饱和，导致每个查询的执行时间（包括解析、优化、数据获取）都因等待CPU时间片而显著增加，表现为查询响应时间升高。
- **OB-004** → **OB-015**: 查询执行时间变长，导致每个连接/会话占用线程的时间增加，活跃线程数迅速达到线程池配置的最大值，无法处理新的连接请求。
- **OB-015** → **OB-014**: 活跃线程数达到上限后，新到达的查询请求无法立即分配到线程执行，只能在队列中等待，形成线程池队列积压。

## 误导假设

### 假设 1: C1-RC-01 — 大量并发全表扫描

- 支持该假设的 OB: OB-016, OB-017
- 排除证据: 通过查询 `dbe_perf.statement` 视图，发现CPU使用率高的时段，执行时间最长的SQL均为毫秒级的简单点查（如 `SELECT * FROM user WHERE id = ?`），且 `dbe_perf.statement` 中 `seq_scan` 计数并未显著增加。同时，使用 `gsql` 连接数据库后，执行 `EXPLAIN (ANALYZE, BUFFERS)` 分析几个典型慢查询，其执行计划显示为高效的索引扫描（Index Scan），而非全表扫描。

## 诊断过程

### 告警触发 [T+0m]

监控系统告警显示，数据库主节点出现大量连接超时和拒绝连接的错误。应用日志显示大量数据库连接获取失败。

**观察到的现象**: OB-014

### 排查过程 [T+5m]

DBA登录到数据库主节点，首先检查数据库连接状态和线程池情况。

**观察到的现象**: OB-015, OB-017

**执行的命令**:

```sql
gsql -d postgres -c "SELECT count(*), state FROM pg_stat_activity GROUP BY state;"
```

```sql
gsql -d postgres -c "SELECT * FROM dbe_perf.thread_wait_status WHERE node_name = 'dn_6001';"
```

```sql
gsql -d postgres -c "SHOW thread_pool_attr;"
```

**关键发现**: 发现 `pg_stat_activity` 中 `active` 状态的连接数接近线程池最大工作线程数（16）。`dbe_perf.thread_wait_status` 显示大量线程状态为 `running`，且存在等待队列。系统 `load average` 高达 20（服务器为8核）。

**考虑的假设**: C1-RC-01, C1-RC-02
**排除的假设**: C1-RC-01：初步怀疑是全表扫描消耗CPU，但查看活跃SQL语句后发现都是简单查询。

### 根因确认 [T+15m]

进一步分析系统资源使用情况和具体SQL特征，以确认CPU高消耗的来源。

**执行的命令**:

```sql
top -H -p `head -1 /xxx/gaussdb/data/postmaster.pid`
```

```sql
gsql -d postgres -c "SELECT query, total_time/calls as avg_time, calls FROM dbe_perf.statement WHERE db_name='业务库' AND total_time > 0 ORDER BY calls DESC LIMIT 10;"
```

```sql
gsql -d 业务库 -c "EXPLAIN (ANALYZE, BUFFERS) SELECT * FROM user WHERE id = 12345;"
```

**确认根因**: C1-RC-02
**证据**: 1. `top` 命令显示多个 `gaussdb` 后端进程CPU使用率合计接近100%。2. `dbe_perf.statement` 视图显示，在告警时段，调用次数（calls）最高的前10条SQL均为基于主键或唯一索引的点查询，平均执行时间在1-5毫秒，但每秒调用总量极大（数千次）。3. 对其中典型SQL执行 `EXPLAIN`，确认其使用索引扫描，执行计划高效。结合 `load average` 高和线程池饱和的现象，根因为业务高峰期的超高并发短查询，导致CPU资源被大量小任务争抢，单个查询执行时间被拉长，进而拖垮线程池。

### 修复措施

采取临时扩容和长期优化相结合的措施。

**修复操作**:

- 临时措施：通过 `gs_guc reload -D /xxx/gaussdb/data -c 'thread_pool_attr=32,512'` 动态调整线程池工作线程数和队列长度，缓解队列压力。
- 应用层优化：与开发团队沟通，引入连接池（如HikariCP）并合理配置最大连接数，避免创建过多数据库连接。
- 架构优化：建议对读多写少的场景，启用备库读负载均衡，分流主库的读压力。
- 监控加固：增加对 `dbe_perf.statement` 中高频短查询调用量的监控告警。
