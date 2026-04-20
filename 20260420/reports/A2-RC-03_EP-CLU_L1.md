# 分布式GaussDB集群因少数派DN网络中断导致服务不可用

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `A2-RC-03_EP-CLU_L1` |
| 生成模式 | direct |
| 根因 | A2-RC-03 — 少数派DN网络中断 |
| 表象入口 | OB-041 — 集群进入不可用状态 |
| 入口组 | EP-CLU |
| 复杂度等级 | L2 (score=3) |
| 链路深度 | 2 |
| 涉及 OB 数 | 2 |
| 误导假设数 | 0 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 分布式
- 节点数: 6
- 数据库版本: GaussDB 6.0
- 关键配置:
  - `replication_num` = `3`
  - `enable_auto_switch` = `on`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| A2-RC-03 | RC | 少数派DN网络中断 | root_cause |
| OB-040 | OB | CM检测到DN下线 | intermediate |
| OB-041 | OB | 集群进入不可用状态 | surface |

### 因果边

- **A2-RC-03** → **OB-040**: 由于少数派DN（例如DN2）与集群管理器（CM）及其他DN之间的网络连接中断，CM无法通过心跳机制检测到该DN的存活状态，连续多次心跳超时后，CM判定该DN已故障下线。
- **OB-040** → **OB-041**: 在分布式架构中，当CM检测到有DN下线后，会触发集群状态重新计算。如果下线的DN数量导致剩余可用DN无法满足多数派（例如3副本中下线2个），集群将无法继续提供读写服务，状态变为不可用（Degraded或Unavailable）。

## 诊断过程

### 告警触发 [T+0m]

DBA收到监控平台告警，提示GaussDB集群状态变为"不可用"。应用侧反馈所有数据库连接均失败，业务完全中断。

**观察到的现象**: OB-041

### 排查过程 [T+5m]

DBA立即登录集群管理节点，使用cm_ctl工具检查集群整体状态。发现集群状态为Degraded，并提示有数据节点（DN）故障。

**观察到的现象**: OB-040, OB-043

**执行的命令**:

```sql
cm_ctl query -Cv
```

```sql
cm_ctl query -cvd
```

**关键发现**: cm_ctl query -Cv 输出显示集群状态为 "Degraded"。cm_ctl query -cvd 显示 DN实例 6002 和 6003 的状态为 "Down"。这两个DN位于同一个物理节点（NodeB）上。

**考虑的假设**: A2-RC-02, A2-RC-03
**排除的假设**: A2-RC-02（少数派DN磁盘故障）：通过SSH登录故障节点NodeB，检查磁盘空间（df -h）和磁盘健康状态（smartctl）均正常。尝试手动启动故障DN进程（gs_ctl start -D /gaussdb/data/dn1）失败，但错误日志显示的是连接超时，而非磁盘I/O错误。

### 根因确认 [T+15m]

进一步排查网络连通性。在正常节点NodeA上，使用ping和telnet测试与故障节点NodeB的管理端口及数据库端口的连通性。同时，检查NodeB节点上的网络接口状态和防火墙规则。

**执行的命令**:

```sql
ping -c 5 NodeB_IP
```

```sql
telnet NodeB_IP 2379
```

```sql
telnet NodeB_IP 6002
```

```sql
ssh NodeB 'ip addr show eth0'
```

```sql
ssh NodeB 'systemctl status firewalld'
```

```sql
ssh NodeB 'tail -100 /var/log/messages'
```

**确认根因**: A2-RC-03
**证据**: 1. 从正常节点NodeA无法ping通NodeB的IP地址，网络层已中断。2. NodeB节点的系统日志（/var/log/messages）显示，在故障发生时间点附近，网络接口eth0因网线松动被系统标记为"DOWN"。3. CM的日志（/gaussdb/log/cm/cm_agent-*.log）显示，在DN状态变为Down之前，连续报告与NodeB上DN实例的心跳连接超时（timeout）。这证实了网络中断是导致CM检测到DN下线（OB-040）的根本原因。

### 修复措施

修复网络链路，恢复集群服务。

**修复操作**:

- 联系基础设施团队，检查并重新插拔NodeB服务器的网线，确认网络接口eth0状态恢复为"UP"。
- 在NodeB上，使用cm_ctl命令启动该节点上的DN实例：`cm_ctl start -n NodeB`。
- 使用 `cm_ctl query -Cv` 监控集群状态，等待所有DN实例状态恢复为"Normal"，集群状态恢复为"Normal"。
- 通知应用侧恢复业务连接。
