# 报表任务并发过高致线程池耗尽引发查询响应延迟

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `B4-RC-02_EP-QRY_L2` |
| 生成模式 | direct |
| 根因 | B4-RC-02 — 大量慢查询长期占用线程 |
| 表象入口 | OB-004 — 查询响应时间异常升高 |
| 入口组 | EP-QRY |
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
  - `thread_pool_attr` = `'16,128,(nobind)'`
  - `max_thread_num` = `16`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| B4-RC-02 | RC | 大量慢查询长期占用线程 | root_cause |
| OB-015 | OB | 活跃线程数达到配置上限 | intermediate |
| OB-014 | OB | 线程池队列积压 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | surface |

### 因果边

- **B4-RC-02** → **OB-015**: 多个并发执行的复杂报表查询（涉及大表关联和排序）执行时间过长（超过10分钟），每个查询持续占用一个工作线程，导致活跃线程数迅速达到线程池配置上限（max_thread_num）。
- **OB-015** → **OB-014**: 当所有工作线程都被慢查询占用后，新到达的查询请求无法立即分配到线程执行，只能在线程池的等待队列中排队，导致队列长度持续增长，形成积压。
- **OB-014** → **OB-004**: 新查询在队列中等待分配线程的时间被计入总响应时间，导致即使原本执行很快的简单查询，其整体响应时间也因排队等待而显著升高，触发应用超时告警。

## 诊断过程

### 告警触发 [T+0m]

DBA收到应用监控告警，显示多个业务模块的数据库查询平均响应时间从平时的毫秒级飙升至数十秒，部分前端页面加载超时，用户投诉激增。

**观察到的现象**: OB-004

### 排查过程 [T+5m]

DBA首先登录CN节点，检查集群状态和系统负载。使用gsql连接数据库，查询当前活动会话和资源使用情况。

**观察到的现象**: OB-015, OB-014, OB-018

**执行的命令**:

```sql
gsql -d postgres -p 25308 -c "SELECT version();"
```

```sql
gsql -d postgres -p 25308 -c "SELECT * FROM dbe_perf.session_stat WHERE usename NOT LIKE 'gs%';"
```

```sql
gsql -d postgres -p 25308 -c "SELECT count(*), state FROM pg_stat_activity WHERE application_name != 'WorkloadManager' GROUP BY state;"
```

```sql
gsql -d postgres -p 25308 -c "SELECT * FROM dbe_perf.thread_wait_status WHERE node_name = 'cn_5001';"
```

```sql
gsql -d postgres -p 25308 -c "SHOW thread_pool_attr;"
```

**关键发现**: 1. 集群状态正常（cm_ctl query -Cvid）。2. pg_stat_activity显示大量状态为'active'的会话，且查询语句多为复杂的多表关联报表SQL。3. dbe_perf.thread_wait_status显示'thread pool'类型的等待事件数量激增。4. 参数thread_pool_attr显示max_thread_num=16，当前活跃线程数已达到16。

**考虑的假设**: B1-RC-01, C1-RC-01, B4-RC-02
**排除的假设**: B1-RC-01（缺少必要索引）：检查慢查询的执行计划（EXPLAIN ANALYZE），发现已使用索引，但数据量大且涉及排序，属于计算密集型。, C1-RC-01（CPU使用率高）：通过top命令查看，CN节点CPU使用率约为70%，未持续超过90%，不是导致响应时间升高的直接瓶颈。

### 根因确认 [T+20m]

进一步分析占用线程的慢查询，确认其来源和特征。

**确认根因**: B4-RC-02
**证据**: 1. 查询长时间运行的会话详情：`SELECT pid, query_start, query, state FROM pg_stat_activity WHERE state = 'active' AND query NOT LIKE '%pg_stat_activity%' ORDER BY query_start;` 发现超过10个会话执行时间超过10分钟，查询均为来自同一报表平台的复杂分析SQL。2. 计算线程池队列长度：`max_thread_num (16) - 当前活跃线程数 (16) = 0 可用线程`，且`SELECT count(*) FROM pg_stat_activity WHERE state = 'active'` 结果大于16，证明有查询在排队。3. 与应用侧确认，恰好在告警前启动了多个并发报表生成任务。证据表明，大量长时间运行的慢查询耗尽了线程池资源，是导致新查询排队和响应时间升高的根本原因。

### 修复措施

临时限制并发报表任务，优化慢查询，并评估调整线程池配置。

**修复操作**:

- 紧急联系应用负责人，暂停部分非紧急的报表任务，降低并发度。
- 对占用线程的慢查询会话，根据业务重要性，使用`SELECT pg_terminate_backend(pid);`终止部分会话以释放线程。
- 与开发团队一起分析慢查询，建议增加查询条件限制数据范围，对排序字段考虑使用更合适的索引。
- 制定计划，在业务低峰期评估并调整`thread_pool_attr`中的`max_thread_num`参数，或考虑使用线程池绑定组隔离报表类查询。
