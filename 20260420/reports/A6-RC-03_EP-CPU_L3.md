# 备DN WAL回放进程因内核bug卡住致CN节点CPU饱和

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `A6-RC-03_EP-CPU_L3` |
| 生成模式 | direct |
| 根因 | A6-RC-03 — 内核bug致进程卡在系统调用 |
| 表象入口 | OB-016 — CPU使用率持续超过90% |
| 入口组 | EP-CPU |
| 复杂度等级 | L3 (score=7) |
| 链路深度 | 4 |
| 涉及 OB 数 | 5 |
| 误导假设数 | 1 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 分布式
- 节点数: 6
- 数据库版本: openGauss 5.0.0
- 关键配置:
  - `thread_pool_attr` = `thread_num=64, group_num=2`
  - `wal_receiver_timeout` = `60s`
  - `recovery_min_apply_delay` = `0`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| A6-RC-03 | RC | 内核bug致进程卡在系统调用 | root_cause |
| OB-047 | OB | strace显示进程卡在系统调用 | intermediate |
| OB-005 | OB | 语句长时间running无进展 | intermediate |
| OB-014 | OB | 线程池队列积压 | intermediate |
| OB-015 | OB | 活跃线程数达到配置上限 | intermediate |
| OB-016 | OB | CPU使用率持续超过90% | surface |

### 因果边

- **A6-RC-03** → **OB-047**: 数据库内核在处理特定类型的WAL日志回放时，由于一个罕见的竞态条件，导致备DN的WAL回放进程（walsender或startup进程）在尝试获取一个内部锁时，错误地进入了一个无限等待状态，卡在了`futex`或`semop`等系统调用上，无法被唤醒。
- **OB-047** → **OB-005**: 卡在系统调用的WAL回放进程无法处理后续的WAL日志，导致备DN上的数据回放停滞。所有依赖该备DN读取最新数据的查询（例如，在分布式架构中，CN需要从该DN读取数据）都会被阻塞，在`pg_stat_activity`中显示为长时间running但无任何进展。
- **OB-005** → **OB-014**: 大量被阻塞的查询长时间占用数据库连接和线程池中的工作线程，导致新的客户端连接请求无法立即获得处理线程，只能在线程池队列中等待，造成队列积压。
- **OB-014** → **OB-015**: 由于积压的请求持续存在，线程池调度器会尝试分配所有可用的工作线程来处理这些请求，导致活跃线程数迅速达到`thread_pool_attr`中配置的`thread_num`上限。
- **OB-015** → **OB-016**: 达到上限的活跃线程全部处于繁忙状态（要么在处理被阻塞的查询，要么在尝试处理新请求），持续进行上下文切换和无效的CPU轮询（例如，等待被hang住的DN响应），导致整个数据库节点的用户态CPU使用率持续飙升至90%以上。

## 误导假设

### 假设 1: A6-RC-02 — 长事务未提交持续占用资源

- 支持该假设的 OB: OB-005, OB-014, OB-015
- 排除证据: DBA通过`gsql`连接到数据库，执行`SELECT pid, query_start, state, query FROM dbe_perf.session_stat WHERE state = 'active' ORDER BY query_start;`，发现大量`running`状态的查询，其`query_start`时间非常接近，并非由某个极早开始的长事务引起。进一步查询`pg_stat_activity`中的`backend_xid`和`backend_xmin`，未发现持有大量事务ID的会话。同时，检查`dbe_perf.transaction`视图，未发现异常长的事务。因此排除了长事务阻塞的假设。

## 诊断过程

### 告警触发 [T+0m]

监控平台触发告警，显示业务接入层（CN节点）的CPU使用率持续超过95%，告警持续10分钟未恢复。同时，业务侧反馈部分查询超时。

**观察到的现象**: OB-016

### 排查过程 [T+5m]

DBA首先登录告警的CN节点，使用`top`命令确认CPU使用率确实很高，且主要是`gaussdb`进程占用。通过`gsql`连接CN，检查当前活动会话。

**观察到的现象**: OB-005, OB-014, OB-015

**执行的命令**:

```sql
top -c -p `pidof gaussdb`
```

```sql
gsql -d postgres -p 25308 -c "SELECT count(*), state FROM dbe_perf.session_stat GROUP BY state;"
```

```sql
gsql -d postgres -p 25308 -c "SELECT pid, query_start, state, query, waiting FROM dbe_perf.session_stat WHERE state = 'active' ORDER BY query_start LIMIT 20;"
```

```sql
gsql -d postgres -p 25308 -c "SELECT datid, pid, application_name, client_addr, state, query FROM pg_stat_activity WHERE state = 'active' AND query NOT LIKE '%pg_stat_activity%';"
```

**关键发现**: 发现大量（超过50个）会话状态为`active`，且`query_start`时间集中在告警开始前后，查询语句多为业务SQL，`waiting`字段为`f`（未在等锁）。这些查询看起来都在运行但无结果返回。线程池监控显示队列深度很高。

**考虑的假设**: A6-RC-02
**排除的假设**: A6-RC-02 (证据见red_herrings部分)

### 排查过程 [T+15m]

排除长事务后，怀疑是底层DN节点异常。使用`cm_ctl`检查集群状态，并登录疑似有问题的DN节点进行检查。发现其中一个备DN状态异常。

**观察到的现象**: OB-047

**执行的命令**:

```sql
cm_ctl query -Cvid
```

```sql
gsql -h <problem_dn_ip> -p 40000 -d postgres -c "SELECT pid, usename, application_name, client_addr, state, query FROM pg_stat_activity WHERE backend_type = 'walsender' OR backend_type = 'startup';"
```

```sql
ssh <problem_dn_host> "ps aux | grep gaussdb | grep -v grep"
```

```sql
ssh <problem_dn_host> "strace -p <walsender_pid> -f -T -tt -o /tmp/strace_walsender.log"
```

**关键发现**: `cm_ctl`显示集群状态正常，但一个备DN的同步状态`sync_state`从`Sync`变成了`Potential`。登录该备DN，发现其WAL回放进程（一个`startup`进程）的CPU使用率为0%，但进程未退出。对该进程执行`strace`，输出显示其持续卡在`futex(..., FUTEX_WAIT, ...)`系统调用上，没有任何进展。

### 根因确认 [T+25m]

结合`strace`结果和数据库日志，确认根因。检查该备DN的`pg_log`目录下的日志，发现在告警时间点附近，有关于WAL回放的内部警告信息。

**确认根因**: A6-RC-03
**证据**: 1. 进程状态：备DN的WAL回放进程（PID: XXXX）`ps`显示状态为`S`（睡眠），CPU为0，`strace`显示其卡在`futex`系统调用，符合进程Hang特征。
2. 排除其他原因：该进程非I/O等待（`iostat`显示磁盘空闲），非锁等待（`pg_locks`无相关锁冲突），也非资源限制。
3. 关联时间线：该进程Hang的时间点与主DN一次批量数据加载作业的提交时间完全吻合，该作业产生了大量WAL。
4. 版本已知问题：查阅openGauss 5.0.0的已知问题列表，发现一个类似的、在特定并发和WAL序列下可能触发内核锁管理模块死锁的bug（Patch ID: XXXXX）。综合以上，确认为内核bug导致进程卡在系统调用。

### 修复措施

由于是内核bug，短期采用重启恢复服务，长期需要升级补丁。

**修复操作**:

- 1. 在业务低峰期，使用`cm_ctl switchover -n <node_id>`触发主备切换，将故障备DN切换为备机，原主DN继续提供服务。切换后，CN节点CPU使用率迅速下降至正常水平。
- 2. 对故障的DN节点（现在是新备DN）执行重启：`cm_ctl restart -n <node_id> -D <data_path>`。重启后，该DN恢复正常同步状态。
- 3. 从官方渠道获取针对该内核bug的补丁，并安排在下一个维护窗口对所有DN节点进行滚动升级。
- 4. 临时调整监控，增加对DN节点WAL回放进程状态的监控，以及`strace`卡住系统调用的检测。
