# 存储I/O无响应致线程池耗尽引发查询超时

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `A6-RC-04_EP-QRY_L3` |
| 生成模式 | direct |
| 根因 | A6-RC-04 — 进程等待I/O响应无超时机制 |
| 表象入口 | OB-004 — 查询响应时间异常升高 |
| 入口组 | EP-QRY |
| 复杂度等级 | L2 (score=7) |
| 链路深度 | 4 |
| 涉及 OB 数 | 5 |
| 误导假设数 | 1 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 分布式
- 节点数: 6
- 数据库版本: GaussDB 6.0
- 关键配置:
  - `max_thread_pool_size` = `200`
  - `thread_pool_attr` = `'16,200,2'`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| A6-RC-04 | RC | 进程等待I/O响应无超时机制 | root_cause |
| OB-047 | OB | strace显示进程卡在系统调用 | intermediate |
| OB-005 | OB | 语句长时间running无进展 | intermediate |
| OB-014 | OB | 线程池队列积压 | intermediate |
| OB-015 | OB | 活跃线程数达到配置上限 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | surface |

### 因果边

- **A6-RC-04** → **OB-047**: 数据库后端进程在执行查询时，需要从存储读取数据页。当底层存储（如SAN/NAS）出现I/O响应延迟或故障时，进程在read()/pread()等系统调用上等待，而数据库内核未设置I/O等待超时，导致进程无限期挂起。
- **OB-047** → **OB-005**: 由于进程在系统调用层面被挂起，无法继续执行查询逻辑，因此在数据库层面，该查询会话的状态持续显示为‘active’且运行时间不断增长，但没有任何进展。
- **OB-005** → **OB-014**: 线程池模型下，每个活跃查询会占用一个工作线程。被I/O挂起的线程无法释放，导致后续到达的查询请求无法立即获得工作线程，只能在队列中等待，形成积压。
- **OB-014** → **OB-015**: 随着越来越多的查询因等待I/O而被挂起，所有配置的工作线程（max_thread_pool_size）逐渐被占满，活跃线程数达到上限，系统无法再分配新的线程处理请求。
- **OB-015** → **OB-004**: 当所有工作线程被挂起且队列积压时，新到达的查询请求要么在队列中长时间等待，要么因线程池满而被快速拒绝（取决于配置），导致整体查询响应时间（包括等待时间和执行时间）异常升高，用户体验到服务变慢或超时。

## 误导假设

### 假设 1: A6-RC-02 — 长事务未提交持续占用资源

- 支持该假设的 OB: OB-005, OB-010
- 排除证据: 通过 gsql 连接数据库，查询 dbe_perf.session_stat 和 pg_stat_activity，发现长时间运行的会话并非处于事务空闲（idle in transaction）状态，且其 wait_event 并非锁等待。进一步查询 pg_locks 和 pg_stat_activity 的关联信息，未发现这些挂起的会话持有阻塞其他会话的锁。排除了长事务持锁导致阻塞的假设。

## 诊断过程

### 告警触发 [T+0m]

应用监控平台触发大量数据库查询超时告警，用户投诉核心业务页面加载缓慢，部分交易失败。DBA登录监控系统，发现多个业务数据库节点的平均查询响应时间（P99）从平时的50ms飙升至10s以上。

**观察到的现象**: OB-004

### 排查过程 [T+5m]

DBA首先登录受影响最严重的一个CN节点，使用gsql连接后检查当前活动会话和系统负载。

**观察到的现象**: OB-005, OB-014, OB-015

**执行的命令**:

```sql
gsql -d postgres -p 25308 -c "SELECT count(*), state FROM dbe_perf.session_stat GROUP BY state;"
```

```sql
gsql -d postgres -p 25308 -c "SELECT pid, query_start, state, wait_event, query FROM pg_stat_activity WHERE state = 'active' ORDER BY query_start LIMIT 10;"
```

```sql
top -H -p `head -1 /gaussdb/data/data_dn1/postmaster.pid`
```

```sql
gsql -d postgres -p 25308 -c "SELECT * FROM dbe_perf.thread_wait_status WHERE thread_name like '%Worker%';"
```

**关键发现**: 发现大量会话状态为‘active’，但已运行数分钟至数十分钟，远超正常执行时间（OB-005）。top命令显示数据库进程CPU占用率很低，但线程数很多。thread_wait_status显示大量Worker线程处于‘IO’等待事件。同时，通过gsql执行简单查询（如SELECT 1）也变得非常缓慢，提示线程池可能已满。

**考虑的假设**: A6-RC-02, B4-RC-02
**排除的假设**: A6-RC-02 (长事务持锁)：通过检查pg_stat_activity和pg_locks，未发现idle in transaction会话或明显的锁等待链。

### 根因确认 [T+25m]

怀疑是底层I/O问题导致进程挂起。选取一个挂起的后端进程PID，使用strace进行跟踪，并检查存储状态。

**确认根因**: A6-RC-04
**证据**: 执行 `strace -p <pid_of_hung_worker>`，发现进程反复卡在 `pread64` 系统调用上，长时间无返回。同时，运维团队反馈存储阵列的一个控制器出现异常，导致部分LUN的I/O路径响应极慢甚至超时。数据库进程在发起读数据页的I/O请求后，因存储故障无法获得响应，而GaussDB内核在该处未设置I/O超时，导致进程永久挂起（OB-047）。一个接一个的工作线程因此被占用，最终耗尽线程池，引发级联故障。

### 修复措施

协调存储团队紧急修复故障控制器，恢复I/O路径。重启受影响的DN实例以释放所有挂起的进程。作为长期改进，评估并测试数据库相关I/O超时参数（如recovery_io_wait_timeout）的适用性，并推动存储层高可用架构优化。

**修复操作**:

- 存储团队切换故障控制器，恢复I/O服务。
- 使用 cm_ctl 依次重启受影响的DN节点：`cm_ctl restart -n <node_name> -D <data_dir>`。
- 监控线程池状态和查询响应时间，确认恢复正常。
