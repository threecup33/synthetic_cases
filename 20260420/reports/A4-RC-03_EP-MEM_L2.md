# CN因网络分区与DN失联致查询堆积触发OOM

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `A4-RC-03_EP-MEM_L2` |
| 生成模式 | direct |
| 根因 | A4-RC-03 — CN与DN连接中断 |
| 表象入口 | OB-019 — OOM Killer触发 |
| 入口组 | EP-MEM |
| 复杂度等级 | L2 (score=4) |
| 链路深度 | 3 |
| 涉及 OB 数 | 3 |
| 误导假设数 | 0 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 分布式
- 节点数: 6
- 数据库版本: GaussDB 6.0
- 关键配置:
  - `max_connections` = `1000`
  - `work_mem` = `64MB`
  - `shared_buffers` = `32GB`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| A4-RC-03 | RC | CN与DN连接中断 | root_cause |
| OB-018 | OB | pg_stat_activity显示大量active查询 | intermediate |
| OB-022 | OB | 进程other内存使用率高 | intermediate |
| OB-019 | OB | OOM Killer触发 | surface |

### 因果边

- **A4-RC-03** → **OB-018**: CN节点与后端DN的连接中断，导致所有发往该DN的查询无法完成，在CN的pg_stat_activity视图中，这些查询会一直处于‘active’状态，等待网络恢复或超时。
- **OB-018** → **OB-022**: 大量处于‘active’状态的查询会话会持续占用其分配的内存（如work_mem、维护结果集的内存等），并且由于查询未完成，这些内存无法被释放。随着此类会话的累积，CN进程的‘other’内存（即非shared_buffers的部分）使用率会持续攀升。
- **OB-022** → **OB-019**: CN进程的‘other’内存使用率持续增长，最终耗尽节点的物理内存并开始使用swap。当系统整体内存压力达到内核阈值时，OOM Killer被触发，选择并终止占用内存大的进程以释放内存，CN进程（gaussdb）是主要的内存消耗者，因此成为目标。

## 诊断过程

### 告警触发 [T+0m]

监控系统告警显示，集群中一个CN节点的内存使用率在5分钟内从70%飙升至99%，随后触发OOM Killer告警。通过节点操作系统日志（/var/log/messages）确认，内核OOM Killer确实终止了该CN节点的gaussdb主进程，导致该CN暂时不可用。

**观察到的现象**: OB-019

### 排查过程 [T+5m]

DBA登录故障CN节点所在服务器，首先检查系统资源。使用`free -h`和`dmesg | grep -i oom`确认了OOM事件。重启CN进程后，立即通过gsql连接并检查数据库状态。

**观察到的现象**: OB-018, OB-022

**执行的命令**:

```sql
gsql -p 25308 -d postgres -c "SELECT count(*), state FROM pg_stat_activity WHERE pid != pg_backend_pid() GROUP BY state;"
```

```sql
gsql -p 25308 -d postgres -c "SELECT datname, usename, application_name, client_addr, state, query FROM pg_stat_activity WHERE state = 'active' ORDER BY query_start LIMIT 10;"
```

```sql
top -p `pidof gaussdb` -H
```

```sql
cm_ctl query -Cvid
```

**关键发现**: 1. pg_stat_activity显示有超过300个会话处于‘active’状态，且查询语句多为涉及特定业务表的SELECT/UPDATE。2. 这些‘active’查询的等待事件大多为‘CN wait for response from DNs’。3. top命令显示gaussdb进程的RES内存仍在快速上涨。4. cm_ctl查询显示集群中一个DN（DN_003）状态为‘Unknown’，其他节点正常。

**考虑的假设**: A4-RC-01, A4-RC-03
**排除的假设**: A4-RC-01: CN进程OOM崩溃。虽然表象是OOM，但这是结果而非初始原因。重启后内存再次快速上涨，表明有持续的压力源，而非单次查询的内存泄漏。

### 根因确认 [T+20m]

聚焦于大量查询等待DN响应的现象，进一步排查CN与DN_003的网络连通性。

**确认根因**: A4-RC-03
**证据**: 1. 在CN节点上执行`ping <DN_003_IP>`和`telnet <DN_003_IP> <PORT>`均失败，存在网络分区。2. 查询`dbe_perf.wait_events`历史，发现在故障发生前，CN上开始大量出现‘CN wait for response from DNs’事件，时间点与网络设备日志中记录的CN与DN_003之间交换机端口异常的时间点吻合。3. 由于CN无法连接DN_003，所有涉及该DN上分片数据的业务查询（占比很高）在CN端被挂起，会话和关联内存无法释放，最终导致内存耗尽触发OOM。

### 修复措施

修复网络连接，并设置查询超时以防止类似情况发生。

**修复操作**:

- 协调网络团队修复CN节点与DN_003节点之间的网络链路。
- 网络恢复后，使用`cm_ctl start -n DN_003`启动该DN节点，并观察其同步状态。
- 在CN的postgresql.conf中设置`statement_timeout = '5min'`，避免未来因网络问题导致查询无限期等待、内存无限累积。
- 优化应用连接池配置，添加对后端DN健康状态的快速失败机制。
