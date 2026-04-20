# 存储I/O瓶颈与无超时等待导致线程池队列积压

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `A6-RC-04_EP-THR_L4` |
| 生成模式 | direct |
| 根因 | A6-RC-04 — 进程等待I/O响应无超时机制 |
| 表象入口 | OB-014 — 线程池队列积压 |
| 入口组 | EP-THR |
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
  - `max_connections` = `1000`
  - `thread_pool_attr` = `'16, 256'`
  - `lockwait_timeout` = `20min`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| A6-RC-04 | RC | 进程等待I/O响应无超时机制 | root_cause |
| B2-RC-02 | RC | 存储子系统被并发任务挤占致I/O排队 | root_cause |
| OB-031 | OB | 存储读写延迟突增 | intermediate |
| OB-028 | OB | 磁盘I/O等待率高（await持续高） | intermediate |
| OB-005 | OB | 语句长时间running无进展 | intermediate |
| OB-018 | OB | pg_stat_activity显示大量active查询 | intermediate |
| OB-015 | OB | 活跃线程数达到配置上限 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | intermediate |
| OB-014 | OB | 线程池队列积压 | surface |

### 因果边

- **A6-RC-04** → **OB-005**: 数据库进程在执行查询时，因底层存储I/O响应缓慢而进入等待状态，且该等待无超时机制，导致进程长时间处于‘running’状态但无实际进展。
- **B2-RC-02** → **OB-031**: 存储阵列因同时处理大量备份任务和业务查询，I/O队列深度饱和，导致读写延迟显著升高。
- **OB-031** → **OB-028**: 存储读写延迟的突增，在操作系统层面表现为磁盘设备的平均等待时间（await）持续处于高位。
- **OB-028** → **OB-005**: 高磁盘I/O等待时间直接导致依赖磁盘读写的数据库查询语句执行缓慢，长时间处于运行状态。
- **OB-005** → **OB-018**: 大量因I/O等待而卡住的查询持续占用数据库连接，导致pg_stat_activity视图中显示大量状态为‘active’的会话。
- **OB-018** → **OB-015**: 每个活跃的数据库连接在GaussDB线程池模式下会占用一个工作线程，大量活跃连接耗尽了配置的线程池资源。
- **OB-015** → **OB-004**: 线程池满后，新的查询请求无法立即获得执行线程，必须在队列中等待，导致查询的整体响应时间（包括排队时间）异常升高。
- **OB-004** → **OB-014**: 查询响应时间恶化，处理速度跟不上请求到达速度，导致线程池的等待队列不断积压新的连接请求。

## 误导假设

### 假设 1: A6-RC-02 — 长事务未提交持续占用资源

- 支持该假设的 OB: OB-005, OB-018, OB-015
- 排除证据: 使用gsql连接数据库，查询`dbe_perf.session_stat`和`pg_stat_activity`，未发现持有锁时间过长的`idle in transaction`会话。同时，检查`pg_locks`视图，未发现大量被阻塞的锁请求。排除了长事务持锁阻塞其他会话的假设。

### 假设 2: A6-RC-03 — 内核bug致进程卡在系统调用

- 支持该假设的 OB: OB-005, OB-046
- 排除证据: 对几个疑似卡住的数据库后端进程（pid）使用`strace -p <pid>`进行跟踪，发现这些进程反复卡在`pread64`或`pwrite64`系统调用上，等待返回，并未卡在某个特定的、异常的系统调用。同时，检查操作系统内核日志（/var/log/messages）无相关Oops或BUG报错。这表明是I/O子系统的问题，而非内核bug导致的进程挂起。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发告警，显示业务应用连接GaussDB集群超时，错误日志中出现大量'connection timeout'。通过CM管理界面查看，集群状态为'Degraded'，具体表现为CN节点线程池队列积压告警。

**观察到的现象**: OB-014, OB-043

### 排查过程 [T+5m]

DBA首先登录到告警的CN节点，使用gsql检查数据库状态。发现连接缓慢，执行简单查询`SELECT 1;`也需数秒。检查线程池状态和当前活动会话。

**观察到的现象**: OB-015, OB-018, OB-005

**执行的命令**:

```sql
gsql -d postgres -c "SELECT * FROM dbe_perf.thread_wait_status;"
```

```sql
gsql -d postgres -c "SELECT count(*), state FROM pg_stat_activity WHERE pid <> pg_backend_pid() GROUP BY state;"
```

```sql
gsql -d postgres -c "SELECT * FROM pg_stat_activity WHERE state = 'active' ORDER BY xact_start LIMIT 5;"
```

```sql
cm_ctl query -Cvid all
```

**关键发现**: 1. `thread_wait_status`显示所有16个工作线程均为'active'状态，等待队列长度超过200。2. `pg_stat_activity`中状态为'active'的会话数达到256（等于线程池最大并发数），且这些会话的`query_start`时间都在几分钟前，但查询并未完成。3. CM显示所有DN节点状态为'Normal'，集群降级是因为CN服务响应异常。

**考虑的假设**: A6-RC-02, B3-RC-01
**排除的假设**: A6-RC-02：通过检查`pg_locks`和`pg_stat_activity`，未发现长时间未提交的事务。

### 排查过程 [T+15m]

怀疑是锁竞争或底层I/O问题。检查锁信息和操作系统资源。同时，考虑到部分会话长时间'active'但无进展，怀疑进程可能'hang'住。

**观察到的现象**: OB-028, OB-031

**执行的命令**:

```sql
gsql -d postgres -c "SELECT locktype, relation::regclass, mode, granted, pid, pg_blocking_pids(pid) FROM pg_locks WHERE pid IN (SELECT pid FROM pg_stat_activity WHERE state = 'active') ORDER BY granted, pid;"
```

```sql
iostat -xmt 2
```

```sql
top -b -n 1 | head -20
```

```sql
ps aux | grep -E '(gaussdb|postgres)' | grep -v grep
```

**关键发现**: 1. 锁查询显示只有少数正常的行锁和对象锁，无大规模锁等待链。2. `iostat`显示数据盘(`/dev/sdb`)的`util`持续100%，`await`高达500ms以上。3. CPU使用率不高。4. 数据库进程状态均为'S'（睡眠），但多数在等待I/O。

**考虑的假设**: A6-RC-03, C4-RC-01
**排除的假设**: A6-RC-03：使用strace跟踪几个后端进程，发现卡在磁盘读写的系统调用，等待返回，非内核bug特征。

### 根因确认 [T+25m]

深入排查高I/O等待的根源。检查是否有异常后台任务（如备份、VACUUM FULL）或存储层问题。

**执行的命令**:

```sql
gsql -d postgres -c "SELECT pid, query_start, state_change, query FROM pg_stat_activity WHERE backend_type = 'background worker' AND query LIKE '%backup%' OR query LIKE '%vacuum%';"
```

```sql
ssh storage_node "sar -d 1 5"
```

```sql
检查存储阵列管理界面告警日志
```

**关键发现**: 1. 发现两个`gs_basebackup`进程正在从该CN节点所在的存储卷进行全量备份，开始时间与问题发生时间吻合。2. 存储阵列管理界面显示，承载数据库数据的LUN在问题时段IOPS和带宽均达到上限，且队列深度饱和。3. GaussDB的I/O等待机制无超时，导致前端查询进程无限期等待缓慢的存储响应。

**确认根因**: A6-RC-04, B2-RC-02
**证据**: 两个根因汇聚：1. (A6-RC-04) GaussDB进程在发起I/O请求后，因无超时机制，在存储响应极端缓慢时永久等待。2. (B2-RC-02) 存储阵列因同时处理并发的`gs_basebackup`任务和正常业务I/O，达到性能瓶颈，导致所有I/O请求延迟飙升。两者结合导致大量工作线程被卡住，线程池耗尽。

### 修复措施

临时解决：协调暂停`gs_basebackup`备份任务。长期解决：1. 调整备份策略，错开业务高峰，并考虑使用增量备份。2. 评估存储性能，必要时升级或优化存储配置。3. 向研发团队反馈，评估为特定I/O操作（如检查点、备份读）增加可配置超时的必要性。

**修复操作**:

- 通过作业调度系统立即停止正在运行的`gs_basebackup`进程。
- 监控存储I/O指标，确认`await`和`util`恢复正常。
- 观察CN节点线程池队列逐渐消化，活跃连接数下降。
- 修订运维规范，明确备份时间窗口。
