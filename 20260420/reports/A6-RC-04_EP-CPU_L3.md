# 存储I/O无响应致线程池耗尽引发CPU告警

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `A6-RC-04_EP-CPU_L3` |
| 生成模式 | direct |
| 根因 | A6-RC-04 — 进程等待I/O响应无超时机制 |
| 表象入口 | OB-016 — CPU使用率持续超过90% |
| 入口组 | EP-CPU |
| 复杂度等级 | L3 (score=7) |
| 链路深度 | 4 |
| 涉及 OB 数 | 5 |
| 误导假设数 | 1 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 分布式
- 节点数: 3
- 数据库版本: GaussDB 6.0
- 关键配置:
  - `max_thread_pool_workers` = `100`
  - `thread_pool_attr` = `'16,100,2'`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| A6-RC-04 | RC | 进程等待I/O响应无超时机制 | root_cause |
| OB-005 | OB | 语句长时间running无进展 | intermediate |
| OB-014 | OB | 线程池队列积压 | intermediate |
| OB-015 | OB | 活跃线程数达到配置上限 | intermediate |
| OB-017 | OB | load average超过CPU核数 | intermediate |
| OB-016 | OB | CPU使用率持续超过90% | surface |

### 因果边

- **A6-RC-04** → **OB-005**: 数据库进程因等待存储I/O响应而阻塞，但无超时机制，导致SQL语句状态长期为‘running’但无实际进展。
- **OB-005** → **OB-014**: 大量被I/O阻塞的会话长时间占用线程池中的工作线程，导致新到达的查询请求无法获取线程，在队列中积压。
- **OB-014** → **OB-015**: 线程池队列积压导致所有配置的工作线程（max_thread_pool_workers）均被占用，活跃线程数达到上限。
- **OB-015** → **OB-017**: 大量处于可运行状态（R状态）的线程等待CPU调度，导致操作系统负载平均值（load average）持续超过物理CPU核心数。
- **OB-017** → **OB-016**: 高负载下，操作系统频繁进行线程上下文切换，内核调度器占用大量CPU时间，同时数据库进程在获得CPU时间片后因I/O未就绪而快速让出，加剧CPU空转和系统调用开销，导致整体CPU使用率持续高位。

## 误导假设

### 假设 1: A6-RC-02 — 长事务未提交持续占用资源

- 支持该假设的 OB: OB-005
- 排除证据: 通过 gsql 连接数据库，查询 dbe_perf.session_history 和 pg_stat_activity，发现大量长时间运行的语句并非事务型DML操作（如UPDATE/DELETE），而是简单的SELECT查询。进一步检查 pg_locks 视图，未发现这些会话持有排他锁（ExclusiveLock）或访问独占锁（AccessExclusiveLock）。同时，查询 pg_stat_xact_all_tables 未发现异常高的xact_commit/xact_rollback比例。这些证据排除了长事务持锁阻塞的假设。

## 诊断过程

### 告警触发 [T+0m]

监控平台触发CPU使用率告警，显示某业务区GaussDB集群中一个CN节点的CPU使用率持续超过95%，持续时间超过10分钟。

**观察到的现象**: OB-016

### 排查过程 [T+5m]

DBA首先登录告警节点，使用 top 命令确认系统 load average 高达 48（机器为16核），且大部分CPU消耗在 sys 和 iowait 上。随后连接数据库进行初步诊断。

**观察到的现象**: OB-005, OB-017

**执行的命令**:

```sql
top -H -p `head -1 /proc/`pidof gaussdb`/task | cut -f1`
```

```sql
gsql -p 25308 -d postgres -c "SELECT count(*), state FROM dbe_perf.session_history WHERE schemaname != 'pg_catalog' GROUP BY state;"
```

```sql
gsql -p 25308 -d postgres -c "SELECT count(*) as waiting_count FROM pg_stat_activity WHERE wait_status = 'wait cmd' AND state = 'active';"
```

```sql
gsql -p 25308 -d postgres -c "SELECT pid, query_start, state, query FROM pg_stat_activity WHERE state = 'active' AND now() - query_start > interval '5 minutes' ORDER BY query_start LIMIT 5;"
```

**关键发现**: 1. 操作系统层面大量线程处于可运行状态。2. 数据库内大量会话状态为 'active'。3. 有数十个简单查询语句（如 SELECT * FROM user_table WHERE id=?）已运行超过5分钟但无进展。这符合“语句长时间running无进展”的现象。

**考虑的假设**: A6-RC-02
**排除的假设**: A6-RC-02 (长事务未提交持续占用资源) - 排查发现长时间运行的语句多为简单查询，非长事务DML，且未持有排他锁。

### 排查过程 [T+15m]

DBA怀疑是线程池或锁竞争问题。检查线程池状态和锁信息，并尝试分析进程堆栈。

**观察到的现象**: OB-014, OB-015

**执行的命令**:

```sql
gsql -p 25308 -d postgres -c "SELECT sum(pending_acquire), sum(pending_connect) FROM dbe_perf.thread_pool_status;"
```

```sql
gsql -p 25308 -d postgres -c "SELECT pid, locktype, mode, granted FROM pg_locks WHERE pid IN (SELECT pid FROM pg_stat_activity WHERE state = 'active' AND now() - query_start > interval '5 minutes') ORDER BY pid;"
```

```sql
gstack `pidof gaussdb` | head -50
```

**关键发现**: 1. 线程池 pending_acquire 队列长度很高，表明新请求在等待可用工作线程。2. 长时间运行的会话并未等待锁（granted为t）。3. gstack 显示大量工作线程阻塞在 `pread` 或 `__llt_pread` 系统调用上，指向存储I/O操作。同时，活跃线程数已达到配置上限100。

**考虑的假设**: A6-RC-04, B4-RC-01
**排除的假设**: B4-RC-01 (线程池大小配置不足) - 配置的线程数（100）在平时负载下充足，当前问题是线程被异常占用，而非配置不足。

### 根因确认 [T+25m]

结合进程堆栈和存储性能指标，确认根因。检查底层存储状态。

**确认根因**: A6-RC-04
**证据**: 1. 使用 iostat -x 1 查看，发现对应数据盘的 `await`（平均I/O等待时间）指标异常高，超过500ms，而 `util` 未达100%。2. 联系存储运维团队，确认该时段存储阵列的一个控制器出现短暂故障切换，导致部分I/O路径响应极度缓慢。3. GaussDB进程在发起读数据页的I/O请求后，因存储响应异常缓慢而阻塞在系统调用上，且数据库内核未对此类I/O操作设置超时，导致工作线程被永久挂起。大量线程被挂起耗尽了线程池，引发连锁反应。

### 修复措施

修复存储问题并重启受影响节点以释放被挂起的线程。

**修复操作**:

- 1. 协调存储团队修复控制器故障，恢复存储正常响应。
- 2. 确认存储恢复正常后，使用 cm_ctl 重启受影响的CN节点：`cm_ctl restart -n node_name`。
- 3. 重启后监控CPU使用率、load average、线程池队列均恢复正常。
- 4. (后续优化) 评估并推动存储双活等高可用方案，并关注社区是否有关于I/O超时的相关补丁。
