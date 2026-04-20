# 主备切换期间网络中断导致GaussDB分布式集群不可用

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `E3-RC-02_EP-CLU_L1` |
| 生成模式 | direct |
| 根因 | E3-RC-02 — 网络中断致运维操作中断 |
| 表象入口 | OB-041 — 集群进入不可用状态 |
| 入口组 | EP-CLU |
| 复杂度等级 | L2 (score=3) |
| 链路深度 | 2 |
| 涉及 OB 数 | 2 |
| 误导假设数 | 0 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 分布式
- 节点数: 3
- 数据库版本: GaussDB 6.0
- 关键配置:
  - `enable_auto_switchover` = `on`
  - `cluster_timeout` = `30s`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| E3-RC-02 | RC | 网络中断致运维操作中断 | root_cause |
| OB-040 | OB | CM检测到DN下线 | intermediate |
| OB-041 | OB | 集群进入不可用状态 | surface |

### 因果边

- **E3-RC-02** → **OB-040**: DBA在执行主备切换（gs_ctl switchover）操作时，网络突发中断，导致CM（Cluster Manager）与备DN（Data Node）之间的心跳和指令传输失败。CM无法确认备DN的存活状态，根据集群仲裁规则，判定该备DN已下线。
- **OB-040** → **OB-041**: 在分布式集群中，CM检测到关键DN下线后，集群可用性仲裁失败。由于该备DN是计划中的新主节点，其下线导致切换流程无法完成，集群既无有效主节点，也无法形成多数派，因此整个集群进入不可用状态，所有客户端连接被拒绝。

## 诊断过程

### 告警触发 [T+0m]

DBA收到监控告警，显示GaussDB集群状态为不可用（Status: Unavailable）。告警信息显示所有业务连接失败，应用报错“无法连接到数据库”。

**观察到的现象**: OB-041

### 排查过程 [T+5m]

DBA立即登录到CM节点，使用cm_ctl工具检查集群状态。发现集群仲裁失败，显示有一个DN处于“Down”状态，且集群无主节点。进一步查看该DN的日志，发现日志在切换指令发出后突然停止，无后续错误或退出信息。同时，检查系统网络监控，发现该DN所在主机在告警时间点有网络丢包率突增的记录。

**观察到的现象**: OB-040, OB-041

**执行的命令**:

```sql
cm_ctl query -Cvid
```

```sql
cm_ctl check
```

```sql
tail -100 /gaussdb/data/dn1/pg_log/postgresql-*.log
```

```sql
ping -c 10 <备DN_IP>
```

**关键发现**: 集群状态为“Unavailable”。cm_ctl query显示DN2状态为“Down”，原因显示为“Heartbeat timeout”。ping测试发现到DN2的网络延迟极高且存在丢包。DN2的数据库日志最后一条记录是接收到switchover指令，之后无任何日志输出。

**考虑的假设**: A1-RC-02, A3-RC-01, A4-RC-03, E3-RC-02
**排除的假设**: A1-RC-02 (网络分区致多数派DN失联)：被排除，因为只有计划切换的备DN失联，其他节点间网络正常，不构成多数派失联。, A3-RC-01 (网络抖动致选主超时)：被排除，根本原因是网络中断，而非短暂抖动，且事件发生在明确的运维操作（switchover）过程中。, A4-RC-03 (CN与DN连接中断)：被排除，问题是CM与DN之间的心跳中断，且影响了集群仲裁，不仅仅是CN到DN的业务连接问题。

### 根因确认 [T+20m]

结合运维操作时间线、网络监控数据和集群日志，确认根因。在DBA执行gs_ctl switchover命令将主DN切换到备DN2的瞬间，备DN2所在服务器的上行网络链路发生故障（后确认为交换机端口闪断）。这导致CM发送的切换确认指令以及后续的心跳包无法到达备DN2，CM因此判定DN2下线。由于切换流程未完成，原主DN已降为备机，而新主DN2未被成功激活，导致集群陷入无主状态，进而不可用。

**确认根因**: E3-RC-02
**证据**: 1. 网络设备日志显示在switchover操作时间点，连接备DN2的交换机端口有“link down/up”事件。2. 备DN2的数据库进程存活（ps aux | grep gaussdb），但CM无法与其通信。3. 在DN2服务器上本地执行gs_ctl query显示其角色为“Pending”，证明切换指令已接收但未完成最终激活。

### 修复措施

首先联系网络团队修复交换机端口故障，恢复网络连通性。网络恢复后，由于集群处于异常状态，无法自动恢复。DBA采取手动干预：1. 停止原主DN。2. 在备DN2上使用gs_ctl failover命令强制将其提升为主节点。3. 使用cm_ctl set --runmode=normal 命令通知CM集群已恢复。4. 启动其他DN节点并重新加入集群。操作完成后，验证集群状态和业务连接。

**修复操作**:

- 修复底层网络故障。
- 在备DN2上执行：gs_ctl failover -D /gaussdb/data/dn2
- 在CM节点上执行：cm_ctl set --runmode=normal -n all
- 启动其他DN节点：gs_ctl start -D /gaussdb/data/dn1 -Z single_node
- 使用cm_ctl query -Cvid 和 gsql 验证集群状态和业务可用性。
