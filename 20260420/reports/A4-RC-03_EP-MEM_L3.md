# CN网络中断致查询堆积触发OOM

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `A4-RC-03_EP-MEM_L3` |
| 生成模式 | direct |
| 根因 | A4-RC-03 — CN与DN连接中断 |
| 表象入口 | OB-019 — OOM Killer触发 |
| 入口组 | EP-MEM |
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
  - `max_connections` = `5000`
  - `thread_pool_attr` = `'16, 2, (nobind)'`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| A4-RC-03 | RC | CN与DN连接中断 | root_cause |
| OB-039 | OB | 多个DN心跳连续超时 | intermediate |
| OB-040 | OB | CM检测到DN下线 | intermediate |
| OB-043 | OB | 集群进入降级运行状态 | intermediate |
| OB-018 | OB | pg_stat_activity显示大量active查询 | intermediate |
| OB-019 | OB | OOM Killer触发 | surface |

### 因果边

- **A4-RC-03** → **OB-039**: CN节点与多个DN之间的网络链路中断，导致CN无法通过心跳机制与这些DN保持通信，心跳包连续超时。
- **OB-039** → **OB-040**: 集群管理器（CM）持续监控DN心跳状态，当检测到多个DN心跳连续超时后，CM判定这些DN节点已下线，并更新集群状态。
- **OB-040** → **OB-043**: 由于多个DN被CM判定下线，集群可用数据副本数不足，为保证数据一致性，集群自动进入降级运行状态，仅允许对剩余可用DN的数据进行读写。
- **OB-043** → **OB-018**: 集群降级后，CN节点上所有发往已下线DN的查询均无法获得响应，但连接并未立即断开。这些查询在CN的`pg_stat_activity`视图中持续显示为`active`状态，大量堆积。
- **OB-018** → **OB-019**: 大量`active`状态的查询连接在CN节点上持续占用内存（如结果集缓存、会话上下文等），导致CN节点的操作系统物理内存被快速耗尽，触发OOM Killer强制终止进程以释放内存。

## 误导假设

### 假设 1: A4-RC-01 — CN进程OOM崩溃

- 支持该假设的 OB: OB-019
- 排除证据: 通过检查操作系统日志（`/var/log/messages`），发现OOM Killer杀死的进程是`gsql`客户端进程和几个系统工具进程，而非GaussDB的CN主进程（`gaussdb`）。同时，使用`gsql`连接CN并查询`pg_stat_activity`，CN进程本身仍在运行且可响应管理命令，排除了CN进程自身OOM崩溃的可能性。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发告警，显示数据库集群中一个CN节点的操作系统内存使用率在5分钟内从60%飙升至99%，随后触发OOM Killer。应用侧反馈连接该CN的业务大量报错“Connection reset by peer”。

**观察到的现象**: OB-019

### 排查过程 [T+5m]

DBA登录告警CN节点，首先怀疑是CN进程自身内存泄漏导致OOM。检查系统日志和进程状态。

**观察到的现象**: OB-018

**执行的命令**:

```sql
grep -i 'killed process' /var/log/messages
```

```sql
ps aux | grep gaussdb
```

```sql
gsql -p 25308 -d postgres -c "SELECT pid, query, state FROM pg_stat_activity WHERE state = 'active' AND pid != pg_backend_pid();"
```

**关键发现**: 1. 系统日志显示OOM Killer杀死的是多个`gsql`进程和`cm_ctl`查询进程。2. `gaussdb`主进程仍在运行。3. `pg_stat_activity`显示有超过2000个查询处于`active`状态，且已持续数分钟，查询语句涉及多个业务表。

**考虑的假设**: A4-RC-01
**排除的假设**: A4-RC-01 (CN进程OOM崩溃) - 证据：CN主进程存活，被杀的是客户端进程。

### 排查过程 [T+15m]

排除CN自身OOM后，转向排查为何大量查询卡在`active`状态。检查集群整体状态和网络连通性。

**观察到的现象**: OB-043, OB-040

**执行的命令**:

```sql
source /home/omm/.bashrc && cm_ctl query -Cvid
```

```sql
ping -c 3 <DN1_IP>
```

```sql
ping -c 3 <DN2_IP>
```

```sql
gsql -p 25308 -d postgres -c "SELECT node_name, node_type, state FROM pgxc_node;"
```

**关键发现**: 1. `cm_ctl query`显示集群状态为`Degraded`。2. CN节点无法ping通其中两个DN节点的IP。3. `pgxc_node`视图显示这两个DN的状态为`Unknown`。

### 根因确认 [T+25m]

进一步检查CM日志，确认DN下线原因，并定位网络问题。

**执行的命令**:

```sql
tail -100 /gaussdb/log/cm/cm_agent.log | grep -A5 -B5 'heartbeat timeout'
```

```sql
ip addr show
```

```sql
netstat -anp | grep :25308
```

**关键发现**: 1. CM日志显示，在告警发生前，CN节点与两个DN之间的心跳连续超时，触发了DN下线流程。2. CN节点的业务网卡`eth1`的IP地址丢失（可能是误操作或网卡驱动异常），导致CN与部分DN的网络连接中断。CN仅能通过管理网络与CM通信，因此CM和CN进程本身未宕机。

**确认根因**: A4-RC-03
**证据**: CN节点业务网卡`eth1`的IP配置丢失，导致与部分DN的网络连接中断（A4-RC-03）。这引发了心跳超时（OB-039）、CM判定DN下线（OB-040）、集群降级（OB-043）。降级后，发往下线DN的查询在CN上挂起堆积（OB-018），消耗大量内存最终触发OOM Killer（OB-019）。

### 修复措施

恢复CN节点的网络配置，并重启集群相关组件以恢复完整服务。

**修复操作**:

- 在CN节点上使用`ifconfig eth1 <CN_IP> netmask <NETMASK> up`恢复业务网卡IP。
- 使用`cm_ctl switchover -n <CN_Name>`或`cm_ctl restart -n <CN_Name>`重启CN节点以清空异常连接。
- 观察CM日志，确认下线DN的心跳恢复，集群状态自动从`Degraded`恢复为`Normal`。
- 通知业务方重连，应用恢复。
