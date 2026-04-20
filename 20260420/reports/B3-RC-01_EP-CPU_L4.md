# 长事务持锁与高并发查询共同导致CPU饱和

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `B3-RC-01_EP-CPU_L4` |
| 生成模式 | direct |
| 根因 | B3-RC-01 — 长事务未及时提交持锁 |
| 表象入口 | OB-016 — CPU使用率持续超过90% |
| 入口组 | EP-CPU |
| 复杂度等级 | L3 (score=11) |
| 链路深度 | 5 |
| 涉及 OB 数 | 7 |
| 误导假设数 | 2 |
| 根因汇聚数 | 2 |

## 环境信息

- 集群类型: 主备
- 节点数: 2
- 数据库版本: openGauss 5.0.0
- 关键配置:
  - `max_connections` = `1000`
  - `lock_timeout` = `120s`
  - `thread_pool_attr` = `'16,2,0'`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| B3-RC-01 | RC | 长事务未及时提交持锁 | root_cause |
| C1-RC-02 | RC | 高并发短查询CPU争抢 | root_cause |
| OB-010 | OB | 锁等待出现 | intermediate |
| OB-012 | OB | 锁等待时间超过lock_timeout | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | intermediate |
| OB-005 | OB | 语句长时间running无进展 | intermediate |
| OB-014 | OB | 线程池队列积压 | intermediate |
| OB-015 | OB | 活跃线程数达到配置上限 | intermediate |
| OB-016 | OB | CPU使用率持续超过90% | surface |

### 因果边

- **B3-RC-01** → **OB-010**: 长事务持有表级AccessShareLock或行锁未释放，后续对该表的DML操作（如UPDATE/DELETE）需要获取冲突锁（如RowExclusiveLock），进入等待队列。
- **OB-010** → **OB-012**: 锁等待队列过长，大量会话等待锁的时间超过了数据库配置的lock_timeout（默认120s），导致会话被强制中断并报错，但新的请求仍在不断发起，加剧锁争抢。
- **OB-012** → **OB-005**: 大量会话因锁等待超时而失败，应用端通常会重试失败的事务。重试的事务再次进入锁等待，表现为语句长时间处于‘running’状态但无实际进展，实质是在等待锁资源。
- **OB-005** → **OB-014**: 大量长时间running的会话占用了数据库线程池中的工作线程，导致新的连接请求无法立即获取到工作线程，只能在队列中等待，形成线程池队列积压。
- **OB-014** → **OB-016**: 线程池队列中的请求虽然未执行，但数据库进程需要不断进行上下文切换和队列管理。同时，大量因锁等待而‘running’的会话虽然I/O空闲，但其后台进程仍占用CPU进行状态维护和锁检测，导致CPU使用率持续高位。
- **C1-RC-02** → **OB-015**: 业务高峰时段，大量并发短查询涌入，每个查询都需要一个工作线程来处理，迅速消耗完配置的max_connections或线程池容量，达到活跃线程数上限。
- **OB-015** → **OB-016**: 活跃线程数达到上限，大量并发查询同时执行，CPU需要在多个线程间频繁切换并执行计算（如解析、优化、数据检索），导致CPU使用率持续超过90%。

## 误导假设

### 假设 1: B3-RC-02 — DDL操作与DML争AccessExclusiveLock

- 支持该假设的 OB: OB-010, OB-012
- 排除证据: 通过查询`dbe_perf.wait_events`和`pg_stat_activity`，发现阻塞的锁类型主要是`relation`和`tuple`，没有观察到`AccessExclusiveLock`等待事件。同时，检查`pg_stat_activity`中近期没有执行ALTER TABLE、DROP、TRUNCATE等DDL语句的记录，排除了DDL操作引发锁争抢的可能。

### 假设 2: B3-RC-03 — 锁获取顺序不一致致死锁

- 支持该假设的 OB: OB-010, OB-005
- 排除证据: 检查`pg_log`目录下的数据库日志，未发现‘deadlock detected’相关记录。使用`gsql`连接数据库执行`SELECT * FROM dbe_perf.wait_events WHERE wait_event='deadlock';`查询结果为空。锁等待图显示是单一的、由少数长事务引起的链式等待，并非复杂的循环等待，因此排除死锁。

## 诊断过程

### 告警触发 [T+0m]

监控平台触发CPU使用率告警，显示数据库主节点CPU使用率持续超过95%，持续时间超过10分钟。同时，业务侧反馈多个核心交易接口响应缓慢，部分请求超时。

**观察到的现象**: OB-016

### 排查过程 [T+5m]

DBA登录主节点，首先使用`top`命令确认是`gaussdb`进程导致CPU高。随后通过`gsql`连接数据库，检查当前活动会话和资源使用情况。

**观察到的现象**: OB-015, OB-018, OB-005

**执行的命令**:

```sql
top -c -p `pidof gaussdb`
```

```sql
gsql -d postgres -c "SELECT count(*), state FROM pg_stat_activity WHERE pid <> pg_backend_pid() GROUP BY state;"
```

```sql
gsql -d postgres -c "SELECT datname, usename, application_name, state, query FROM pg_stat_activity WHERE state='active' ORDER BY xact_start LIMIT 10;"
```

**关键发现**: 发现大量会话（超过300个）处于‘active’状态，但很多会话的`query`字段显示为简单的UPDATE语句，且`xact_start`时间很早。同时，`pg_stat_activity`中显示活跃线程数接近`max_connections`上限。

**考虑的假设**: B3-RC-02, C1-RC-02
**排除的假设**: 初步排除B3-RC-02，因为活跃会话中没有DDL语句。

### 排查过程 [T+15m]

进一步分析锁等待情况，并检查是否有死锁。同时，分析线程池状态。

**观察到的现象**: OB-010, OB-012, OB-004, OB-014

**执行的命令**:

```sql
gsql -d postgres -c "SELECT locktype, relation::regclass, mode, granted, pid, query FROM pg_locks l JOIN pg_stat_activity a ON l.pid = a.pid WHERE NOT granted ORDER BY pid;"
```

```sql
gsql -d postgres -c "SELECT waiting_pid, waiting_query, blocking_pid, blocking_query, wait_event_type, wait_event FROM dbe_perf.wait_events WHERE wait_event_type='Lock' AND waiting_pid IS NOT NULL;"
```

```sql
gsql -d postgres -c "SHOW thread_pool_status;"
```

**关键发现**: 发现存在大量行锁（`tuple`）和表锁（`relation`）等待。锁等待链的源头是几个`xact_start`在30分钟前的长事务（查询显示为批量数据处理脚本）。线程池状态显示所有工作线程（16*2=32个）均处于忙碌状态，且请求队列中有大量请求积压。业务监控显示大量查询响应时间飙升并超时（lock_timeout=120s）。

**考虑的假设**: B3-RC-01, B3-RC-03, B4-RC-01
**排除的假设**: 排除B3-RC-03，因日志无死锁记录；排除B4-RC-01，线程池配置符合常规，问题根源是线程被长时间占用。

### 根因确认 [T+30m]

综合所有证据，确认根本原因。长事务是引发锁等待链的源头，而突增的业务并发量是导致CPU饱和的直接推手。

**确认根因**: B3-RC-01, C1-RC-02
**证据**: 1. 锁等待链溯源：`dbe_perf.wait_events`清晰显示，阻塞链的根节点是PID为`5501`和`5502`的会话，其事务开始时间远早于其他会话，且执行的是对核心业务表`t_order`的复杂SELECT操作（持有AccessShareLock）。
2. 并发压力证据：`pg_stat_activity`显示，在告警时段，除了被阻塞的会话，还有大量独立的、执行简单点查的会话（约200个）同时运行，这些会话是正常的业务高峰流量，它们消耗了大量CPU和线程资源。
3. 因果汇聚：长事务持锁（B3-RC-01）导致大量更新会话阻塞并长时间占用线程；高并发查询（C1-RC-02）占满剩余线程并消耗CPU。两者共同作用，导致线程池队列积压，所有工作线程要么在执行（消耗CPU），要么在等锁（空转但占线程），最终表现为CPU使用率持续超过90%（OB-016）。

### 修复措施

采取紧急措施终止长事务以解除锁阻塞，并对批量脚本进行优化。同时，与业务方沟通评估并发峰值，考虑临时扩容或优化查询。

**修复操作**:

- 1. 在`gsql`中执行`SELECT pg_terminate_backend(5501);`和`SELECT pg_terminate_backend(5502);`终止源头长事务。
- 2. 锁释放后，监控显示锁等待链消失，线程池队列快速消化，CPU使用率在5分钟内回落至40%左右。
- 3. 联系开发团队，优化批量数据处理脚本，增加分批提交和设置合理的超时时间。
- 4. 建议业务方对非关键批量作业错峰执行，并review数据库的`lock_timeout`和`idle_in_transaction_session_timeout`参数设置。
