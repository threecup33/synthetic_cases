# 分布式集群因慢查询与全表扫描导致线程池饱和

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `B4-RC-02_EP-THR_L4` |
| 生成模式 | direct |
| 根因 | B4-RC-02 — 大量慢查询长期占用线程 |
| 表象入口 | OB-014 — 线程池队列积压 |
| 入口组 | EP-THR |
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
  - `thread_pool_attr` = `256, 1`
  - `max_connections` = `5000`
  - `work_mem` = `64MB`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| B4-RC-02 | RC | 大量慢查询长期占用线程 | root_cause |
| B1-RC-01 | RC | 缺少必要索引 | root_cause |
| OB-001 | OB | 全表扫描（Seq Scan） | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | intermediate |
| OB-005 | OB | 语句长时间running无进展 | intermediate |
| OB-015 | OB | 活跃线程数达到配置上限 | intermediate |
| OB-016 | OB | CPU使用率持续超过90% | intermediate |
| OB-017 | OB | load average超过CPU核数 | intermediate |
| OB-014 | OB | 线程池队列积压 | surface |

### 因果边

- **B1-RC-01** → **OB-001**: 由于缺少合适的索引，优化器无法选择索引扫描，只能选择全表扫描来执行查询。
- **OB-001** → **OB-004**: 全表扫描需要读取大量数据页，导致查询执行时间显著增加，响应时间异常升高。
- **OB-004** → **OB-005**: 查询执行时间过长，在监控视图中表现为语句长时间处于running状态，且执行进度缓慢。
- **OB-005** → **OB-015**: 大量长时间运行的慢查询持续占用数据库工作线程，导致活跃线程数达到线程池配置的上限。
- **OB-015** → **OB-014**: 活跃线程数达到上限后，新的连接请求无法立即获得工作线程，只能在队列中等待，形成线程池队列积压。
- **B4-RC-02** → **OB-005**: 业务中存在大量复杂且未经优化的慢查询，这些查询本身执行效率低下，导致其长时间处于运行状态。
- **OB-001** → **OB-016**: 全表扫描操作需要大量CPU资源进行数据页的解码和过滤，导致数据库进程CPU使用率持续处于高位。
- **OB-016** → **OB-017**: 数据库进程的高CPU使用率，加上等待线程的调度开销，导致系统整体负载（load average）超过CPU物理核心数。

## 误导假设

### 假设 1: B4-RC-01 — 线程池大小配置不足

- 支持该假设的 OB: OB-014, OB-015
- 排除证据: 通过 `gsql -d postgres -c "show thread_pool_attr;"` 检查，线程池大小配置为256，与历史平稳运行期配置一致。同时，`top -H` 观察到的数据库工作线程数峰值未超过200，说明配置容量并非瓶颈。

### 假设 2: B4-RC-03 — 长事务持有线程不释放

- 支持该假设的 OB: OB-005, OB-015
- 排除证据: 通过 `gsql -d postgres -c "SELECT pid, state, xact_start, query_start, query FROM dbe_perf.session_stat WHERE state = 'active' ORDER BY xact_start;"` 查询，发现大量活跃会话的 `xact_start` 时间并不久远，且其执行的均为 `SELECT` 查询，并非未提交的写事务。排除了长事务持锁阻塞导致线程不释放的可能性。

## 诊断过程

### 告警触发 [T+0m]

监控平台触发告警，显示应用侧大量数据库连接超时。通过集群管理界面查看，发现多个CN节点的连接池队列积压严重，新连接建立缓慢。

**观察到的现象**: OB-014

### 排查过程 [T+5m]

登录到其中一个告警的CN节点，首先检查集群状态和节点负载。使用 `cm_ctl query -Cvid` 确认所有DN状态正常，排除集群级故障。通过 `top` 命令发现该CN节点的 `gaussdb` 进程CPU使用率接近100%，load average高达48（机器为32核）。

**观察到的现象**: OB-016, OB-017

**执行的命令**:

```sql
cm_ctl query -Cvid
```

```sql
top -c -u omm
```

```sql
gsql -d postgres -c "show thread_pool_attr;"
```

**关键发现**: 集群状态健康，但CN节点CPU和负载极高。线程池配置为256，理论上充足。

**考虑的假设**: B4-RC-01
**排除的假设**: B4-RC-01 (线程池配置不足，证据见refutation_evidence)

### 排查过程 [T+15m]

进一步分析数据库内部状态。查询当前活跃会话，发现大量长时间运行的SELECT语句。同时检查是否有长事务阻塞。

**观察到的现象**: OB-015, OB-005

**执行的命令**:

```sql
gsql -d postgres -c "SELECT count(*) FROM dbe_perf.session_stat WHERE state = 'active';"
```

```sql
gsql -d postgres -c "SELECT pid, state, xact_start, query_start, query FROM dbe_perf.session_stat WHERE state = 'active' ORDER BY xact_start LIMIT 10;"
```

**关键发现**: 活跃会话数接近线程池上限（250+），且大部分活跃会话的查询已运行超过1分钟。但事务开始时间并不古老，主要是SELECT查询。

**考虑的假设**: B4-RC-03, B4-RC-02
**排除的假设**: B4-RC-03 (长事务持锁，证据见refutation_evidence)

### 排查过程 [T+25m]

聚焦于这些长时间运行的SELECT语句。抽取几个典型语句，使用 `EXPLAIN (ANALYZE, BUFFERS)` 分析其执行计划。发现多个高频查询在对数千万行的大表进行全表扫描，且执行计划中缺少索引扫描。检查相关表的索引情况。

**观察到的现象**: OB-001, OB-004

**执行的命令**:

```sql
gsql -d db1 -c "EXPLAIN (ANALYZE, BUFFERS) SELECT * FROM large_order WHERE create_date > '2024-01-01' AND status = 'PENDING';"
```

```sql
gsql -d db1 -c "\d large_order"
```

**关键发现**: 关键查询 `large_order` 表的执行计划显示为 `Seq Scan`，过滤性良好的 `create_date` 和 `status` 字段上均无联合索引。单次查询耗时超过30秒，扫描行数巨大。

**考虑的假设**: B1-RC-01

### 根因确认 [T+40m]

将现象串联。由于缺少必要索引（B1-RC-01），关键业务查询退化为全表扫描（OB-001），导致单个查询响应时间激增（OB-004）并长时间运行（OB-005）。同时，业务中存在大量未经优化的同类慢查询（B4-RC-02），这些慢查询并发执行，迅速占满了线程池的工作线程（OB-015）。线程池满后，新的请求排队（OB-014）。全表扫描本身也消耗大量CPU（OB-016），推高系统负载（OB-017）。两个根因（缺索引和大量慢查询）共同作用，导致线程池饱和。

**确认根因**: B4-RC-02, B1-RC-01
**证据**: 1. `dbe_perf.session_stat` 中持续存在大量执行时间超过1分钟的相同模式SELECT语句。2. 对其中典型语句进行 `EXPLAIN` 分析，确认执行计划为全表扫描且缺少有效索引。3. 统计信息显示相关表数据量巨大（数千万行），全表扫描成本极高。4. 线程池活跃线程数持续等于配置上限，且队列中有等待线程。

### 修复措施

采取短期规避和长期优化结合的措施。

**修复操作**:

- 1. 紧急为 `large_order` 表在 `(create_date, status)` 字段上创建联合索引：`CREATE INDEX CONCURRENTLY idx_order_date_status ON large_order(create_date, status);`
- 2. 通过连接池或应用层对相同模式的慢查询请求进行限流和排队，降低并发冲击。
- 3. 建立SQL审核流程，对新增查询进行执行计划审查，避免缺失索引的查询上线。
- 4. 考虑对线程池配置进行动态调整的监控告警，但本次分析表明核心问题是SQL本身。
