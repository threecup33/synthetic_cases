# 长事务持锁阻塞业务导致CPU告警

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `A6-RC-02_EP-CPU_L2` |
| 生成模式 | direct |
| 根因 | A6-RC-02 — 长事务未提交持续占用资源 |
| 表象入口 | OB-016 — CPU使用率持续超过90% |
| 入口组 | EP-CPU |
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
  - `max_connections` = `1000`
  - `thread_pool_attr` = `'16,2, (cn,64,4)'`
  - `lockwait_timeout` = `20min`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| A6-RC-02 | RC | 长事务未提交持续占用资源 | root_cause |
| OB-010 | OB | 锁等待出现 | intermediate |
| OB-014 | OB | 线程池队列积压 | intermediate |
| OB-016 | OB | CPU使用率持续超过90% | surface |

### 因果边

- **A6-RC-02** → **OB-010**: 一个长时间未提交的事务持有了某些表的锁（如AccessExclusiveLock），后续需要访问这些表的DML/DDL操作（如UPDATE、ALTER TABLE）被阻塞，进入锁等待状态。
- **OB-010** → **OB-014**: 大量被锁阻塞的会话长时间占用数据库连接和线程池中的工作线程，导致线程池资源被耗尽。新的客户端连接请求无法获取到工作线程，只能在队列中等待，形成队列积压。
- **OB-014** → **OB-016**: 线程池队列中的大量请求虽然未执行，但数据库进程（gaussdb）仍在不断进行上下文切换、尝试调度和检查锁状态，这些管理开销消耗了大量CPU资源，导致系统CPU使用率持续处于高位。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发CPU使用率告警，显示数据库主节点CPU使用率持续超过95%，持续时间超过10分钟。业务侧反馈核心交易接口响应缓慢。

**观察到的现象**: OB-016

### 排查过程 [T+5m]

登录主节点，首先使用top命令确认是gaussdb进程消耗了大量CPU。然后通过gsql连接数据库，检查当前活动会话和锁等待情况。

**观察到的现象**: OB-010, OB-014

**执行的命令**:

```sql
top -c -p `pidof gaussdb`
```

```sql
gsql -d postgres -p 26000 -c "SELECT pid, state, query, xact_start, now()-xact_start as duration FROM pg_stat_activity WHERE state != 'idle' ORDER BY duration DESC;"
```

```sql
gsql -d postgres -p 26000 -c "SELECT w.locktype, w.relation::regclass, w.mode, w.pid as waiting_pid, w.query as waiting_query, b.pid as blocking_pid, b.query as blocking_query, b.xact_start as blocking_xact_start FROM pg_locks w JOIN pg_locks b ON w.database = b.database AND w.relation = b.relation AND w.page = b.page AND w.tuple = b.tuple AND w.virtualxid = b.virtualxid AND w.transactionid = b.transactionid AND w.classid = b.classid AND w.objid = b.objid AND w.objsubid = b.objsubid WHERE NOT w.granted AND b.granted AND w.pid != b.pid;"
```

```sql
gsql -d postgres -p 26000 -c "SELECT * FROM dbe_perf.thread_wait_status WHERE wait_status = 'wait cmd';"
```

**关键发现**: 1. 发现一个事务（pid=8848）已运行超过2小时，其查询是一个复杂的UPDATE语句，涉及多张大表。2. 该事务持有了多张表的AccessExclusiveLock。3. 有超过50个会话在等待这些锁，状态为'active'但实际被阻塞。4. dbe_perf.thread_wait_status显示大量线程状态为'wait cmd'，且thread_pool的队列长度（pending）非常高。

**考虑的假设**: C1-RC-01, C1-RC-05
**排除的假设**: C1-RC-01 (大量并发全表扫描)：检查pg_stat_statements未发现大量新的全表扫描查询。C1-RC-05 (大量复杂排序/聚合)：被阻塞的查询类型多样，不全是排序/聚合，且CPU高时大部分查询实际未执行。

### 根因确认 [T+25m]

进一步分析阻塞链的源头，确认是长事务持锁导致。检查该长事务的详细信息，并关联应用日志。

**确认根因**: A6-RC-02
**证据**: 1. 查询显示阻塞源pid=8848的事务xact_start时间为2小时前，与应用日志中一个批量数据订正任务开始时间吻合。2. 该任务代码存在缺陷，在事务中执行了UPDATE后，未及时提交，而是继续执行其他耗时逻辑（如调用外部API），导致事务长时间打开并持有锁。3. 命令 `SELECT pg_blocking_pids(8848);` 返回空，证明8848是阻塞链的根。大量后续业务请求因等待其释放的锁而被阻塞，进而耗尽线程池资源并引发高CPU开销。

### 修复措施

与开发团队确认后，决定终止该长事务以快速恢复业务。随后推动应用侧修复代码逻辑，将事务粒度缩小。

**修复操作**:

- 使用超级用户执行 `SELECT pg_terminate_backend(8848);` 终止阻塞源头事务。
- 监控显示锁等待立即消失，线程池队列快速清空，CPU使用率在1分钟内下降至正常水平（~30%）。
- 与开发团队复盘，要求其修改数据订正任务：将大事务拆分为小批次提交，避免长时间持锁；将事务外的业务逻辑移到事务外执行。
- 建议业务侧设置 `idle_in_transaction_session_timeout` 参数，自动清理空闲时间过长的长事务。
