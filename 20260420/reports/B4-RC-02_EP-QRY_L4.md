# 分布式集群因索引缺失引发慢查询风暴，耗尽线程池导致业务查询大面积超时

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `B4-RC-02_EP-QRY_L4` |
| 生成模式 | direct |
| 根因 | B4-RC-02 — 大量慢查询长期占用线程 |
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
  - `max_connections` = `1000`
  - `thread_pool_size` = `64`
  - `shared_buffers` = `32GB`
  - `work_mem` = `64MB`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| B4-RC-02 | RC | 大量慢查询长期占用线程 | root_cause |
| B1-RC-01 | RC | 缺少必要索引 | root_cause |
| OB-001 | OB | 全表扫描（Seq Scan） | intermediate |
| OB-005 | OB | 语句长时间running无进展 | intermediate |
| OB-015 | OB | 活跃线程数达到配置上限 | intermediate |
| OB-014 | OB | 线程池队列积压 | intermediate |
| OB-018 | OB | pg_stat_activity显示大量active查询 | intermediate |
| OB-010 | OB | 锁等待出现 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | surface |

### 因果边

- **B1-RC-01** → **OB-001**: 由于缺少合适的索引，查询优化器无法选择索引扫描，只能选择全表扫描来获取数据。
- **OB-001** → **OB-005**: 对一个大表进行全表扫描需要读取大量数据页，I/O和CPU消耗巨大，导致查询执行时间显著延长，长时间处于running状态。
- **B4-RC-02** → **OB-005**: 大量慢查询（如全表扫描）执行时间过长，导致其占用的数据库工作线程（backend）无法及时释放，处于长期活跃状态。
- **OB-005** → **OB-015**: 大量长时间运行的慢查询持续占用工作线程，使得活跃的线程数达到或超过了数据库配置的max_connections上限。
- **OB-015** → **OB-014**: 当活跃线程数达到上限后，新的客户端连接请求无法立即分配到工作线程，只能在线程池队列中等待，形成积压。
- **OB-014** → **OB-018**: 队列积压导致大量查询处于等待状态，同时正在执行的慢查询也处于active状态，因此在pg_stat_activity视图中观察到大量active和waiting的会话。
- **OB-018** → **OB-010**: 大量并发活跃查询争抢有限的数据库资源（如表锁、行锁），导致部分查询因等待锁资源而被阻塞。
- **OB-010** → **OB-004**: 锁等待进一步延长了查询的整体响应时间，加上线程池队列的等待时间，最终导致用户感知的查询响应时间异常升高，甚至超时。

## 误导假设

### 假设 1: B4-RC-01 — 线程池大小配置不足

- 支持该假设的 OB: OB-015, OB-014
- 排除证据: 通过 gsql 连接数据库，执行 `SHOW max_connections;` 和 `SHOW thread_pool_size;` 检查配置。发现 max_connections=1000， thread_pool_size=64，配置值对于当前业务规模（通常并发约200）是充足的。进一步查看 `dbe_perf.global_threadpool_status`，发现 `reserved_threads` 和 `normal_threads` 配置合理，排除了线程池静态配置不足的问题。

### 假设 2: B4-RC-03 — 长事务持有线程不释放

- 支持该假设的 OB: OB-005, OB-015
- 排除证据: 通过查询 `SELECT pid, state, xact_start, query_start, query FROM dbe_perf.session_stat WHERE state = 'active' ORDER BY xact_start;` 分析长时间运行的会话。发现大部分长时间运行的会话并非处于空闲事务状态（`state='idle in transaction'`），而是 `state='active'` 且正在执行复杂的 SELECT 查询。同时，检查 `pg_stat_activity` 中的 `backend_xid` 和 `backend_xmin`，未发现大量持有旧事务ID的长事务。因此排除长事务持锁不释放导致线程被占用的假设。

## 诊断过程

### 告警触发 [T+0m]

业务监控系统触发大量应用超时告警，多个核心服务接口响应时间（P99）从平时的200ms飙升至10秒以上，部分请求失败。用户开始投诉页面加载缓慢。

**观察到的现象**: OB-004

### 排查过程 [T+5m]

DBA首先登录其中一个CN节点，检查集群整体状态和数据库活动。

**观察到的现象**: OB-018

**执行的命令**:

```sql
cm_ctl query -Cvid
```

```sql
gsql -p 25308 -d postgres -c "SELECT count(*), state FROM dbe_perf.session_stat GROUP BY state;"
```

**关键发现**: cm_ctl显示集群所有CN、DN节点状态均为Normal，排除集群级故障。gsql查询显示大量会话处于‘active’状态，数量接近max_connections。

**考虑的假设**: B4-RC-01, B4-RC-03
**排除的假设**: B4-RC-01 (通过检查配置排除), B4-RC-03 (通过分析会话状态和事务排除)

### 排查过程 [T+15m]

深入分析活跃会话的具体行为，定位慢查询。检查线程池状态和等待事件。

**观察到的现象**: OB-014, OB-015, OB-005, OB-010

**执行的命令**:

```sql
gsql -p 25308 -d postgres -c "SELECT * FROM dbe_perf.global_threadpool_status;"
```

```sql
gsql -p 25308 -d postgres -c "SELECT wait_event, count(*) FROM dbe_perf.session_stat WHERE state='active' GROUP BY wait_event ORDER BY count DESC;"
```

```sql
gsql -p 25308 -d postgres -c "SELECT pid, query, now() - query_start AS duration FROM dbe_perf.session_stat WHERE state='active' ORDER BY duration DESC LIMIT 10;"
```

**关键发现**: 1. global_threadpool_status显示 `waiting_task_count` 队列积压严重。2. 大量活跃会话的wait_event为‘ClientRead’或空（表示正在CPU上运算），少数为锁等待。3. 排名前10的长时间运行查询，都是对同一张用户订单表 `t_order` 的不同条件查询，且执行时间都已超过5分钟。

**考虑的假设**: B4-RC-02

### 根因确认 [T+25m]

分析问题查询的执行计划，确认其性能瓶颈。

**执行的命令**:

```sql
gsql -p 25308 -d postgres -c "EXPLAIN (ANALYZE, BUFFERS) SELECT * FROM t_order WHERE create_time > '2024-01-01' AND status = 'PENDING' AND region_id = 5;"
```

```sql
gsql -p 25308 -d postgres -c "\d+ t_order"
```

**关键发现**: 1. EXPLAIN计划显示，该查询对 `t_order` 表进行了全表扫描（Seq Scan），过滤了大量无效数据。预计行数与实际行数偏差大。2. 查看表结构，发现 `t_order` 表在 `create_time`, `status`, `region_id` 字段上均无联合索引，仅在 `order_id` 上有主键索引。3. 结合之前发现的多个慢查询都针对此表的不同过滤条件，判断根本原因是该表缺少必要的组合索引来支持高频查询条件。大量并发请求触发全表扫描，每个查询都消耗大量I/O和CPU，并长时间占用工作线程，最终压垮线程池。

**确认根因**: B4-RC-02, B1-RC-01
**证据**: 1. 多个长时间运行（>5分钟）的活跃查询均指向 `t_order` 表。2. 这些查询的执行计划明确显示为 Seq Scan。3. 表结构确认缺少 `(region_id, status, create_time)` 等业务查询所需的组合索引。4. 线程池监控数据（waiting_task_count）与慢查询数量、执行时间正相关。

### 修复措施

采取紧急措施缓解问题，并实施根本性修复。

**修复操作**:

- 1. 【紧急】在业务低峰期，通过 gsql 在 `t_order` 表上创建缺失的组合索引：`CREATE INDEX CONCURRENTLY idx_order_region_status_time ON t_order(region_id, status, create_time);`
- 2. 【临时】使用 `SELECT pg_terminate_backend(pid) FROM dbe_perf.session_stat WHERE query LIKE '%t_order%' AND state='active' AND now() - query_start > interval '5 min';` 终止部分已运行过久的慢查询，快速释放线程资源。
- 3. 【优化】审查近期上线的业务代码，建立索引变更评审流程，避免类似遗漏。
- 4. 【监控】增强对 `dbe_perf.statement` 视图的监控，对出现 Seq Scan 且执行时间长的SQL进行实时告警。
