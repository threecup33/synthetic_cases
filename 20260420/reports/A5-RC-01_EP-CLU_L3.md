# 容灾网络中断导致GaussDB分布式集群不可用

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `A5-RC-01_EP-CLU_L3` |
| 生成模式 | direct |
| 根因 | A5-RC-01 — 容灾网络中断致数据未同步 |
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
- 数据库版本: GaussDB 6.0
- 关键配置:
  - `synchronous_standby_names` = `ANY 1(dn_standby1, dn_standby2)`
  - `replconninfo1` = `localhost=192.168.1.10 localport=5433 remotehost=192.168.2.10 remoteport=5433`
  - `cluster_dn_number` = `3`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| A5-RC-01 | RC | 容灾网络中断致数据未同步 | root_cause |
| OB-034 | OB | 主备复制延迟持续升高 | intermediate |
| OB-035 | OB | WAL sender进程断开 | intermediate |
| OB-039 | OB | 多个DN心跳连续超时 | intermediate |
| OB-040 | OB | CM检测到DN下线 | intermediate |
| OB-041 | OB | 集群进入不可用状态 | surface |

### 因果边

- **A5-RC-01** → **OB-034**: 容灾网络中断导致主集群与容灾备集群之间的WAL日志传输链路中断，备集群无法接收新的WAL日志，导致主备复制延迟从正常值开始持续、线性增长。
- **OB-034** → **OB-035**: 由于网络中断，主集群的WAL sender进程无法将WAL日志发送到备集群，在多次重试和超时后，TCP连接最终断开，WAL sender进程进入等待重连或错误状态，在pg_stat_replication视图中显示为断开。
- **OB-035** → **OB-039**: 集群管理器(CM)依赖节点间的心跳和状态同步来维护集群视图。容灾网络中断不仅影响数据复制，也切断了容灾备集群节点与主集群CM节点之间的心跳通信，导致CM连续多个心跳周期收不到备集群节点的响应。
- **OB-039** → **OB-040**: 当CM连续检测到多个DN（在此场景下是容灾备集群的DN）心跳超时后，根据集群仲裁规则，CM会判定这些DN节点已下线，并更新集群状态，触发cm_ctl query -Cv显示相关DN状态为Down。
- **OB-040** → **OB-041**: 在GaussDB分布式部署中，集群可用性要求多数派DN在线。容灾备集群的DN被判定下线后，导致整个集群（主+备）的在线DN数量低于维持多数派所需的阈值，集群管理器(CM)将集群状态置为不可用(Unavailable)，拒绝所有新的读写请求。

## 误导假设

### 假设 1: A5-RC-02 — 倒换脚本配置错误

- 支持该假设的 OB: OB-041
- 排除证据: DBA检查了容灾倒换预案和自动化脚本的日志（/var/log/gaussdb/dr_switch.log），未发现脚本执行失败的记录。进一步手动模拟执行倒换检查命令 `gs_ctl querybuild -D /gaussdb/data/dn1` 在备集群节点上显示状态为 'Need repair' 或 'In archive recovery'，这符合网络中断导致数据不同步的特征，而非脚本配置错误（后者通常会在连接、认证或命令解析阶段报错）。同时，检查主备集群的postgresql.conf和recovery.conf配置，未发现参数不一致或配置错误。

## 诊断过程

### 告警触发 [T+0m]

监控平台触发“集群状态异常”告警。DBA尝试通过gsql连接业务CN端口，返回错误“FATAL:  Cluster is in unavailable state.”。同时，应用侧报告所有数据库连接失败。

**观察到的现象**: OB-041

### 排查过程 [T+5m]

DBA首先通过集群管理工具检查整体状态，并排查是否因倒换流程异常导致。

**观察到的现象**: OB-040, OB-041

**执行的命令**:

```sql
cm_ctl query -Cv
```

```sql
cat /var/log/gaussdb/dr_switch.log
```

```sql
gs_ctl querybuild -D /gaussdb/data/dn1 (在备集群节点执行)
```

**关键发现**: 1. `cm_ctl query -Cv` 显示集群状态为“Unavailable”。详细视图显示，容灾站点的两个备DN（dn_standby1, dn_standby2）状态为“Down”。主站点的三个DN（dn1, dn2, dn3）状态为“Normal”。2. 倒换脚本日志最后记录时间为24小时前（正常心跳），无近期执行或报错记录。3. 备集群DN的build状态查询显示“Waiting for restore point”。

**考虑的假设**: A5-RC-02, A5-RC-01, A2-RC-03
**排除的假设**: A5-RC-02 (证据见red_herrings部分)

### 排查过程 [T+15m]

聚焦于容灾备DN下线原因。检查主备复制链路和网络连通性。

**观察到的现象**: OB-035, OB-034

**执行的命令**:

```sql
gsql -p 5433 -c "SELECT * FROM pg_stat_replication WHERE application_name LIKE '%standby%';"
```

```sql
ping -c 5 192.168.2.10
```

```sql
traceroute 192.168.2.10
```

```sql
ssh 192.168.2.10 'gsql -p 5433 -c \"SELECT pg_last_xlog_receive_location(), pg_last_xlog_replay_location();\"'
```

**关键发现**: 1. 在主DN上查询pg_stat_replication，发现指向两个容灾备DN的WAL sender进程状态均为空（无记录），而非“streaming”。2. 从主集群节点ping容灾备集群节点IP（192.168.2.10）全部超时。traceroute在到达核心交换机后中断。3. 通过跳板机登录备集群节点，查询显示接收到的WAL位置（pg_last_xlog_receive_location）在8小时前停止更新，与告警时间吻合，但回放位置已追平。

**考虑的假设**: A5-RC-01, A2-RC-03

### 根因确认 [T+25m]

联合网络团队排查，确认网络中断的根本原因。

**确认根因**: A5-RC-01
**证据**: 网络团队确认，在告警时间点，连接主备数据中心的光纤线路因市政施工被意外挖断，导致两个数据中心之间的网络完全中断。这直接导致了：1) WAL发送进程断开(OB-035)；2) CM心跳超时(OB-039)；3) 备DN因无法同步数据而被CM判定下线(OB-040)；4) 最终因在线DN数不足多数派，集群进入不可用状态(OB-041)。故障时间线与网络中断时间完全吻合。

### 修复措施

优先恢复集群可用性，随后修复网络。

**修复操作**:

- 1. 根据应急预案，使用cm_ctl手动修改集群仲裁配置，暂时将容灾备DN从集群成员中排除，使主站点三个DN形成独立多数派：`cm_ctl set --param --agent -D /gaussdb/data/cm --key="cluster_dn_number" --value="3"`
- 2. 重启CM服务使配置生效：`cm_ctl restart -n all`
- 3. 验证集群状态恢复为“Normal”，业务连接恢复。
- 4. 通知网络团队紧急启用备用微波链路，恢复主备网络连通。
- 5. 网络恢复后，通过gs_basebackup重建容灾备DN，重新加入集群。
