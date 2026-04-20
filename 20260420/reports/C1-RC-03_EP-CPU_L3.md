# 因autovacuum进程CPU占用过高连锁导致查询性能下降及CPU告警

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `C1-RC-03_EP-CPU_L3` |
| 生成模式 | direct |
| 根因 | C1-RC-03 — autovacuum进程CPU占用过高 |
| 表象入口 | OB-016 — CPU使用率持续超过90% |
| 入口组 | EP-CPU |
| 复杂度等级 | L2 (score=7) |
| 链路深度 | 4 |
| 涉及 OB 数 | 5 |
| 误导假设数 | 1 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 主备
- 节点数: 3
- 数据库版本: openGauss 5.0.0
- 关键配置:
  - `autovacuum` = `on`
  - `autovacuum_max_workers` = `3`
  - `autovacuum_vacuum_cost_limit` = `200`
  - `shared_buffers` = `32GB`
  - `work_mem` = `64MB`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| C1-RC-03 | RC | autovacuum进程CPU占用过高 | root_cause |
| OB-006 | OB | 统计信息严重滞后 | intermediate |
| OB-007 | OB | 死元组比例超过阈值 | intermediate |
| OB-009 | OB | autovacuum进程等待锁 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | intermediate |
| OB-016 | OB | CPU使用率持续超过90% | surface |

### 因果边

- **C1-RC-03** → **OB-009**: autovacuum进程因CPU占用过高，其内部处理逻辑（如扫描表、计算死元组）变慢，导致其持有锁的时间变长，更容易与其他事务的锁请求形成冲突，从而被观测到等待锁。
- **OB-009** → **OB-007**: autovacuum进程因等待锁而无法及时清理死元组，导致死元组在表中持续累积，比例超过设定的autovacuum_vacuum_scale_factor阈值。
- **OB-007** → **OB-006**: 由于autovacuum进程被阻塞，其清理死元组后更新表统计信息（pg_stat_all_tables）的步骤也被延迟，导致系统视图中的统计信息（如n_live_tup, n_dead_tup）严重滞后于实际数据。
- **OB-006** → **OB-004**: 优化器基于严重滞后的统计信息生成错误的执行计划（例如，对数据分布判断错误，选择了低效的索引或全表扫描），导致查询响应时间异常升高。
- **OB-004** → **OB-016**: 大量查询因执行计划错误而消耗更多CPU资源进行计算（如无效的索引扫描、额外的过滤计算），导致数据库进程整体CPU使用率持续超过90%。

## 误导假设

### 假设 1: C1-RC-01 — 大量并发全表扫描

- 支持该假设的 OB: OB-001, OB-004, OB-016
- 排除证据: 通过查询`dbe_perf.statement`视图，发现高CPU消耗的SQL语句执行计划中Seq Scan（全表扫描）的比例并未显著增加。同时，检查`pg_stat_all_tables`，未发现近期有大量顺序扫描的计数激增。排除了业务查询模式突变导致全表扫描激增的可能性。

## 诊断过程

### 告警触发 [T+0m]

监控平台触发CPU使用率告警，显示主库节点CPU使用率持续在95%以上，持续超过15分钟。同时，业务侧反馈部分关键查询响应时间变慢。

**观察到的现象**: OB-016, OB-004

### 排查过程 [T+10m]

DBA登录主库节点，首先使用top命令确认是数据库进程`gaussdb`导致CPU高。随后连接数据库，排查高CPU的源头。

**观察到的现象**: OB-018, OB-001, OB-004

**执行的命令**:

```sql
top -c -p `pidof gaussdb`
```

```sql
gsql -d postgres -c "SELECT pid, query_start, state, query FROM pg_stat_activity WHERE state='active' ORDER BY query_start;"
```

```sql
gsql -d postgres -c "SELECT query, calls, total_time, rows, shared_blks_hit, shared_blks_read FROM dbe_perf.statement ORDER BY total_time DESC LIMIT 10;"
```

```sql
gsql -d postgres -c "SELECT schemaname, relname, seq_scan, seq_tup_read FROM pg_stat_all_tables ORDER BY seq_tup_read DESC LIMIT 10;"
```

**关键发现**: 1. top显示多个`gaussdb`子进程CPU占用率很高。2. `pg_stat_activity`中未发现大量长时间运行的业务SQL。3. `dbe_perf.statement`中排名靠前的SQL总耗时高，但单次执行时间也较长，且`shared_blks_read`较高，疑似执行计划不佳。4. `pg_stat_all_tables`显示几个核心业务表的顺序扫描次数在正常范围内，未发现异常激增。

**考虑的假设**: C1-RC-01, C1-RC-03
**排除的假设**: C1-RC-01 — 未发现全表扫描激增的证据，高CPU SQL的执行计划需要进一步分析。

### 根因确认 [T+30m]

进一步分析高CPU进程的具体类型和表状态，定位到autovacuum进程。

**确认根因**: C1-RC-03
**证据**: 1. 使用`gsql -d postgres -c "SELECT pid, query_start, state, query FROM pg_stat_activity WHERE query LIKE 'autovacuum%';"`发现多个autovacuum worker进程状态为`active`且已运行较长时间。2. 使用`ps -eo pid,pcpu,comm,args | grep gaussdb`并结合PID，确认高CPU的进程正是这些autovacuum worker。3. 检查`pg_stat_all_tables`，发现多个大表的`n_dead_tup`数量巨大，且`last_autovacuum`时间是很久以前。4. 检查`pg_stat_progress_vacuum`视图（openGauss支持），看到autovacuum进程正在对死元组比例超高的表进行缓慢的扫描和清理，其`heap_blks_total`值巨大，解释了大量CPU消耗在扫描堆表页上。根本原因是这些表经历了批量数据删除，触发了autovacuum，但单表数据量过大，导致单个autovacuum进程清理任务繁重，长时间占用高CPU。

### 修复措施

临时缓解并优化autovacuum配置。

**修复操作**:

- 1. 对于死元组最多的关键表，在业务低峰期手动执行`VACUUM ANALYZE <table_name>;`，加速清理。
- 2. 调整`postgresql.conf`中的autovacuum参数：`autovacuum_vacuum_cost_limit`从200提高到1000，允许autovacuum进程更快完成I/O操作；`autovacuum_analyze_scale_factor`调低，让analyze更频繁。
- 3. 考虑对频繁进行批量删除的业务进行优化，改为分批删除或使用逻辑删除。
- 4. 观察调整后CPU使用率和autovacuum进程状态恢复正常。
