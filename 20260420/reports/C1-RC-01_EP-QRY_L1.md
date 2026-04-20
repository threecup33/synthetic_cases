# 高并发全表扫描耗尽CPU资源导致查询响应时间飙升

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `C1-RC-01_EP-QRY_L1` |
| 生成模式 | direct |
| 根因 | C1-RC-01 — 大量并发全表扫描 |
| 表象入口 | OB-004 — 查询响应时间异常升高 |
| 入口组 | EP-QRY |
| 复杂度等级 | L2 (score=3) |
| 链路深度 | 2 |
| 涉及 OB 数 | 2 |
| 误导假设数 | 0 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 主备
- 节点数: 2
- 数据库版本: openGauss 5.0.0
- 关键配置:
  - `max_connections` = `1000`
  - `shared_buffers` = `8GB`
  - `work_mem` = `64MB`
  - `cpu_cores` = `16`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| C1-RC-01 | RC | 大量并发全表扫描 | root_cause |
| OB-016 | OB | CPU使用率持续超过90% | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | surface |

### 因果边

- **C1-RC-01** → **OB-016**: 多个应用会话同时发起对大型表的全表扫描（Seq Scan），每个扫描进程都需要遍历所有数据页并进行过滤计算，导致CPU核心被密集的计算任务完全占用，系统整体CPU使用率持续超过90%。
- **OB-016** → **OB-004**: 由于CPU资源被大量全表扫描进程耗尽，其他正常查询（包括部分全表扫描查询自身）无法及时获得CPU时间片，查询执行被严重延迟，导致整体查询响应时间从毫秒级飙升至秒级甚至分钟级。

## 诊断过程

### 告警触发 [T+0m]

业务监控系统触发告警，多个核心应用的数据库查询响应时间（P99）从平时的50ms左右突然升高至5秒以上，大量用户操作超时。告警集中在主库节点。

**观察到的现象**: OB-004

### 排查过程 [T+5m]

DBA登录主库，首先检查数据库负载和会话状态，排除锁等待和I/O瓶颈。

**观察到的现象**: OB-016, OB-018

**执行的命令**:

```sql
gsql -d postgres -c "SELECT pid, query, state, wait_event_type, wait_event FROM dbe_perf.session_stat WHERE state='active' ORDER BY query_start LIMIT 20;"
```

```sql
gsql -d postgres -c "SELECT datname, pid, usename, application_name, client_addr, query_start, query FROM pg_stat_activity WHERE state='active' AND query NOT LIKE '%pg_stat_activity%' ORDER BY query_start;"
```

```sql
top -H -p `head -1 /home/omm/data/dbnode/postmaster.pid`
```

**关键发现**: 1. `pg_stat_activity` 显示有超过30个活跃会话，其查询语句模式相似，都在对同一张超过1亿行的大表（`user_behavior_log`）进行条件查询，但WHERE条件字段各不相同。2. `top`命令显示，多个`gaussdb`进程CPU使用率接近100%，系统整体load average达到25（远超16核）。3. 会话状态多为`active`，且`wait_event_type`多为`CPU`，无明显锁或I/O等待。

**考虑的假设**: C1-RC-02, C1-RC-03, C1-RC-01
**排除的假设**: C1-RC-02 (高并发短查询CPU争抢)：检查发现活跃查询并非简单的点查，而是对大数据表的复杂过滤，执行时间本应较长，不符合‘短查询’特征。, C1-RC-03 (autovacuum进程CPU占用过高)：通过`pg_stat_activity`查询，未发现autovacuum worker进程处于活跃状态，且相关表近期无大量更新，排除此可能。

### 根因确认 [T+15m]

进一步分析慢查询的执行计划，确认CPU消耗的来源。

**确认根因**: C1-RC-01
**证据**: 对其中一个慢查询执行`EXPLAIN (ANALYZE, BUFFERS) SELECT ... FROM user_behavior_log WHERE ...`，发现其执行计划为`Seq Scan on user_behavior_log`，且执行时间中绝大部分为`Execution Time`，过滤了大量行（Rows Removed by Filter）。同时，检查`pg_stat_user_tables`确认`user_behavior_log`表在相关查询字段上缺少索引：`SELECT schemaname, tablename, indexname FROM pg_indexes WHERE tablename = 'user_behavior_log';` 结果中无对应索引。结合之前观察到的数十个类似查询并发执行，确认为大量并发全表扫描导致CPU资源耗尽。

### 修复措施

临时通过终止部分会话缓解，长期通过添加索引和优化查询避免全表扫描。

**修复操作**:

- 1. 紧急操作：使用`SELECT pg_terminate_backend(pid) FROM pg_stat_activity WHERE query LIKE '%user_behavior_log%' AND state='active' AND pid <> pg_backend_pid();` 终止部分并发全表扫描会话，立即降低CPU负载。
- 2. 索引优化：与开发团队确认查询模式后，在`user_behavior_log`表的常用过滤字段（如`action_type`, `create_time`）上创建复合索引：`CREATE INDEX idx_log_action_time ON user_behavior_log(action_type, create_time);`。
- 3. 应用优化：推动应用修改，将部分实时全表扫描查询改为基于时间范围的查询，并考虑将历史数据归档。
