# 大量并发全表扫描导致CPU耗尽与线程池队列积压

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `C1-RC-01_EP-THR_L2` |
| 生成模式 | direct |
| 根因 | C1-RC-01 — 大量并发全表扫描 |
| 表象入口 | OB-014 — 线程池队列积压 |
| 入口组 | EP-THR |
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
  - `max_active_statements` = `100`
  - `thread_pool_attr` = `'16,256,64'`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| C1-RC-01 | RC | 大量并发全表扫描 | root_cause |
| OB-016 | OB | CPU使用率持续超过90% | intermediate |
| OB-015 | OB | 活跃线程数达到配置上限 | intermediate |
| OB-014 | OB | 线程池队列积压 | surface |

### 因果边

- **C1-RC-01** → **OB-016**: 大量并发查询同时执行全表扫描（Seq Scan），需要顺序读取大量数据页并进行过滤计算，导致CPU密集型操作激增，CPU使用率持续处于高位。
- **OB-016** → **OB-015**: CPU资源被全表扫描查询耗尽，导致每个查询的处理时间变长，线程无法快速完成并释放，长时间处于活跃状态，最终达到线程池配置的最大活跃线程数上限。
- **OB-015** → **OB-014**: 活跃线程数达到上限后，新的连接请求无法立即分配到工作线程，只能进入等待队列，导致线程池队列出现积压，客户端感知为连接缓慢或超时。

## 诊断过程

### 告警触发 [T+0m]

监控系统告警显示，业务应用连接数据库时频繁出现连接超时和连接被拒。通过gsql连接CN节点时，响应缓慢。检查集群状态，CN节点运行正常，无主备切换或节点下线告警。

**观察到的现象**: OB-014

### 排查过程 [T+5m]

登录到告警的CN节点，首先检查线程池状态和当前活跃会话。

**观察到的现象**: OB-014, OB-015

**执行的命令**:

```sql
gsql -d postgres -c "SELECT * FROM dbe_perf.thread_wait_status WHERE node_name = 'cn_5001';"
```

```sql
gsql -d postgres -c "SELECT count(*), state FROM pg_stat_activity WHERE pid <> pg_backend_pid() GROUP BY state;"
```

```sql
gsql -d postgres -c "SHOW thread_pool_attr;"
```

**关键发现**: 1. `thread_wait_status` 视图显示大量会话状态为 `queued`。2. `pg_stat_activity` 显示大量会话状态为 `active`，数量接近线程池最大活跃线程数（64）。3. 线程池配置为 `'16,256,64'`，表示16个线程组，最大连接数256，每组最大活跃线程数64。

**考虑的假设**: B4-RC-01, B4-RC-02, C1-RC-01
**排除的假设**: B4-RC-01（线程池大小配置不足）：配置为64，对于常规业务负载是足够的，初步排除静态配置问题。, B4-RC-02（大量慢查询长期占用线程）：需要进一步分析慢查询内容。

### 排查过程 [T+10m]

检查系统资源使用情况和当前正在执行的SQL。

**观察到的现象**: OB-016, OB-017, OB-001

**执行的命令**:

```sql
top -b -n 1 | head -20
```

```sql
gsql -d postgres -c "SELECT query, query_start, state FROM pg_stat_activity WHERE state = 'active' ORDER BY query_start LIMIT 10;"
```

```sql
gsql -d postgres -c "SELECT datname, usename, pid, query_id, query, query_start FROM dbe_perf.session_stat_activity WHERE state = 'active' AND query NOT LIKE '%dbe_perf%' ORDER BY query_start DESC LIMIT 5;"
```

**关键发现**: 1. `top`命令显示，`gaussdb`进程CPU使用率持续在95%以上，load average超过CPU核数。2. 查看活跃会话，发现多个会话正在执行相似的业务查询，这些查询都缺少WHERE条件或WHERE条件字段无索引。3. 通过`EXPLAIN`分析其中一个查询，确认其执行计划为`Seq Scan`（全表扫描），目标表数据量超过千万行。

**考虑的假设**: C1-RC-01, C1-RC-02, C1-RC-05
**排除的假设**: C1-RC-02（高并发短查询CPU争抢）：当前活跃查询并非短查询，执行时间已较长，且执行计划显示为全表扫描。, C1-RC-05（大量复杂排序/聚合并发执行）：查询计划中未观察到大量的排序或聚合节点，主要是扫描和过滤。

### 根因确认 [T+20m]

综合所有现象，确认根因。

**确认根因**: C1-RC-01
**证据**: 1. 系统监控和`top`命令确认CPU使用率持续超过90%（OB-016）。2. 活跃会话数达到线程池上限（OB-015），且这些会话均在执行全表扫描（OB-001）。3. 分析具体SQL语句及其执行计划，确认多个并发查询均在对大表进行全表扫描，且无有效索引。4. 因果链清晰：并发全表扫描（C1-RC-01） -> CPU耗尽（OB-016） -> 线程处理变慢、占满（OB-015） -> 新请求排队（OB-014）。

### 修复措施

临时缓解与根本解决。

**修复操作**:

- 【临时措施】通过`SELECT pg_terminate_backend(pid)`终止部分执行时间最长、进行全表扫描的会话，快速释放线程和CPU资源，恢复线程池处理能力。
- 【根本解决】1. 联系开发人员，review问题SQL，为频繁查询且缺少WHERE条件过滤的字段添加合适的索引。2. 优化应用逻辑，避免在高峰时段并发执行大量全表扫描查询。3. 考虑调整`work_mem`等参数，优化单查询内存使用，但本次核心问题是执行计划不佳。
