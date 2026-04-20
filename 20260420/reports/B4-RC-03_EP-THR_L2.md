# 批量数据处理未提交致线程池耗尽与连接排队

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `B4-RC-03_EP-THR_L2` |
| 生成模式 | direct |
| 根因 | B4-RC-03 — 长事务持有线程不释放 |
| 表象入口 | OB-014 — 线程池队列积压 |
| 入口组 | EP-THR |
| 复杂度等级 | L2 (score=4) |
| 链路深度 | 3 |
| 涉及 OB 数 | 3 |
| 误导假设数 | 0 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 主备
- 节点数: 2
- 数据库版本: openGauss 5.0.0
- 关键配置:
  - `thread_pool_size` = `64`
  - `max_connections` = `1000`
  - `lock_timeout` = `1min`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| B4-RC-03 | RC | 长事务持有线程不释放 | root_cause |
| OB-013 | OB | 事务平均持续时间异常长 | intermediate |
| OB-015 | OB | 活跃线程数达到配置上限 | intermediate |
| OB-014 | OB | 线程池队列积压 | surface |

### 因果边

- **B4-RC-03** → **OB-013**: 应用层存在未提交的长事务（例如未显式提交的批量数据处理），该事务持续占用数据库连接和会话资源，导致事务平均持续时间指标异常升高。
- **OB-013** → **OB-015**: 长事务持有的数据库会话会持续占用一个工作线程（worker thread）。当多个长事务并发存在时，会快速消耗掉线程池中所有可用的工作线程，导致活跃线程数达到配置上限（thread_pool_size）。
- **OB-015** → **OB-014**: 当所有工作线程都被长事务占用后，新的客户端连接请求无法立即分配到工作线程，只能进入线程池的等待队列中排队，从而形成线程池队列积压现象。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发告警，显示数据库连接池队列积压，大量应用连接请求超时或被拒绝。DBA登录数据库时也感受到连接延迟。

**观察到的现象**: OB-014

### 排查过程 [T+5m]

DBA使用gsql连接数据库，首先检查当前活跃连接和线程池状态。

**观察到的现象**: OB-015

**执行的命令**:

```sql
gsql -d postgres -c "SELECT count(*), state FROM pg_stat_activity WHERE pid <> pg_backend_pid() GROUP BY state;"
```

```sql
gsql -d postgres -c "SELECT * FROM dbe_perf.thread_wait_status WHERE thread_name LIKE 'worker%';"
```

```sql
gsql -d postgres -c "SELECT count(*) as active_workers FROM dbe_perf.thread_wait_status WHERE thread_name LIKE 'worker%' AND status = 'active';"
```

**关键发现**: 发现活跃连接数（state='active'）接近线程池大小（64），且几乎所有worker线程状态均为'active'。进一步查询发现，这些活跃连接中有相当一部分执行时间已经超过1小时。

**考虑的假设**: B4-RC-01, B4-RC-02, B4-RC-03
**排除的假设**: B4-RC-01（线程池大小配置不足）：线程池大小（64）相对于日常并发（通常<20）是充足的，排除静态配置问题。, B4-RC-02（大量慢查询长期占用线程）：检查pg_stat_activity中的query字段，发现部分长时间运行的会话执行的SQL非常简单（如单行查询），但事务开始时间（xact_start）远早于查询开始时间（query_start），表明问题可能在于事务本身，而非单个查询慢。

### 根因确认 [T+15m]

DBA深入分析长时间活跃的会话，定位到具体的事务和操作。

**确认根因**: B4-RC-03
**证据**: 执行命令 `gsql -d postgres -c "SELECT pid, application_name, xact_start, now() - xact_start as xact_duration, query_start, state, query FROM pg_stat_activity WHERE state = 'active' AND now() - xact_start > interval '30 minutes' ORDER BY xact_start;"` 发现，有10个来自同一批处理作业（application_name='batch_processor'）的会话，其事务开始时间（xact_start）均在2小时前，但当前查询（query）可能已执行完毕或为空。这表明这些会话开启了事务（可能执行了批量UPDATE/INSERT）但从未提交或回滚，导致事务和其占用的工作线程被无限期持有。事务平均持续时间（xact_duration）异常长，直接印证了OB-013。

### 修复措施

定位到问题源头后，采取紧急措施恢复线程池可用性，并修复应用逻辑。

**修复操作**:

- 1. 紧急联系应用负责人，确认批处理作业可以中断后，使用 `SELECT pg_terminate_backend(pid);` 命令终止了那10个持有长事务的会话。
- 2. 终止后立即观察到线程池队列积压（OB-014）消失，新的应用连接恢复正常。
- 3. 与开发团队复盘，要求修改批处理作业逻辑：必须为批量操作设置合理的事务边界，进行分批提交，并添加完备的事务提交/回滚及异常处理机制，避免再次产生无人值守的长事务。
- 4. 考虑在数据库层面设置 `idle_in_transaction_session_timeout` 参数，自动终止空闲时间过长的空闲事务会话，作为防护手段。
