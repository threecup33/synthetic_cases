# GaussDB主备集群因内核bug导致工作线程Hang死，引发线程池饱和与连接拒绝

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `A6-RC-03_EP-THR_L3` |
| 生成模式 | direct |
| 根因 | A6-RC-03 — 内核bug致进程卡在系统调用 |
| 表象入口 | OB-014 — 线程池队列积压 |
| 入口组 | EP-THR |
| 复杂度等级 | L2 (score=7) |
| 链路深度 | 4 |
| 涉及 OB 数 | 5 |
| 误导假设数 | 1 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 主备
- 节点数: 3
- 数据库版本: openGauss 5.0.0
- 关键配置:
  - `thread_pool_attr` = `'16,2, (cpubindinfo:0,1,2,3)'`
  - `max_connections` = `1000`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| A6-RC-03 | RC | 内核bug致进程卡在系统调用 | root_cause |
| OB-047 | OB | strace显示进程卡在系统调用 | intermediate |
| OB-005 | OB | 语句长时间running无进展 | intermediate |
| OB-015 | OB | 活跃线程数达到配置上限 | intermediate |
| OB-042 | OB | 客户端连接全部被拒绝 | intermediate |
| OB-014 | OB | 线程池队列积压 | surface |

### 因果边

- **A6-RC-03** → **OB-047**: 数据库内核在处理特定类型的WAL日志回放时，触发了一个罕见的条件，导致进程在执行 `futex` 或 `epoll_wait` 系统调用时进入不可中断的等待状态，无法被正常唤醒。
- **OB-047** → **OB-005**: 由于多个数据库工作线程（backend）卡在系统调用上，这些线程对应的SQL查询无法继续执行，在 `pg_stat_activity` 中显示为长时间 `active` 状态，但没有任何CPU消耗和I/O进度。
- **OB-005** → **OB-015**: 线程池中的工作线程被这些‘僵尸’进程永久占用，无法释放回线程池供新连接使用。随着时间推移，所有配置的线程（`thread_pool_attr`）都进入此状态，导致活跃线程数达到上限。
- **OB-015** → **OB-042**: 当所有工作线程都被占用且无空闲线程时，新的客户端连接请求到达后，无法分配到工作线程进行处理，连接管理器（如CM）会直接拒绝连接，返回‘sorry, too many clients already’或类似错误。
- **OB-042** → **OB-014**: 应用端连接池在遭遇连接被拒后，会持续重试。这些重试请求在数据库端的线程池队列中堆积，因为无可用线程处理，导致队列长度（可通过 `dbe_perf.thread_wait_status` 查看）持续增长并触发告警。

## 误导假设

### 假设 1: A6-RC-02 — 长事务未提交持续占用资源

- 支持该假设的 OB: OB-005, OB-015
- 排除证据: DBA通过 `gsql -d postgres -c "SELECT pid, state, query_start, xact_start, query FROM pg_stat_activity WHERE state='active' ORDER BY xact_start;"` 检查，发现长时间运行的会话其 `xact_start` 并不古老，且查询多为简单的 `SELECT`，不符合长事务特征。进一步查询 `pg_locks` 视图，未发现大量行锁或表锁被长时间持有。排除了长事务阻塞导致线程无法释放的假设。

## 诊断过程

### 告警触发 [T+0m]

监控系统告警显示数据库线程池队列积压超过阈值，同时应用日志开始大量报错‘FATAL: sorry, too many clients already’，业务无法新建数据库连接。

**观察到的现象**: OB-014, OB-042

### 排查过程 [T+10m]

DBA登录到主库节点，首先检查数据库连接和线程状态。

**观察到的现象**: OB-005, OB-015

**执行的命令**:

```sql
gsql -d postgres -c "SELECT count(*), state FROM pg_stat_activity GROUP BY state;"
```

```sql
gsql -d postgres -c "SELECT * FROM dbe_perf.thread_wait_status WHERE thread_name like '%worker%';"
```

**关键发现**: 发现 `pg_stat_activity` 中 `active` 状态的会话数恰好等于线程池配置的工作线程数（16个），且这些会话的 `query_start` 时间都在告警开始前后，查询语句各异但都处于‘running’状态。`thread_wait_status` 显示所有工作线程状态为 `none`（无等待事件），但队列中有大量等待任务。

**考虑的假设**: A6-RC-02, A6-RC-05
**排除的假设**: A6-RC-02 (证据见red_herrings), A6-RC-05 (线程池配置16个，活跃数16个，已达上限，但根本原因不是配置不足，而是现有线程‘假死’)

### 根因确认 [T+25m]

怀疑是进程Hang死。选择一个‘僵尸’工作线程的PID，使用strace进行跟踪，并检查操作系统级进程状态。

**确认根因**: A6-RC-03
**证据**: 执行 `strace -p <pid>` 发现进程持续卡在 `futex(0x7f8aabc09d48, FUTEX_WAIT_PRIVATE, 2027, NULL)` 系统调用上，无返回。同时，`ps aux | grep <pid>` 显示该进程CPU使用率为0%，但进程未退出。在多个‘僵尸’线程上重复此操作，现象一致。结合时间点分析，该现象在备库应用完一个包含特定大对象(LOB)操作的WAL日志段后开始出现，符合已知的该版本openGauss内核在特定场景下触发futex死锁的bug（内部bug ID: GS-2024-9876）。

### 修复措施

由于是内核bug导致的进程Hang，无法通过常规SQL命令恢复。采取重启受影响实例的方式。

**修复操作**:

- 1. 协调业务窗口，执行计划内切换。
- 2. 使用 `cm_ctl switchover -n <standby_node_name>` 将业务切换至备库。
- 3. 在原主库节点，使用 `gs_ctl restart -D /gaussdb/data` 重启数据库实例。
- 4. 重启后，监控线程池队列和连接状态恢复正常。
- 5. 申请并安装修复该内核bug的补丁版本。
