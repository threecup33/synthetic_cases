# 报表查询引发线程池饥饿导致业务查询全面超时

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `B4-RC-02_EP-QRY_L3` |
| 生成模式 | direct |
| 根因 | B4-RC-02 — 大量慢查询长期占用线程 |
| 表象入口 | OB-004 — 查询响应时间异常升高 |
| 入口组 | EP-QRY |
| 复杂度等级 | L2 (score=7) |
| 链路深度 | 4 |
| 涉及 OB 数 | 5 |
| 误导假设数 | 1 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 分布式
- 节点数: 3
- 数据库版本: GaussDB 6.0
- 关键配置:
  - `thread_pool_size` = `64`
  - `max_connections` = `1000`
  - `enable_thread_pool` = `on`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| B4-RC-02 | RC | 大量慢查询长期占用线程 | root_cause |
| OB-005 | OB | 语句长时间running无进展 | intermediate |
| OB-015 | OB | 活跃线程数达到配置上限 | intermediate |
| OB-014 | OB | 线程池队列积压 | intermediate |
| OB-001 | OB | 全表扫描（Seq Scan） | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | surface |

### 因果边

- **B4-RC-02** → **OB-005**: 由于业务上线了未经优化的复杂报表查询，这些查询执行时间极长（超过10分钟），导致其占用的线程池线程长时间处于‘active’状态，无法释放给其他请求。
- **OB-005** → **OB-015**: 多个慢查询并发执行，每个都占用一个线程池线程。当此类长时间运行的查询数量达到线程池配置的最大线程数（thread_pool_size）时，所有可用线程被占满，活跃线程数达到上限。
- **OB-015** → **OB-014**: 当所有活跃线程都被慢查询占用后，新到达的查询请求无法立即分配到线程执行，只能在线程池的等待队列中排队，导致队列长度持续增长，形成积压。
- **OB-014** → **OB-004**: 新到达的查询请求（包括原本很快的OLTP查询）必须在队列中等待，直到有线程被释放。这种排队等待时间直接叠加到查询的执行时间上，导致所有查询的响应时间（RT）普遍异常升高，应用端出现超时。

## 误导假设

### 假设 1: B4-RC-01 — 线程池大小配置不足

- 支持该假设的 OB: OB-015, OB-014
- 排除证据: DBA检查了数据库参数 `thread_pool_size`，其值为64，与集群规划文档一致，且历史负载高峰时该配置均能满足需求。通过 `gsql -c "show thread_pool_size;"` 确认配置未变更。同时，通过 `top -H` 和 `gsql -c "SELECT count(*) FROM dbe_perf.session_stat WHERE status='active';"` 对比发现，活跃会话数并未超过物理CPU核数的2倍，初步判断线程池大小配置并非瓶颈。真正的矛盾点在于活跃线程的‘状态’——它们并非在处理高并发短请求，而是被少数几个长时间运行的查询独占。

## 诊断过程

### 告警触发 [T+0m]

上午10:05，监控平台触发大量应用侧数据库查询超时告警（阈值2秒），业务部门反馈核心交易页面加载缓慢，部分订单提交失败。DBA登录监控系统，发现集群平均查询响应时间（RT）从平日的50ms飙升至5秒以上。

**观察到的现象**: OB-004

### 排查过程 [T+5m]

DBA首先通过gsql连接CN，检查集群状态和当前活动会话，试图定位慢查询。

**观察到的现象**: OB-005, OB-015

**执行的命令**:

```sql
cm_ctl query
```

```sql
gsql -d postgres -c "SELECT nodename, node_type, node_state FROM pgxc_node;"
```

```sql
gsql -d postgres -c "SELECT datname, usename, application_name, state, query_start, now()-query_start as duration, query FROM dbe_perf.session_stat WHERE state='active' ORDER BY duration DESC LIMIT 10;"
```

**关键发现**: 集群所有CN、DN状态均为‘Normal’，排除节点故障。活动会话查询显示，有5个来自同一报表系统的会话，其`query`字段为多表关联的复杂分析SQL，执行时间（duration）均已超过600秒，状态为‘active’。同时，大量其他业务会话状态为‘active’，但执行时间都很短（几毫秒），与监控到的长RT不符。

**考虑的假设**: B4-RC-01, B4-RC-02, B1-RC-01
**排除的假设**: B1-RC-01 (通过检查执行计划，这些报表SQL确实走了全表扫描，但这是性能差的‘因’，不是导致其他业务查询也变慢的‘直接根因’)

### 排查过程 [T+15m]

DBA怀疑线程池资源被耗尽。检查线程池状态和等待队列。同时，为了排除‘线程池配置不足’的假设，核查了相关参数。

**观察到的现象**: OB-014, OB-001

**执行的命令**:

```sql
gsql -c "show thread_pool_size;"
```

```sql
gsql -c "SELECT sum(used) as used_threads, sum(total) as total_threads FROM dbe_perf.threadpool_status;"
```

```sql
gsql -c "SELECT wait_status, count(*) FROM dbe_perf.session_stat GROUP BY wait_status;"
```

```sql
gsql -c "EXPLAIN (analyze, costs off) <其中一个长耗时报表SQL>"
```

**关键发现**: 1. `thread_pool_size=64`，与基线一致。线程池状态显示 used_threads 持续为64，total_threads为64，说明所有线程都在使用中。2. 大量会话的`wait_status`为‘queue wait’，数量超过100。3. 报表SQL的执行计划显示涉及数亿记录的表进行了全表扫描（Seq Scan），且无有效索引。这解释了它们为何是慢查询。结合used_threads满额和大量queue wait，推断线程池所有线程被几个慢查询独占，新请求排队。

**考虑的假设**: B4-RC-01
**排除的假设**: B4-RC-01 (配置值符合规划，且历史峰值未出问题；当前问题特征是‘线程被长时间占用’，而非‘线程数绝对不足’)

### 根因确认 [T+25m]

串联所有证据，确认根因。

**确认根因**: B4-RC-02
**证据**: 根本原因是新上线的报表业务并发执行了多个未经优化的复杂查询（B4-RC-02的直接表现：大量慢查询）。每个查询执行时间超过10分钟，并各自独占一个线程池线程。当这类查询的数量达到线程池大小（64）时，耗尽了所有线程资源。这导致线程池活跃线程数达到上限（OB-015），后续所有新的业务请求（包括简单的点查）都无法获取执行线程，只能在队列中等待（OB-014）。队列等待时间直接导致了这些原本快速的查询响应时间异常升高（OB-004），引发业务超时。慢查询本身性能差的原因是缺少索引导致全表扫描（OB-001），但这是引发线程池饥饿的源头，而非集群级性能下降的直接机制。

### 修复措施

采取短期止血和长期优化措施。

**修复操作**:

- 1. 【紧急】通过 `SELECT pg_terminate_backend(pid) FROM dbe_perf.session_stat WHERE application_name LIKE '%Report%' AND state='active' AND now()-query_start > interval '5 min';` 终止长时间运行的报表查询，立即释放线程池资源。
- 2. 【观察】监控显示线程池使用率下降，队列清空，业务查询RT在1分钟内恢复正常。
- 3. 【优化】与开发团队协同，为报表查询涉及的核心表添加合适的复合索引，避免全表扫描。
- 4. 【管控】在数据库层面为报表用户组设置资源池（Resource Pool），限制其最大并发数和语句执行超时（statement_timeout），防止其过度消耗全局线程资源。
