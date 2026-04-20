# 应用连接池过载引发线程池队列积压与CPU饱和

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `B4-RC-04_EP-CPU_L4` |
| 生成模式 | direct |
| 根因 | B4-RC-04 — 连接数超过线程池容量 |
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
  - `thread_pool_size` = `16`
  - `thread_pool_attr` = `50, 2`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| B4-RC-04 | RC | 连接数超过线程池容量 | root_cause |
| B1-RC-10 | RC | 连接数过高致资源争抢 | root_cause |
| OB-014 | OB | 线程池队列积压 | intermediate |
| OB-015 | OB | 活跃线程数达到配置上限 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | intermediate |
| OB-005 | OB | 语句长时间running无进展 | intermediate |
| OB-018 | OB | pg_stat_activity显示大量active查询 | intermediate |
| OB-017 | OB | load average超过CPU核数 | intermediate |
| OB-016 | OB | CPU使用率持续超过90% | surface |

### 因果边

- **B4-RC-04** → **OB-014**: 应用连接数（max_connections）超过线程池容量（thread_pool_size * thread_pool_attr），新连接请求无法立即分配到工作线程，进入等待队列，导致队列积压。
- **B1-RC-10** → **OB-018**: 应用层连接池配置过大，瞬间创建大量数据库连接并发执行查询，导致pg_stat_activity中显示大量active状态的会话。
- **OB-014** → **OB-015**: 线程池队列积压，意味着所有配置的工作线程（thread_pool_size * thread_pool_attr）都已被占用并处于活跃状态，处理队列中的请求。
- **OB-015** → **OB-004**: 活跃线程数达到上限，新查询请求必须在队列中等待可用线程，导致查询的整体响应时间（包含等待时间）显著升高。
- **OB-018** → **OB-017**: 大量并发active查询同时执行，每个查询都需要CPU时间片进行计算（如解析、优化、数据过滤），导致操作系统进程队列长度（load average）迅速超过CPU物理核心数。
- **OB-004** → **OB-005**: 查询响应时间异常升高，部分查询在队列中等待时间过长，从用户视角看，这些查询长时间处于‘running’状态但无实际进展。
- **OB-017** → **OB-016**: 高负载（load average）意味着大量进程在竞争CPU资源，CPU上下文切换频繁，用户态CPU使用率持续处于高位，接近或达到饱和。
- **OB-005** → **OB-016**: 大量‘running’状态的查询虽然大部分时间在等待线程，但一旦获得线程，会立即消耗CPU进行计算，加剧了CPU资源的争抢，使得CPU使用率持续高位。

## 误导假设

### 假设 1: B4-RC-01 — 线程池大小配置不足

- 支持该假设的 OB: OB-014, OB-015
- 排除证据: 通过 gsql 连接数据库，查询参数 `show thread_pool_size;` 和 `show thread_pool_attr;`，计算得出线程池总容量为 800 (16 * 50)。同时查询 `show max_connections;` 发现其值为 5000。线程池容量（800）远小于最大连接数（5000），说明根本矛盾是连接数远超线程池容量，而非线程池本身绝对大小不足。如果只是线程池大小不足，但连接数控制得当，不会出现如此严重的队列积压。

### 假设 2: B4-RC-02 — 大量慢查询长期占用线程

- 支持该假设的 OB: OB-004, OB-005, OB-015
- 排除证据: 通过查询 `dbe_perf.session_stat_activity` 视图，并计算 `now() - query_start` 作为查询已执行时间。虽然很多查询状态为‘active’，但进一步分析发现，大部分查询的 `query` 字段是简单的点查或小范围扫描，且 `state_change` 时间频繁更新。结合 `dbe_perf.statement` 视图的历史数据，这些查询的平均执行时间在正常情况下均小于100ms。当前长时间‘running’是因为在队列中等待，而非本身执行慢。排除了慢查询长期占用线程的假设。

## 诊断过程

### 告警触发 [T+0m]

监控平台触发告警，显示业务区某CN节点的CPU使用率持续超过95%，且Load Average达到48（该节点CPU物理核心为16）。同时，业务侧反馈部分查询超时。

**观察到的现象**: OB-016, OB-017

### 排查过程 [T+5m]

DBA首先登录告警CN节点，使用top命令确认CPU和负载情况。随后通过gsql连接该CN，检查当前数据库活动状态。

**观察到的现象**: OB-018

**执行的命令**:

```sql
top -c -u omm
```

```sql
gsql -p 25308 -d postgres -c "SELECT count(*), state FROM dbe_perf.session_stat_activity WHERE pid != pg_backend_pid() GROUP BY state;"
```

**关键发现**: top显示多个gaussdb进程CPU占用高。gsql查询结果显示有超过700个会话处于‘active’状态。

**考虑的假设**: B4-RC-01, B4-RC-02, C1-RC-02
**排除的假设**: C1-RC-02 (高并发短查询CPU争抢) — 虽然现象符合，但这是结果而非根本原因。需要先排查为什么会有如此高的并发。

### 排查过程 [T+15m]

怀疑线程池或连接数问题。检查线程池相关参数和当前线程使用情况。同时，为了排除慢查询的可能性，分析当前活动查询的特征。

**观察到的现象**: OB-014, OB-015, OB-005

**执行的命令**:

```sql
gsql -p 25308 -d postgres -c "show thread_pool_size; show thread_pool_attr; show max_connections;"
```

```sql
gsql -p 25308 -d postgres -c "SELECT sum(used_count) FROM dbe_perf.thread_wait_status WHERE node_name = 'cn_5001';"
```

```sql
gsql -p 25308 -d postgres -c "SELECT query, now() - query_start as duration, state, wait_event FROM dbe_perf.session_stat_activity WHERE state = 'active' ORDER BY duration DESC LIMIT 10;"
```

**关键发现**: 1. 线程池总容量为800 (16*50)，max_connections为5000。2. 当前已使用的线程数（used_count）达到800，已满。3. 最长的‘active’查询已运行数分钟，但其wait_event多为‘thread pool queue’，且查询本身是简单SQL。

**考虑的假设**: B4-RC-01, B4-RC-02
**排除的假设**: B4-RC-01 — 线程池容量800并不算小，问题在于连接数（5000）远超此值。B4-RC-02 — 长时间运行的查询主要是在等待线程，其实际执行逻辑并不慢。

### 根因确认 [T+30m]

深入分析连接来源。与应用团队确认，其新上线的服务错误配置了连接池参数，导致单个应用实例就建立了近千个数据库连接，多个实例叠加导致连接数瞬时突破线程池容量。

**确认根因**: B4-RC-04, B1-RC-10
**证据**: 1. 通过 `SELECT application_name, client_addr, count(*) FROM dbe_perf.session_stat_activity GROUP BY 1,2 HAVING count(*) > 100;` 发现来自少数几个应用服务器的连接数异常高（>300每个）。2. 与应用团队核对，其使用的连接池 `maxTotal` 参数被误设为 1000，且未正确设置空闲连接回收策略。3. 线程池队列积压（OB-014）和活跃线程满（OB-015）是连接数超限（B4-RC-04）的直接结果。大量并发连接（B1-RC-10）是触发条件。两者共同导致CPU饱和（OB-016）。

### 修复措施

临时扩容线程池无法解决根本问题（连接数仍可能再次超限）。与业务方协同进行修复。

**修复操作**:

- 1. 紧急联系应用团队，重启问题应用实例，并立即将连接池 `maxTotal` 参数修正为合理值（如50）。
- 2. 在数据库层面，临时设置 `thread_pool_attr` 为 ‘50, 4’ 以略微增加线程池容量，缓解当前队列压力。
- 3. 建议业务方优化连接池配置，增加连接有效性测试和快速回收机制。
- 4. 长期方案：考虑在数据库前部署连接池中间件（如PgBouncer），或在GaussDB层面设置更严格的每用户/每主机连接数限制。
