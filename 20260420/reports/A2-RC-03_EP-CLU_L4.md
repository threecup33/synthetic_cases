# 分布式GaussDB集群因DN网络中断与连接风暴叠加导致服务不可用

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `A2-RC-03_EP-CLU_L4` |
| 生成模式 | direct |
| 根因 | A2-RC-03 — 少数派DN网络中断 |
| 表象入口 | OB-041 — 集群进入不可用状态 |
| 入口组 | EP-CLU |
| 复杂度等级 | L3 (score=11) |
| 链路深度 | 5 |
| 涉及 OB 数 | 7 |
| 误导假设数 | 2 |
| 根因汇聚数 | 2 |

## 环境信息

- 集群类型: 分布式
- 节点数: 5
- 数据库版本: GaussDB 6.0
- 关键配置:
  - `max_connections` = `5000`
  - `thread_pool_attr` = `'16,128,2'`
  - `replconninfo1` = `'localhost=192.168.1.2 localport=5433 remotehost=192.168.1.1 remoteport=5433'`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| A2-RC-03 | RC | 少数派DN网络中断 | root_cause |
| B4-RC-04 | RC | 连接数超过线程池容量 | root_cause |
| OB-039 | OB | 多个DN心跳连续超时 | intermediate |
| OB-040 | OB | CM检测到DN下线 | intermediate |
| OB-043 | OB | 集群进入降级运行状态 | intermediate |
| OB-014 | OB | 线程池队列积压 | intermediate |
| OB-042 | OB | 客户端连接全部被拒绝 | intermediate |
| OB-044 | OB | 选主流程启动未完成 | intermediate |
| OB-041 | OB | 集群进入不可用状态 | surface |

### 因果边

- **A2-RC-03** → **OB-039**: 少数派DN（DN2）与集群管理节点（CM）及多数派DN之间的网络链路中断，导致CM无法通过心跳检测到DN2的存活状态，连续多次心跳探测失败。
- **OB-039** → **OB-040**: CM在连续检测到DN2心跳超时后，根据集群仲裁规则，判定该DN节点已故障，将其标记为下线状态，并更新集群元数据。
- **OB-040** → **OB-043**: 由于一个DN被标记下线，集群不再具备完整的副本集，但多数派DN（DN1, DN3）仍存活，集群自动进入降级运行状态，仅提供有限服务能力。
- **B4-RC-04** → **OB-014**: 业务应用因网络抖动导致连接池重连逻辑触发，短时间内向存活的CN节点发起大量新连接请求，超过了CN节点线程池的最大容量，新连接请求在队列中积压。
- **OB-014** → **OB-042**: CN节点的线程池队列已满，无法分配新的工作线程来处理新的客户端连接请求，导致所有新的客户端连接尝试都被拒绝，返回连接失败错误。
- **OB-043** → **OB-044**: 在降级状态下，集群管理服务（CM）尝试在存活的DN中重新选出一个主DN以恢复完整服务。但由于网络分区，少数派DN（DN2）虽然失联但进程仍在运行，可能干扰选主共识，导致选主流程因无法达成多数派共识而无法完成。
- **OB-042** → **OB-041**: 客户端连接被全部拒绝，意味着数据库对外服务完全中断，从业务视角看，集群已不可用。
- **OB-044** → **OB-041**: 选主流程无法完成，导致集群在降级后无法恢复出一个可写的主DN，整个集群处于既不能接受新连接，也无法提供读写服务的完全不可用状态。

## 误导假设

### 假设 1: A2-RC-02 — 少数派DN磁盘故障

- 支持该假设的 OB: OB-040, OB-043
- 排除证据: 通过SSH登录到故障DN2主机，检查磁盘状态（`df -h`，`dmesg | grep -i error`）未发现磁盘空间满或I/O错误。尝试在DN2本地启动GaussDB单机模式（`gs_ctl start -D /gaussdb/data/dn2 -M standby`），数据库进程可以启动并打开数据文件，说明数据文件未损坏，磁盘基本功能正常。故障现象更符合网络中断的特征。

### 假设 2: A1-RC-01 — DN工作负载内存突增超出上限

- 支持该假设的 OB: OB-040, OB-043
- 排除证据: 检查故障前DN2的监控指标（通过历史监控数据或`dbe_perf.session_memory`视图的残留信息），未发现内存使用率有异常尖峰。登录DN2主机，检查操作系统日志（`/var/log/messages`）和GaussDB日志（`/gaussdb/data/dn2/pg_log/`），均无OOM Killer记录或数据库因内存不足而崩溃的日志。使用`top`和`free -m`命令查看，DN2主机当前仍有充足可用内存，且GaussDB进程内存占用稳定。

## 诊断过程

### 告警触发 [T+0m]

监控平台触发“集群状态异常”告警，显示集群状态为“不可用”。业务侧反馈所有数据库连接失败，应用日志显示“FATAL: sorry, too many clients already”或“Connection refused”错误。

**观察到的现象**: OB-041

### 排查过程 [T+5m]

DBA首先通过集群管理工具检查整体状态，发现集群处于异常态。随后登录到各节点进行详细排查，试图定位故障根源。

**观察到的现象**: OB-040, OB-043, OB-014, OB-042

**执行的命令**:

```sql
cm_ctl query -Cvid
```

```sql
gsql -h 192.168.1.10 -p 5432 -d postgres -c "SELECT * FROM pgxc_node;"
```

```sql
gsql -h 192.168.1.10 -p 5432 -d postgres -c "SELECT * FROM dbe_perf.thread_wait_status;"
```

```sql
gsql -h 192.168.1.10 -p 5432 -d postgres -c "SELECT count(*) FROM pg_stat_activity WHERE state='active';"
```

```sql
ping 192.168.1.2
```

```sql
ssh 192.168.1.2 'cm_ctl query -Cvid -D /gaussdb/data/dn2'
```

**关键发现**: 1. `cm_ctl query`显示集群状态为“Degraded”，DN节点2（IP: 192.168.1.2）状态为“Down”。2. 从CN节点查询`pgxc_node`，DN2显示为“d”。3. CN节点`dbe_perf.thread_wait_status`显示大量线程状态为“wait cmd”。`pg_stat_activity`中活跃连接数远低于`max_connections`。4. 从CM节点无法ping通DN2的IP。但SSH到DN2主机成功，且在DN2本地执行`cm_ctl query`显示其自身认为状态是“Normal”，但无法感知到其他节点。

**考虑的假设**: A2-RC-02, A1-RC-01, A2-RC-03
**排除的假设**: A2-RC-02 (通过检查DN2本地磁盘和数据库文件排除了磁盘故障), A1-RC-01 (通过检查内存监控和日志排除了内存突增OOM)

### 根因确认 [T+25m]

综合网络测试和集群日志分析，确认根本原因由两个独立问题汇聚导致。

**确认根因**: A2-RC-03, B4-RC-04
**证据**: 1. **网络中断 (A2-RC-03)**：在DN2主机上执行`ip addr`和`route -n`，发现其业务网卡（eth0, IP 192.168.1.2）的链路状态为DOWN。检查交换机日志，确认连接DN2的交换机端口因误配置STP导致被阻塞。这导致DN2从集群网络中被隔离。CM日志（`/gaussdb/cm/cm_server/run/cm-*.log`）清晰记录了连续对DN2心跳超时（OB-039）并最终将其标记下线的过程。
2. **连接风暴 (B4-RC-04)**：分析CN节点日志（`/gaussdb/data/cn/pg_log/`），发现在DN2下线告警产生前后，短时间内日志中出现大量“connection authorized failed”记录，且失败原因为“thread pool queue is full, current size 128”。与应用团队确认，当时因网络抖动触发了应用连接池的全量重连，瞬间连接请求远超CN线程池队列容量（128）。

### 修复措施

分步恢复集群服务。

**修复操作**:

- 1. 联系网络团队，修复交换机端口配置，恢复DN2节点（192.168.1.2）的网络连通性。
- 2. 在网络恢复后，使用`cm_ctl switchover -D /gaussdb/data/dn2`将DN2以备库角色重新加入集群，同步数据。
- 3. 临时调整CN节点参数，增大`thread_pool_attr`中的队列长度（例如从128调整为1024），并重启CN服务以应对可能的突发连接。
- 4. 协调应用团队优化其连接池重连逻辑，增加指数退避机制，避免瞬间全量重连冲击数据库。
- 5. 集群状态恢复为“Normal”后，观察业务连接和性能指标是否正常。
