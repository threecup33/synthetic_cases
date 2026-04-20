# 长事务与高并发叠加导致线程池耗尽引发查询响应飙升

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `B4-RC-03_EP-QRY_L4` |
| 生成模式 | direct |
| 根因 | B4-RC-03 — 长事务持有线程不释放 |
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
  - `thread_pool_size` = `64`
  - `max_connections` = `1000`
  - `lock_timeout` = `1min`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| B4-RC-03 | RC | 长事务持有线程不释放 | root_cause |
| B1-RC-10 | RC | 连接数过高致资源争抢 | root_cause |
| OB-013 | OB | 事务平均持续时间异常长 | intermediate |
| OB-015 | OB | 活跃线程数达到配置上限 | intermediate |
| OB-014 | OB | 线程池队列积压 | intermediate |
| OB-005 | OB | 语句长时间running无进展 | intermediate |
| OB-010 | OB | 锁等待出现 | intermediate |
| OB-018 | OB | pg_stat_activity显示大量active查询 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | surface |

### 因果边

- **B4-RC-03** → **OB-013**: 应用端存在未提交的长事务（如未提交的批量数据处理），导致事务持续持有数据库连接和线程资源，使得事务平均持续时间指标异常升高。
- **B1-RC-10** → **OB-018**: 应用连接池配置过大，导致大量并发连接涌入数据库，在pg_stat_activity中观察到大量活跃的查询会话。
- **OB-013** → **OB-015**: 长事务持续占用线程池中的工作线程，导致活跃线程数长时间维持在配置上限，新连接无法获取可用线程。
- **OB-018** → **OB-015**: 大量并发活跃查询同时执行，快速消耗线程池资源，使得活跃线程数迅速达到配置上限。
- **OB-015** → **OB-014**: 当活跃线程数达到上限后，新的查询请求无法立即获得线程执行，只能在线程池队列中排队等待，形成队列积压。
- **OB-014** → **OB-005**: 队列中的查询请求需要等待前方长事务释放线程后才能被调度执行，因此在pg_stat_activity中显示为长时间处于‘running’状态但无实际进展。
- **OB-005** → **OB-010**: 部分被阻塞的查询可能正在等待被长事务持有的锁资源（如行锁），导致锁等待事件出现。
- **OB-010** → **OB-004**: 锁等待和线程池队列等待共同作用，导致最终返回给应用的查询响应时间（RT）显著升高，触发应用超时告警。

## 误导假设

### 假设 1: B4-RC-01 — 线程池大小配置不足

- 支持该假设的 OB: OB-015, OB-014
- 排除证据: 通过gsql连接数据库，查询当前线程池配置：`SHOW thread_pool_attr;` 和 `SHOW max_connections;`。发现线程池大小（thread_pool_size）为64，max_connections为1000，配置比例合理。同时，历史监控显示该配置在过去业务高峰期也能平稳运行，排除了静态配置不足的可能性。

### 假设 2: B4-RC-02 — 大量慢查询长期占用线程

- 支持该假设的 OB: OB-005, OB-015
- 排除证据: 查询dbe_perf.statement视图和历史慢SQL日志：`SELECT query, total_time/calls as avg_time FROM dbe_perf.statement ORDER BY total_time DESC LIMIT 10;`。发现当前并无执行时间特别长的慢查询。大部分‘running’状态的查询本身执行计划正常，其等待原因是无法获取线程资源，而非自身执行慢。

## 诊断过程

### 告警触发 [T+0m]

DBA收到应用监控告警，显示核心交易接口平均响应时间（RT）从平时的50ms飙升至5秒以上，大量请求超时。登录数据库监控平台，发现CN节点的查询平均延时指标异常升高。

**观察到的现象**: OB-004

### 排查过程 [T+5m]

DBA首先登录出现问题的CN节点，使用gsql连接数据库，检查当前活动会话和资源使用情况。

**观察到的现象**: OB-018, OB-015, OB-017

**执行的命令**:

```sql
gsql -d postgres -p 25308 -c "SELECT count(*), state FROM pg_stat_activity WHERE pid <> pg_backend_pid() GROUP BY state;"
```

```sql
gsql -d postgres -p 25308 -c "SELECT * FROM dbe_perf.thread_wait_status WHERE node_name = 'cn_5001';"
```

```sql
top -H -p `head -1 /proc/`pidof gaussdb`/task/*/comm 2>/dev/null | wc -l`
```

**关键发现**: 1. pg_stat_activity显示大量（超过100个）状态为‘active’的会话。2. thread_wait_status显示大量线程状态为‘wait cmd’，且活跃线程数（active_thread_count）达到64（等于thread_pool_size）。3. OS层面load average达到48（机器为32核），但CPU使用率并未饱和。

**考虑的假设**: B4-RC-01, B4-RC-02
**排除的假设**: B4-RC-01：检查配置参数thread_pool_size和max_connections，与历史基线一致且设计合理。, B4-RC-02：分析当前和历史慢SQL，未发现新的或异常的慢查询模式。

### 根因确认 [T+25m]

排除配置和慢查询问题后，DBA深入分析长时间活跃的会话。发现两个关键线索：一是存在数个已运行数小时未提交的事务；二是应用连接池显示连接数激增。

**执行的命令**:

```sql
gsql -d postgres -p 25308 -c "SELECT pid, xact_start, query_start, state_change, state, query FROM pg_stat_activity WHERE state = 'active' ORDER BY xact_start LIMIT 20;"
```

```sql
gsql -d postgres -p 25308 -c "SELECT count(*) as total_conn, count(CASE WHEN state='idle' THEN 1 END) as idle_conn FROM pg_stat_activity;"
```

```sql
gsql -d postgres -p 25308 -c "SELECT locktype, relation::regclass, mode, granted, pid, pg_blocking_pids(pid) as blocking_pids FROM pg_locks WHERE pid IN (SELECT pid FROM pg_stat_activity WHERE state = 'active') ORDER BY granted, pid;"
```

```sql
cm_ctl query -Cvid
```

**关键发现**: 1. 发现3个事务的xact_start在2小时前，但一直未提交，其查询为批量数据插入操作。2. 总连接数高达800，远超平时300的水平。3. 存在锁等待链，源头指向上述长事务。4. CM显示所有DN状态正常，排除底层节点故障。

**确认根因**: B4-RC-03, B1-RC-10
**证据**: 根本原因有两个，并汇聚导致线程池满：1. (B4-RC-03) 应用批处理作业异常，产生未提交的长事务，这些事务持续占用工作线程不释放。2. (B1-RC-10) 同时，由于应用某个服务重启导致连接池配置错误，创建了过多并发连接，加剧了线程资源的争抢。两者叠加，迅速耗尽线程池，导致新查询排队等待（OB-014），响应时间飙升。

### 修复措施

采取紧急措施恢复业务，并实施长期优化。

**修复操作**:

- 1. 紧急操作：通过`SELECT pg_terminate_backend(pid);`终止已确认的、异常的长事务会话，立即释放被占用的线程。
- 2. 与应用团队协同，修复批处理作业的逻辑错误，确保事务及时提交。
- 3. 修正应用连接池的配置，将最大连接数调整至合理范围。
- 4. 长期措施：在数据库中设置`idle_in_transaction_session_timeout`参数，自动终止空闲时间过长的长事务；加强对于事务持续时间的监控告警。
