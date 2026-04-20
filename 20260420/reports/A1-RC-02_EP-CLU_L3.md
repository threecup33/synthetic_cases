# 核心交换机故障致GaussDB分布式集群多数派失联不可用

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `A1-RC-02_EP-CLU_L3` |
| 生成模式 | direct |
| 根因 | A1-RC-02 — 网络分区致多数派DN失联 |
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
  - `replconninfo1` = `'localhost=192.168.1.11 localport=5433 localheartbeatport=5435 remotehost=192.168.1.12 remoteport=5433 remoteheartbeatport=5435'`
  - `cmserver_ha_connect_timeout` = `10s`
  - `cmserver_heartbeat_timeout` = `30s`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| A1-RC-02 | RC | 网络分区致多数派DN失联 | root_cause |
| OB-039 | OB | 多个DN心跳连续超时 | intermediate |
| OB-040 | OB | CM检测到DN下线 | intermediate |
| OB-045 | OB | 集群进入无主状态 | intermediate |
| OB-042 | OB | 客户端连接全部被拒绝 | intermediate |
| OB-041 | OB | 集群进入不可用状态 | surface |

### 因果边

- **A1-RC-02** → **OB-039**: 由于核心交换机故障导致网络分区，DN节点间的TCP心跳包无法送达，连续多次探测失败，触发心跳超时告警。
- **OB-039** → **OB-040**: 集群管理器（CM）持续监控DN心跳，当检测到多个DN（超过半数）连续心跳超时后，CM判定这些DN节点已下线，更新集群状态。
- **OB-040** → **OB-045**: 超过半数的DN被判定下线，导致剩余的在线DN无法形成多数派（quorum），无法完成有效的选主投票，集群进入无主状态。
- **OB-045** → **OB-042**: 集群处于无主状态，没有可用的主DN来处理业务请求，因此所有CN节点上的监听端口虽然开放，但会拒绝新的客户端连接请求。
- **OB-042** → **OB-041**: 客户端连接被全部拒绝，意味着数据库服务对外完全不可用，监控系统综合此现象与集群状态，判定集群整体进入不可用状态。

## 误导假设

### 假设 1: A1-RC-01 — DN工作负载内存突增超出上限

- 支持该假设的 OB: OB-040, OB-041
- 排除证据: 通过SSH登录到被CM判定下线的DN节点，发现gaussdb进程仍在运行。使用`top`和`free -m`命令检查，节点内存使用率正常（~60%），未触发OOM。进一步检查`pg_log/postgresql-*.log`，未发现进程因内存不足被kill或主动退出的日志。排除了内存问题导致DN进程崩溃的可能性。

## 诊断过程

### 告警触发 [T+0m]

DBA收到监控平台紧急告警，显示生产GaussDB集群状态为“不可用”。业务应用日志大量报错“连接被拒绝”或“无法获取连接”。

**观察到的现象**: OB-041

### 排查过程 [T+5m]

DBA首先尝试通过gsql连接集群CN，连接失败。转而使用cm_ctl工具检查集群状态。同时，登录到一台物理服务器，尝试从OS层面排查。

**观察到的现象**: OB-040, OB-045, OB-042

**执行的命令**:

```sql
cm_ctl query -Cvid
```

```sql
ssh db-server-1 "cm_ctl query"
```

```sql
ssh db-server-1 "ps aux | grep gaussdb"
```

```sql
ssh db-server-1 "tail -100 /gaussdb/data/dn1/pg_log/postgresql-*.log"
```

```sql
ssh db-server-1 "free -m; top -bn1 | head -20"
```

**关键发现**: 1. `cm_ctl query` 显示集群状态为“Unavailable”，DN1状态为“Primary (Down)”，DN2和DN3状态为“Standby (Down)”。2. 通过SSH登录到各DN所在服务器，发现gaussdb进程均存在且CPU、内存占用正常。3. DN日志中无异常崩溃记录，但存在大量“could not receive data from client: Connection timed out”和“cmserver_heartbeat_timeout”警告。

**考虑的假设**: A1-RC-01, A1-RC-02
**排除的假设**: A1-RC-01：进程内存使用正常，日志无OOM记录，排除内存突增导致进程崩溃。

### 根因确认 [T+25m]

排除DN自身问题后，怀疑是网络问题。检查DN节点间以及CM与DN节点间的网络连通性。并与基础设施团队确认网络设备状态。

**确认根因**: A1-RC-02
**证据**: 1. 在DN1服务器上执行 `ping -c 5 192.168.1.12` (DN2) 和 `ping -c 5 192.168.1.13` (DN3)，均超时无响应。2. 在DN2和DN3服务器上互相ping，也失败。但各服务器ping网关均正常。3. 基础设施团队确认，连接这三台数据库服务器的核心交换机在告警时间点发生故障重启，导致服务器间二层通信中断，形成网络分区。这正是导致CM与DN、DN与DN之间心跳（OB-039）全部超时的根本原因。

### 修复措施

待网络恢复后，重启集群管理服务，由CM自动恢复集群状态。

**修复操作**:

- 协调网络团队修复核心交换机故障，恢复服务器间网络连通性。
- 网络恢复后，在所有节点执行 `cm_ctl start` 启动CM服务。
- 使用 `cm_ctl switchover -n all` 或等待CM自动完成选主，恢复集群服务。
- 验证业务连接和基本查询功能正常。
