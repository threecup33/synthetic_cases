# 长事务阻塞致线程池耗尽引发集群不可用

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `A6-RC-02_EP-CLU_L3` |
| 生成模式 | direct |
| 根因 | A6-RC-02 — 长事务未提交持续占用资源 |
| 表象入口 | OB-041 — 集群进入不可用状态 |
| 入口组 | EP-CLU |
| 复杂度等级 | L2 (score=7) |
| 链路深度 | 4 |
| 涉及 OB 数 | 5 |
| 误导假设数 | 1 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 分布式
- 节点数: 3
- 数据库版本: GaussDB 6.0
- 关键配置:
  - `max_thread_pool_size` = `100`
  - `lock_timeout` = `1min`
  - `statement_timeout` = `0`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| A6-RC-02 | RC | 长事务未提交持续占用资源 | root_cause |
| OB-013 | OB | 事务平均持续时间异常长 | intermediate |
| OB-010 | OB | 锁等待出现 | intermediate |
| OB-014 | OB | 线程池队列积压 | intermediate |
| OB-015 | OB | 活跃线程数达到配置上限 | intermediate |
| OB-041 | OB | 集群进入不可用状态 | surface |

### 因果边

- **A6-RC-02** → **OB-013**: 一个或多个事务长时间未提交，导致事务的平均持续时间指标显著升高。
- **OB-013** → **OB-010**: 长事务持有锁（如表锁、行锁）不释放，阻塞后续需要相同锁的DML操作，导致锁等待链产生。
- **OB-010** → **OB-014**: 大量被阻塞的会话在等待锁释放，它们持续占用数据库连接和线程池资源，导致新的连接请求无法立即获得处理线程，开始在队列中积压。
- **OB-014** → **OB-015**: 线程池队列中的请求不断累积，最终所有配置的活跃线程都被长时间运行的查询或等待锁的会话占用，达到 max_thread_pool_size 上限。
- **OB-015** → **OB-041**: 活跃线程数达到上限后，集群管理节点（CM）无法通过正常连接与数据节点（DN）进行心跳检测和状态同步，CM检测到DN失联，判定集群不可用并触发告警。

## 误导假设

### 假设 1: A6-RC-03 — 内核bug致进程卡在系统调用

- 支持该假设的 OB: OB-041, OB-015
- 排除证据: 使用strace -p <pid> 跟踪疑似卡住的DN主进程和几个工作线程，未发现进程长时间阻塞在某个特定的系统调用（如read/write/poll）。同时，检查系统内核版本和已知bug列表，未发现匹配项。进程状态（通过ps aux）显示为‘S’（可中断睡眠）而非‘D’（不可中断睡眠），进一步排除了因内核I/O等问题导致进程卡死的假设。

## 诊断过程

### 告警触发 [T+0m]

监控平台触发告警，显示生产集群状态为“不可用”。通过gs_om -t status --detail查看集群状态，确认CM报告集群进入不可用状态，所有业务连接中断。

**观察到的现象**: OB-041

### 排查过程 [T+5m]

首先检查集群各节点进程状态。使用cm_ctl query -Cvid 查看CM视图，发现所有DN节点状态均为“Unknown”。尝试通过gsql连接任一CN节点，连接被拒绝。登录到其中一个DN主机，检查GaussDB进程存在，但尝试本地连接端口也失败。检查pg_log日志，发现大量“could not accept new connection: server is shutting down”以及线程池相关的“thread pool is full, waiting...”日志。

**观察到的现象**: OB-041, OB-015

**执行的命令**:

```sql
gs_om -t status --detail
```

```sql
cm_ctl query -Cvid
```

```sql
gsql -d postgres -p 25308 -h 127.0.0.1 -c "select 1;"
```

```sql
tail -100 /gaussdb/data/dn1/pg_log/postgresql-2024-*.log
```

**关键发现**: DN进程仍在运行但拒绝新连接，日志提示线程池已满。

**考虑的假设**: A6-RC-03, A6-RC-05, A6-RC-02
**排除的假设**: A6-RC-03 (通过strace和进程状态检查排除)

### 根因确认 [T+20m]

由于无法建立新连接，通过已有后台进程或信号强制进入维护模式进行诊断。首先，检查当前活动会话和锁信息。发现大量会话处于‘active’状态但执行时间极长，且都在等待同一个锁。追踪锁的持有者，定位到一个已运行超过2小时未提交的UPDATE事务。该事务正在批量更新一个大表，持有AccessExclusiveLock，阻塞了后续所有的DDL和部分DML，进而引发了雪崩式的锁等待。

**执行的命令**:

```sql
kill -SIGUSR1 <gaussdb_pid> # 进入单用户维护模式
```

```sql
gsql -d postgres -p 25308 -h 127.0.0.1 -r # 单用户模式连接
```

```sql
SELECT pid, query_start, state, query FROM dbe_perf.session_stat_activity WHERE state != 'idle' ORDER BY query_start;
```

```sql
SELECT locktype, relation::regclass, mode, granted, pid, query FROM dbe_perf.locks l JOIN dbe_perf.session_stat_activity a ON l.pid = a.pid WHERE NOT granted ORDER BY query_start;
```

```sql
SELECT pid, query_start, state, query FROM dbe_perf.session_stat_activity WHERE pid IN (SELECT pid FROM dbe_perf.locks WHERE granted AND mode = 'AccessExclusiveLock');
```

**确认根因**: A6-RC-02
**证据**: 1. 存在一个运行时间超过2小时的UPDATE事务（pid: 8848）。2. 该事务持有对关键业务表‘orders’的AccessExclusiveLock。3. dbe_perf.session_stat_activity显示超过80个会话处于‘active’状态，其wait_event_type均为‘Lock’，wait_event为‘relation’，说明在等待表锁。4. 线程池状态视图（dbe_perf.thread_wait_status）显示所有工作线程均被占用，且大部分线程状态为‘wait lock’。这形成了‘长事务持锁 -> 大量锁等待 -> 线程池耗尽 -> 集群管理心跳失败 -> 集群不可用’的完整证据链。

### 修复措施

在单用户模式下，终止源头长事务以解除阻塞链。随后重启线程池服务，恢复集群正常状态。并制定预防措施。

**修复操作**:

- 在单用户模式下执行：SELECT pg_terminate_backend(8848); -- 终止源头长事务
- 退出单用户模式，等待GaussDB自动恢复线程池和连接处理能力。
- 使用cm_ctl start -n all 确保所有节点被CM重新纳管。
- 后续优化：1. 为批量操作设置合理的statement_timeout。2. 在业务低峰期执行大表DDL。3. 加强监控对长事务（> 10分钟）的告警。
