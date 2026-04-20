# 业务高峰期间大量复杂报表查询导致线程池饱和与连接排队

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `B4-RC-02_EP-THR_L1` |
| 生成模式 | direct |
| 根因 | B4-RC-02 — 大量慢查询长期占用线程 |
| 表象入口 | OB-014 — 线程池队列积压 |
| 入口组 | EP-THR |
| 复杂度等级 | L2 (score=3) |
| 链路深度 | 2 |
| 涉及 OB 数 | 2 |
| 误导假设数 | 0 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 分布式
- 节点数: 3
- 数据库版本: GaussDB 6.0
- 关键配置:
  - `thread_pool_attr` = `16,2`
  - `max_connections` = `1000`
  - `statement_timeout` = `0`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| B4-RC-02 | RC | 大量慢查询长期占用线程 | root_cause |
| OB-015 | OB | 活跃线程数达到配置上限 | intermediate |
| OB-014 | OB | 线程池队列积压 | surface |

### 因果边

- **B4-RC-02** → **OB-015**: 多个并发执行的复杂查询（如涉及大表关联、排序、聚合）执行时间过长，每个查询都占用一个线程池工作线程。由于线程执行时间远超预期，导致活跃线程数迅速达到线程池配置的最大值（thread_pool_attr），新的工作线程无法被创建。
- **OB-015** → **OB-014**: 当所有工作线程都被慢查询占用后，新到达的客户端连接请求无法立即获得线程资源进行处理。这些请求被放入线程池的等待队列中，导致队列长度（thread_pool_waiting）持续增长，形成积压。应用端表现为连接建立缓慢或超时。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发告警，显示应用连接数据库的平均耗时从平时的<10ms飙升到>5s，大量连接请求超时。告警信息提示线程池队列积压。

**观察到的现象**: OB-014

### 排查过程 [T+5m]

DBA登录到其中一个CN节点，首先检查线程池状态和当前活跃会话。

**观察到的现象**: OB-015, OB-005

**执行的命令**:

```sql
gsql -d postgres -c "SELECT * FROM dbe_perf.thread_wait_status;"
```

```sql
gsql -d postgres -c "SELECT count(*), state FROM pg_stat_activity WHERE pid <> pg_backend_pid() GROUP BY state;"
```

```sql
gsql -d postgres -c "SELECT datname, usename, application_name, state, query FROM pg_stat_activity WHERE state = 'active' ORDER BY query_start LIMIT 10;"
```

**关键发现**: 1. `thread_wait_status` 视图显示 `thread_pool_busy` 为16（等于配置的线程数），`thread_pool_waiting` 队列长度超过50。2. `pg_stat_activity` 显示大量会话状态为 'active'。3. 查看活跃查询，发现多个会话正在执行来自BI系统的复杂报表SQL，涉及多张大表的JOIN和GROUP BY，执行时间都已超过10分钟。

**考虑的假设**: B4-RC-01, B4-RC-04, B4-RC-02
**排除的假设**: B4-RC-01 (线程池大小配置不足): 检查配置 `thread_pool_attr` 为'16,2'，对于日常负载是足够的，且历史监控显示在非报表时段线程使用率正常。, B4-RC-04 (连接数超过线程池容量): 检查 `pg_stat_activity` 总连接数约为200，远小于 `max_connections` 的1000，也小于线程池总容量（线程数*分组数）。问题在于活跃线程被长时间占用，而非连接总数超限。

### 根因确认 [T+20m]

进一步分析长时间运行的SQL，确认其执行计划并评估资源消耗。

**确认根因**: B4-RC-02
**证据**: 1. 对几个长时间运行的SQL执行 `EXPLAIN (ANALYZE, BUFFERS)`，发现它们均产生了巨大的中间结果集（GB级别），并在 `work_mem` 不足时生成了大量临时文件（`temp files`），I/O成为瓶颈，导致单个查询执行时间异常长（>30分钟）。2. 统计显示，同时有超过15个此类慢查询在运行，正好占满了全部16个工作线程。3. 与应用团队确认，当前正值月末报表生成高峰，BI系统并发提交了数十个此类重型查询。

### 修复措施

采取临时限流和长期优化结合的措施。

**修复操作**:

- 【临时】通过CN的负载管理功能，对来自BI系统IP的会话设置资源池和并发限制，暂时阻止新的重型查询提交，并Kill部分已运行过久的查询以释放线程。命令示例：`gsql -d postgres -c \"SELECT pg_terminate_backend(pid) FROM pg_stat_activity WHERE application_name LIKE '%BI%' AND state = 'active' AND now() - query_start > interval '30 minutes';\"`
- 【长期】1. 与开发团队优化报表SQL，增加有效索引，避免全表扫描和低效关联。2. 调整BI系统调度策略，错峰执行重型报表。3. 评估并适当增大 `work_mem` 以减少临时文件I/O。4. 考虑为报表业务设立专用的逻辑集群或资源池。
