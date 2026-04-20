# autovacuum进程CPU占用过高导致线程池队列积压

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `C1-RC-03_EP-THR_L1` |
| 生成模式 | direct |
| 根因 | C1-RC-03 — autovacuum进程CPU占用过高 |
| 表象入口 | OB-014 — 线程池队列积压 |
| 入口组 | EP-THR |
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
  - `thread_pool_attr` = `'16, 256'`
  - `autovacuum_max_workers` = `8`
  - `autovacuum_vacuum_cost_delay` = `0`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| C1-RC-03 | RC | autovacuum进程CPU占用过高 | root_cause |
| OB-016 | OB | CPU使用率持续超过90% | intermediate |
| OB-014 | OB | 线程池队列积压 | surface |

### 因果边

- **C1-RC-03** → **OB-016**: autovacuum进程因配置不当（如autovacuum_max_workers过多、autovacuum_vacuum_cost_delay过低）或需要清理大量死元组，持续进行高强度的I/O和CPU密集型操作，导致数据库节点整体CPU使用率持续超过90%。
- **OB-016** → **OB-014**: CPU资源被autovacuum进程大量占用，导致处理业务查询的线程无法获得足够的CPU时间片，执行速度变慢，线程持有时间延长。当新的连接请求到达时，由于活跃线程数已达到上限且无法快速释放，新请求只能在队列中积压等待。

## 诊断过程

### 告警触发 [T+0m]

监控系统告警显示，数据库主节点出现大量连接超时和拒绝。应用日志显示部分业务请求因无法获取数据库连接而失败。通过gsql尝试连接，发现连接建立缓慢，部分连接超时。

**观察到的现象**: OB-014

### 排查过程 [T+5m]

登录数据库主节点，首先检查线程池状态和活跃连接。

**观察到的现象**: OB-014, OB-015, OB-016, OB-017

**执行的命令**:

```sql
gsql -d postgres -c "SELECT * FROM dbe_perf.thread_wait_status WHERE node_name = 'dn_6001';"
```

```sql
gsql -d postgres -c "SELECT count(*) FROM pg_stat_activity WHERE state = 'active';"
```

```sql
gsql -d postgres -c "SHOW thread_pool_attr;"
```

**关键发现**: 发现活跃会话数接近线程池最大工作线程数（256），且thread_wait_status显示大量会话状态为‘waiting in thread pool queue’。确认线程池队列已积压。同时，操作系统top命令显示，gaussdb进程的CPU使用率持续在95%以上，load average达到32（机器为16核）。

**考虑的假设**: C1-RC-02, C1-RC-03
**排除的假设**: C1-RC-02：高并发短查询CPU争抢。通过查询pg_stat_activity，发现活跃会话中虽然数量多，但执行的SQL多为简单的点查或小范围查询，单个查询的CPU消耗并不高，与‘高并发短查询’的特征不完全匹配。

### 根因确认 [T+15m]

进一步排查高CPU消耗的具体来源。使用系统视图和操作系统工具定位高CPU线程。

**确认根因**: C1-RC-03
**证据**: 1. 执行 `top -H -p <gaussdb_pid>` 发现多个CPU占用率极高的线程（>30%）。2. 通过 `gsql -d postgres -c "SELECT pid, query_start, state, query FROM pg_stat_activity WHERE backend_type = 'autovacuum worker';"` 发现存在多个运行时间很长的autovacuum worker进程。3. 查询 `SELECT schemaname, relname, n_dead_tup, last_autovacuum FROM pg_stat_all_tables ORDER BY n_dead_tup DESC LIMIT 5;` 发现几张核心业务表的死元组数量异常高（超过百万），且last_autovacuum时间较久。4. 检查参数 `SHOW autovacuum_max_workers; SHOW autovacuum_vacuum_cost_delay;` 发现autovacuum_max_workers=8，autovacuum_vacuum_cost_delay=0ms。这导致autovacuum进程以最大速率清理积压的死元组，几乎不受限地消耗I/O和CPU资源。综合判断，根因是autovacuum进程为清理大量死元组而全力运行，导致CPU被占满。

### 修复措施

临时缓解与根本解决。

**修复操作**:

- 【临时措施】在业务低峰期，动态调整参数以降低autovacuum对CPU的冲击：`gsql -d postgres -c "SET autovacuum_vacuum_cost_delay = '20ms';"`。观察CPU使用率和线程池队列逐渐下降。
- 【根本解决】1. 分析表膨胀原因，发现是批量删除作业后未及时触发analyze。优化作业逻辑，在批量删除后对相关表手动执行`ANALYZE`。2. 根据系统负载，将`autovacuum_vacuum_cost_delay`的默认值在postgresql.conf中调整为‘10ms’，并重启生效。3. 建立对`pg_stat_all_tables.n_dead_tup`的定期监控。
