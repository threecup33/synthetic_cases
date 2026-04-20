# 长事务阻塞线程池引发CPU告警

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `B4-RC-03_EP-CPU_L1` |
| 生成模式 | direct |
| 根因 | B4-RC-03 — 长事务持有线程不释放 |
| 表象入口 | OB-016 — CPU使用率持续超过90% |
| 入口组 | EP-CPU |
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
  - `thread_pool_attr` = `16, 1024`
  - `max_connections` = `1000`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| B4-RC-03 | RC | 长事务持有线程不释放 | root_cause |
| OB-015 | OB | 活跃线程数达到配置上限 | intermediate |
| OB-016 | OB | CPU使用率持续超过90% | surface |

### 因果边

- **B4-RC-03** → **OB-015**: 应用端存在未提交的长事务，这些事务持续占用数据库连接和线程池中的工作线程。由于线程池大小有限，这些被占用的线程无法释放给新请求，导致活跃线程数迅速达到配置上限。
- **OB-015** → **OB-016**: 当活跃线程数达到上限后，新的查询请求无法立即获得线程资源，只能在队列中等待。操作系统需要频繁调度大量处于运行/等待状态的线程，上下文切换开销剧增，同时等待队列中的查询在被调度执行后，其CPU计算需求集中爆发，导致整体CPU使用率持续超过90%。

## 诊断过程

### 告警触发 [T+0m]

监控平台触发CPU使用率告警，显示数据库主节点CPU使用率持续超过95%，持续时间超过10分钟。通过gsql连接数据库，执行简单查询（如 SELECT 1;）响应明显变慢。

**观察到的现象**: OB-016

### 排查过程 [T+5m]

初步排查，首先排除系统层和存储层问题。使用top命令确认是数据库进程gaussdb占用了高CPU。登录数据库，检查当前活动会话和线程池状态。

**观察到的现象**: OB-015, OB-016

**执行的命令**:

```sql
gsql -d postgres -c "SELECT count(*) FROM dbe_perf.session_stat;"
```

```sql
gsql -d postgres -c "SELECT threadid, lwtid, cgroup, status FROM dbe_perf.thread_wait_status WHERE node_name = 'dn_6001' AND status != 'idle';"
```

```sql
gsql -d postgres -c "SELECT * FROM dbe_perf.global_threadpool_status;"
```

```sql
gsql -d postgres -c "SELECT datname, pid, usename, application_name, client_addr, state, backend_start, xact_start, query_start, query FROM pg_stat_activity WHERE state != 'idle' ORDER BY xact_start;"
```

**关键发现**: 1. `dbe_perf.global_threadpool_status` 显示 `stream_threadpool_active_count` 为16，已达到线程池最大活跃线程数配置。`stream_threadpool_waiting_count` 显示有大量查询在队列中等待。2. `pg_stat_activity` 中发现多个会话的 `xact_start` 时间很早（超过1小时），状态为 `idle in transaction`，且其 `query` 字段为空或为简单的BEGIN语句。这些会话占用了大量连接。3. 活跃线程列表显示大量线程状态为 `running` 或 `wait cmd`，与高CPU现象吻合。

**考虑的假设**: C1-RC-02, B4-RC-01
**排除的假设**: C1-RC-02 (高并发短查询CPU争抢)：虽然CPU高，但线程池状态显示大量请求在等待队列，而非全部在执行。且 `pg_stat_activity` 中活跃查询数量并未异常增多。, B4-RC-01 (线程池大小配置不足)：当前配置为16个活跃线程，在历史业务高峰期间表现正常。本次问题出现时业务量并未显著超过历史峰值，因此初步排除静态配置不足。

### 根因确认 [T+20m]

结合线程池满和存在大量空闲事务的现象，深入分析这些长事务对线程池的影响。

**确认根因**: B4-RC-03
**证据**: 1. 通过 `pg_stat_activity` 确认有超过10个会话处于 `idle in transaction` 状态，且事务开始时间（`xact_start`）远早于CPU告警时间。这些会话虽然当前没有执行SQL，但仍占用着一个数据库连接和一个线程池的工作线程（因为线程与连接绑定）。2. 线程池配置 `thread_pool_attr='16,1024'` 表示最大活跃线程为16。这10多个被长事务占用的线程，直接导致可用于处理新查询的活跃线程锐减。3. 当业务请求到来时，由于可用线程不足，新请求积压在队列（`stream_threadpool_waiting_count` 很高）。一旦有线程释放（处理完一个请求），队列中积压的多个请求会立即争夺该线程，导致该线程持续高负荷运行，表现为CPU使用率居高不下。根本原因是应用层未及时提交或回滚事务，导致线程资源被无效占用。

### 修复措施

1. 紧急清理无效长事务，释放线程资源。2. 与开发团队沟通，修复应用逻辑，确保事务及时提交或设置事务超时。3. 考虑在数据库层面设置 `idle_in_transaction_session_timeout` 参数，自动终止长时间空闲的事务。

**修复操作**:

- 使用 gsql 执行 `SELECT pg_terminate_backend(pid) FROM pg_stat_activity WHERE state = 'idle in transaction' AND xact_start < NOW() - INTERVAL '30 min';` 终止长时间空闲事务。
- 观察 `dbe_perf.global_threadpool_status` 中 `stream_threadpool_waiting_count` 下降，`stream_threadpool_active_count` 恢复正常波动，CPU使用率逐渐回落至正常水平（30%以下）。
- 在 postgresql.conf 中增加配置 `idle_in_transaction_session_timeout = '10min'` 并重启数据库，防止未来再次发生。
- 通知应用团队检查代码，确保在事务中执行完操作后立即提交或回滚，并建议在应用连接池配置中增加连接有效性测试。
