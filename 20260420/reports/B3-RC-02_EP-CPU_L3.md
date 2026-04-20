# 业务高峰期DDL加列操作引发级联锁等待致CPU饱和

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `B3-RC-02_EP-CPU_L3` |
| 生成模式 | direct |
| 根因 | B3-RC-02 — DDL操作与DML争AccessExclusiveLock |
| 表象入口 | OB-016 — CPU使用率持续超过90% |
| 入口组 | EP-CPU |
| 复杂度等级 | L2 (score=7) |
| 链路深度 | 4 |
| 涉及 OB 数 | 5 |
| 误导假设数 | 1 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 主备
- 节点数: 2
- 数据库版本: openGauss 5.0.0
- 关键配置:
  - `lock_timeout` = `120s`
  - `max_thread_pool_size` = `500`
  - `max_connections` = `1000`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| B3-RC-02 | RC | DDL操作与DML争AccessExclusiveLock | root_cause |
| OB-010 | OB | 锁等待出现 | intermediate |
| OB-012 | OB | 锁等待时间超过lock_timeout | intermediate |
| OB-014 | OB | 线程池队列积压 | intermediate |
| OB-015 | OB | 活跃线程数达到配置上限 | intermediate |
| OB-016 | OB | CPU使用率持续超过90% | surface |

### 因果边

- **B3-RC-02** → **OB-010**: 运维人员在业务高峰期对核心大表执行ALTER TABLE ADD COLUMN操作，该DDL需要获取AccessExclusiveLock。同时，大量并发的业务DML（UPDATE/DELETE）正在该表上运行，这些DML持有AccessShareLock或RowExclusiveLock。AccessExclusiveLock与这些锁互斥，导致DDL操作被阻塞，同时后续试图访问该表的DML也因等待DDL释放锁而被阻塞，形成锁等待链。
- **OB-010** → **OB-012**: 由于DDL操作被长时间阻塞，后续所有需要访问该表的DML事务都被卡在锁等待队列中。这些事务的等待时间持续累积，最终超过了数据库配置的lock_timeout（默认120秒），导致大量查询因锁等待超时而失败，并回滚。
- **OB-012** → **OB-014**: 大量DML因锁等待超时而失败回滚，但应用端未做重试或重试间隔极短，导致相同SQL被快速重新发起。这些新请求进入数据库线程池队列，由于持有锁的DDL仍未完成，新请求继续进入锁等待，线程池中的工作线程被大量处于‘waiting’状态的会话占用，新连接请求开始在队列中积压。
- **OB-014** → **OB-015**: 线程池队列持续积压，数据库为处理积压的请求，尝试分配更多工作线程。由于max_thread_pool_size和max_connections配置有限，活跃的工作线程数很快达到配置上限，无法再创建新线程处理请求。
- **OB-015** → **OB-016**: 达到上限的活跃线程全部处于‘active’或‘waiting’状态，持续消耗CPU资源进行锁管理、超时检查、以及处理那些未涉及锁争抢但仍在运行的其他查询。系统调度器频繁进行上下文切换，且大量线程在自旋等待锁，导致用户态CPU使用率持续飙升至90%以上，系统负载（load average）同步升高。

## 误导假设

### 假设 1: B3-RC-01 — 长事务未及时提交持锁

- 支持该假设的 OB: OB-010, OB-012
- 排除证据: 通过gsql连接数据库，查询dbe_perf.wait_events视图和pg_stat_activity视图，发现大量会话在等待`relation`类型的锁，且`locktag`字段指向同一个OID。进一步查询`select pg_relation_filepath(oid), relname from pg_class where oid = <LOCKTAG_OID>;`确认是业务表`t_order`。然后查询`select * from pg_locks where relation = <TABLE_OID> and mode = 'AccessExclusiveLock';`发现该锁由一个`ALTER TABLE`语句持有，其`pid`对应的`pg_stat_activity`中`state`为`active`，但`wait_event_type`为`Lock`，说明它也在等待。再查询`select * from pg_locks where pid = <ALTER_PID>;`发现它在等待一个`ShareLock`。最终通过`select pg_blocking_pids(<ALTER_PID>);`找到阻塞链源头，是一个长时间运行的`SELECT COUNT(*) FROM t_order ...`查询。但该查询持有的是`AccessShareLock`，它只会阻塞DDL，不会阻塞DML。而当前大量DML被阻塞，说明存在一个更强的锁请求（即DDL本身）阻塞了它们。因此，根本阻塞源是那个请求`AccessExclusiveLock`的`ALTER TABLE`语句，而非一个持锁的长事务。长事务（COUNT查询）只是一个间接因素，它阻塞了DDL，但根因是DDL与DML的锁竞争。

## 诊断过程

### 告警触发 [T+0m]

监控平台触发CPU使用率告警，显示数据库主节点CPU使用率持续超过95%，持续5分钟。同时，业务侧反馈多个核心交易接口响应超时，错误日志中出现大量`canceling statement due to lock timeout`报错。

**观察到的现象**: OB-016

### 排查过程 [T+5m]

DBA首先通过gsql连接数据库，检查当前活跃会话和资源使用情况。

**观察到的现象**: OB-010, OB-015, OB-016

**执行的命令**:

```sql
gsql -d postgres -c "SELECT count(*), state FROM pg_stat_activity WHERE pid <> pg_backend_pid() GROUP BY state;"
```

```sql
gsql -d postgres -c "SELECT wait_event_type, wait_event, count(*) FROM dbe_perf.wait_events WHERE wait_event_type != 'Activity' GROUP BY 1,2 ORDER BY 3 DESC LIMIT 10;"
```

```sql
gsql -d postgres -c "SELECT * FROM pg_thread_wait_status WHERE wait_status = 'wait cmd' OR wait_status LIKE '%lock%';"
```

```sql
top -H -p `head -1 /proc/`pidof gaussdb`/task | awk '{print $1}'`
```

**关键发现**: 发现大量会话状态为`active`但等待事件为`Lock`。`pg_thread_wait_status`显示数百个线程在等待`LWLock`或`Relation`锁。操作系统层面看到大量gaussdb线程处于`S`（睡眠）状态，但可运行队列很长，导致CPU sys和us都很高。初步判断存在严重的锁竞争。

**考虑的假设**: B3-RC-01, B3-RC-02
**排除的假设**: B3-RC-01 (被排除，证据见red_herrings部分)

### 根因确认 [T+15m]

深入分析锁等待链，定位到具体的阻塞对象和语句。

**确认根因**: B3-RC-02
**证据**: 1. 执行 `gsql -d postgres -c "SELECT pid, locktype, mode, granted, relation::regclass, page, tuple FROM pg_locks WHERE pid IN (SELECT pid FROM pg_stat_activity WHERE wait_event_type = 'Lock') AND relation IS NOT NULL ORDER BY pid;"` 发现大量会话在等待`t_order`表上的`AccessExclusiveLock`。
2. 执行 `gsql -d postgres -c "SELECT pid, query, state, wait_event_type, wait_event FROM pg_stat_activity WHERE pid IN (SELECT pid FROM pg_locks WHERE relation = (SELECT oid FROM pg_class WHERE relname = 't_order') AND mode = 'AccessExclusiveLock' AND granted = false);"` 找到正在请求该锁的会话，其`query`字段显示为 `ALTER TABLE t_order ADD COLUMN new_col INT DEFAULT 0;`。
3. 该ALTER语句的`wait_event_type`也是`Lock`，说明它也在等待。通过`pg_blocking_pids()`函数追溯，发现它被一个运行了30分钟的`SELECT COUNT(*) FROM t_order WHERE create_time > now() - interval '1 day'` 查询阻塞（该查询持有`AccessShareLock`）。
4. 因此，锁等待链为：长查询(AccessShareLock) -> DDL(AccessExclusiveLock) -> 大量并发DML(需要RowExclusiveLock等)。DDL操作因等待长查询而挂起，但其已发出的`AccessExclusiveLock`请求阻塞了所有后续DML，导致级联锁等待和资源耗尽。

### 修复措施

采取紧急措施解除锁等待，并制定规范避免重现。

**修复操作**:

- 1. **紧急干预**：与业务方确认后，使用 `SELECT pg_terminate_backend(<长查询PID>);` 终止了持有`AccessShareLock`的COUNT查询。DDL操作随即获得锁并快速执行完毕，锁链解除。
- 2. **监控恢复**：锁释放后，观察到积压的线程池请求被快速处理，CPU使用率在2分钟内回落至正常水平（<30%）。
- 3. **规范制定**：制定运维规范，禁止在业务高峰期对核心表执行DDL。所有DDL需在变更窗口执行，且执行前必须使用 `SELECT count(*) FROM pg_stat_activity WHERE query LIKE '%<表名>%' AND state = 'active';` 确认无活跃查询，或使用 `LOCK TABLE <表名> IN SHARE MODE;` 快速探测锁冲突。
- 4. **参数优化**：评估后将`lock_timeout`从120s调整为30s，让被锁住的查询更快失败，避免线程池长时间被无效等待占用。
