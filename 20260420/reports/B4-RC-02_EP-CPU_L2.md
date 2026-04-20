# 线程池因慢查询耗尽导致CPU持续高负载

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `B4-RC-02_EP-CPU_L2` |
| 生成模式 | direct |
| 根因 | B4-RC-02 — 大量慢查询长期占用线程 |
| 表象入口 | OB-016 — CPU使用率持续超过90% |
| 入口组 | EP-CPU |
| 复杂度等级 | L2 (score=4) |
| 链路深度 | 3 |
| 涉及 OB 数 | 3 |
| 误导假设数 | 0 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 分布式
- 节点数: 3
- 数据库版本: GaussDB 6.0
- 关键配置:
  - `thread_pool_worker_num` = `64`
  - `thread_pool_attr` = `'64,64,(cpubind:0-63)'`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| B4-RC-02 | RC | 大量慢查询长期占用线程 | root_cause |
| OB-015 | OB | 活跃线程数达到配置上限 | intermediate |
| OB-014 | OB | 线程池队列积压 | intermediate |
| OB-016 | OB | CPU使用率持续超过90% | surface |

### 因果边

- **B4-RC-02** → **OB-015**: 多个并发执行的复杂查询（如多表关联、聚合）因缺少索引或数据量大而执行缓慢，每个查询都占用一个工作线程且长时间不释放，导致活跃线程数迅速达到线程池配置的最大值。
- **OB-015** → **OB-014**: 当所有工作线程都被慢查询占用后，新的客户端连接请求无法立即获得工作线程进行处理，这些请求会在线程池的等待队列中积压，形成排队现象。
- **OB-014** → **OB-016**: 积压的请求在队列中等待，但已获得线程的慢查询仍在高CPU消耗地执行（如全表扫描、排序），这些查询持续占用CPU资源，导致系统整体CPU使用率居高不下。

## 诊断过程

### 告警触发 [T+0m]

监控平台触发CPU使用率告警，显示某CN节点的CPU使用率持续超过95%，持续时间超过10分钟。通过gsql连接该CN节点，执行简单查询也感觉响应迟缓。

**观察到的现象**: OB-016

### 排查过程 [T+5m]

首先排查是否有异常进程或大量并发查询。使用gsql连接数据库，查询当前活跃会话和线程池状态。

**观察到的现象**: OB-015, OB-014, OB-005

**执行的命令**:

```sql
gsql -d postgres -p 25308 -c "SELECT count(*) FROM dbe_perf.session_stat WHERE state='active';"
```

```sql
gsql -d postgres -p 25308 -c "SELECT * FROM dbe_perf.thread_wait_status;"
```

```sql
gsql -d postgres -p 25308 -c "SELECT pid, query_start, state, query FROM pg_stat_activity WHERE state='active' ORDER BY query_start;"
```

```sql
gsql -d postgres -p 25308 -c "SHOW thread_pool_worker_num;"
```

**关键发现**: 1. `dbe_perf.session_stat`显示有大量活跃会话（接近64个）。2. `dbe_perf.thread_wait_status`显示几乎所有工作线程（worker）状态均为'execute'，且等待队列（listener）中有连接在等待。3. `pg_stat_activity`显示大量长时间运行（超过5分钟）的复杂查询，涉及大表的全表扫描和聚合。4. 参数`thread_pool_worker_num`配置为64。

**考虑的假设**: C1-RC-01, C1-RC-02, B4-RC-02
**排除的假设**: C1-RC-01 (大量并发全表扫描)：虽然存在全表扫描，但根本原因是线程被这些慢查询占满，导致新请求排队，加剧了资源争抢。, C1-RC-02 (高并发短查询CPU争抢)：观察到的是长查询而非短查询，且线程池状态显示的是线程被占满，而非大量快速切换的短查询。

### 根因确认 [T+15m]

深入分析慢查询，确认其是导致线程池资源被长期占用的根源。

**确认根因**: B4-RC-02
**证据**: 1. 执行 `SELECT pid, now() - query_start AS duration, query FROM pg_stat_activity WHERE state='active' AND now() - query_start > interval '5 min';` 发现有超过50个会话执行时间超过5分钟，且查询语句均为业务报表类复杂SQL。2. 分析其中一个慢查询的执行计划（`EXPLAIN ANALYZE ...`），发现其对数千万行的大表进行了全表扫描和哈希聚合，预计执行时间长达数十分钟。3. 线程池工作线程数（64）与长时间活跃的会话数高度吻合，证明所有工作线程均被这些慢查询占用。

### 修复措施

临时缓解与根本解决。

**修复操作**:

- 【临时】使用 `SELECT pg_terminate_backend(pid);` 终止部分非关键且执行时间过长的查询，释放线程池资源。
- 【分析】与开发团队复核慢查询SQL，对频繁使用的大表在关联字段和条件字段上创建合适的索引。
- 【优化】调整业务调度，将部分耗时报表查询移至业务低峰期执行，避免集中并发。
- 【监控】加强对于执行时间超过阈值（如1分钟）的查询的监控与告警。
