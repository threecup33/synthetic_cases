# GaussDB分布式集群因内核bug致DN选主失败引发集群不可用

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `A6-RC-03_EP-CLU_L3` |
| 生成模式 | direct |
| 根因 | A6-RC-03 — 内核bug致进程卡在系统调用 |
| 表象入口 | OB-041 — 集群进入不可用状态 |
| 入口组 | EP-CLU |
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
  - `max_connections` = `5000`
  - `wal_receiver_timeout` = `60s`
  - `cmserver_heartbeat_timeout` = `10s`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| A6-RC-03 | RC | 内核bug致进程卡在系统调用 | root_cause |
| OB-047 | OB | strace显示进程卡在系统调用 | intermediate |
| OB-056 | OB | 单DN进程异常退出 | intermediate |
| OB-040 | OB | CM检测到DN下线 | intermediate |
| OB-044 | OB | 选主流程启动未完成 | intermediate |
| OB-041 | OB | 集群进入不可用状态 | surface |

### 因果边

- **A6-RC-03** → **OB-047**: 数据库内核在处理特定类型的WAL日志回放时，因代码缺陷进入死循环，导致备DN的WAL接收进程（walreceiver）在某个系统调用（如futex）上无限等待，进程状态变为D（不可中断睡眠）。
- **OB-047** → **OB-056**: 由于walreceiver进程卡死，无法响应主DN的心跳和WAL发送，导致主DN判定连接异常。同时，备DN的WAL回放进程（startup）因等待walreceiver提供数据也进入等待。最终，备DN的CM代理检测到关键数据库进程无响应，主动将备DN进程组kill掉，进程异常退出。
- **OB-056** → **OB-040**: 集群管理器（CM）通过周期性心跳检测发现备DN进程消失，节点状态从‘Normal’变为‘Down’，并记录DN下线的告警事件。
- **OB-040** → **OB-044**: 在分布式部署中，DN节点下线触发CM启动选主流程，尝试在剩余的DN副本中选举新的主DN。但由于内核bug具有触发条件，在新选出的主DN启动并尝试回放WAL时，同样触发了该bug，导致其walreceiver进程也卡住，进而使新主DN启动失败。CM反复尝试选主，但每次新主都因同样原因无法成功启动并提供服务。
- **OB-044** → **OB-041**: 选主流程始终无法完成，导致整个集群没有可用的主DN。CN节点无法连接到任何可用的主DN，所有依赖该DN分片的业务SQL均报连接失败，集群对外表现为不可用状态。

## 误导假设

### 假设 1: A6-RC-02 — 长事务未提交持续占用资源

- 支持该假设的 OB: OB-005, OB-010
- 排除证据: DBA通过gsql连接CN，查询`dbe_perf.session_stat_activity`视图，发现确实存在一些长时间running的查询（OB-005），并且有锁等待（OB-010）。但进一步分析，这些锁等待的阻塞源头PID对应的会话，其`state`并非‘active’，而是‘idle in transaction’。使用`pg_catalog.pg_blocking_pids`和`pg_terminate_backend`尝试终止疑似长事务后，集群状态并未恢复。同时，检查`pg_catalog.pg_stat_activity`中`xact_start`时间，未发现持续数小时未提交的巨型事务。最关键的是，CM日志显示DN是进程被kill后重启失败，而非单纯因资源被占用而僵死，排除了长事务阻塞导致DN无响应的可能。

## 诊断过程

### 告警触发 [T+0m]

监控平台触发‘集群状态异常’告警。DBA查看集群管理界面，显示集群状态为‘不可用’。业务应用日志大量报错‘Connection refused’或‘No available DN to connect’。

**观察到的现象**: OB-041

### 排查过程 [T+5m]

DBA首先通过cm_ctl工具检查集群状态。发现其中一个分片（shard）的DN实例状态异常。

**观察到的现象**: OB-040, OB-044, OB-005, OB-010

**执行的命令**:

```sql
cm_ctl query -Cv
```

```sql
cm_ctl check
```

```sql
gsql -d postgres -c "SELECT * FROM dbe_perf.session_stat_activity WHERE state='active' AND wait_event_type IS NOT NULL;"
```

**关键发现**: `cm_ctl query`显示集群中分片1的备DN状态为‘Down’，主DN状态为‘Unknown’。CM正在持续尝试为分片1选主但失败。`gsql`查询CN发现大量活跃会话在等待‘DN连接’。初步怀疑是长事务或锁竞争导致DN僵死。

**考虑的假设**: A6-RC-02
**排除的假设**: A6-RC-02 (见red_herrings中的详细证据)

### 根因确认 [T+25m]

排除长事务假设后，DBA登录到故障分片所在物理机，检查DN日志并分析进程状态。

**执行的命令**:

```sql
tail -100f /gaussdb/data/dn1/pg_log/postgresql-*.log
```

```sql
ps aux | grep gaussdb
```

```sql
strace -p <walreceiver_pid>
```

```sql
grep -r "futex" /proc/<walreceiver_pid>/stack
```

**确认根因**: A6-RC-03
**证据**: 1. DN日志显示备DN在退出前，walreceiver进程有大量重复的‘receiving replication data’日志，然后进程被CM代理终止。新主DN启动日志显示，在尝试连接源端接收WAL时，进程卡住无后续日志。2. 在备DN主机上，使用`strace`附着到新启动主DN的walreceiver进程（PID），发现其反复卡在`futex(..., FUTEX_WAIT, ...)`系统调用上，没有任何进展。3. 检查`/proc/<pid>/stack`，内核栈显示停留在与WAL解析和锁竞争相关的内核函数中。结合多次选主新DN均在同一环节卡死，且无其他资源竞争（CPU/IO正常），高度怀疑是数据库内核在处理特定序列的WAL日志时触发了bug，导致进程在内核态陷入死锁或无限循环。

### 修复措施

确认为内核bug后，采取临时规避措施并上报问题。

**修复操作**:

- 1. 联系研发团队，提供strace日志和core文件（如果生成），确认是已知bug（特定版本在混合使用DML与特定DDL时产生的WAL日志序列问题）。
- 2. 作为临时解决方案，从更早的健康备份中恢复受影响的分片数据，避开触发bug的WAL日志段。使用`gs_basebackup`从同分片另一个未受影响的备DN（如果存在）重建故障DN。
- 3. 应用研发提供的热补丁包，升级受影响DN的内核模块。
- 4. 重启CM和DN，监控选主流程完成，集群状态恢复‘Normal’。
