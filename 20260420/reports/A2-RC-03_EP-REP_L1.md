# 分布式集群中少数派DN网络中断导致主备复制延迟告警

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `A2-RC-03_EP-REP_L1` |
| 生成模式 | direct |
| 根因 | A2-RC-03 — 少数派DN网络中断 |
| 表象入口 | OB-034 — 主备复制延迟持续升高 |
| 入口组 | EP-REP |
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
  - `replconninfo1` = `localhost=192.168.1.11 localport=5432 localheartbeatport=5434 remotehost=192.168.1.12 remoteport=5432 remoteheartbeatport=5434`
  - `replconninfo2` = `localhost=192.168.1.11 localport=5432 localheartbeatport=5434 remotehost=192.168.1.13 remoteport=5432 remoteheartbeatport=5434`
  - `wal_keep_segments` = `1024`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| A2-RC-03 | RC | 少数派DN网络中断 | root_cause |
| OB-040 | OB | CM检测到DN下线 | intermediate |
| OB-034 | OB | 主备复制延迟持续升高 | surface |

### 因果边

- **A2-RC-03** → **OB-040**: 少数派DN（例如备DN）的网络接口故障或网络链路中断，导致其与集群管理器（CM）及其他DN节点之间的心跳包无法正常收发。CM在连续多个心跳周期内未收到该DN的响应，根据集群仲裁规则，判定该DN已下线。
- **OB-040** → **OB-034**: CM检测到少数派DN下线后，会触发集群状态降级，将该DN标记为不可用。对于主备架构，这意味着主DN的WAL日志无法发送到该故障备DN，导致该特定主备链路的复制延迟（sent_lsn - replay_lsn）持续增长，并触发复制延迟告警。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发告警，显示集群中DN实例组（例如group_1）的主备复制延迟持续升高，且无下降趋势。告警信息显示主DN（node1）与其中一个备DN（node3）之间的延迟已超过阈值。

**观察到的现象**: OB-034

### 排查过程 [T+5m]

DBA登录到主DN（node1）所在服务器，使用gsql连接数据库，查询复制状态。发现node3的replay_lsn远落后于sent_lsn，且状态显示为‘Disconnected’。同时，使用cm_ctl查询集群状态，发现node3的DN状态异常。

**观察到的现象**: OB-034, OB-040, OB-043

**执行的命令**:

```sql
gsql -d postgres -p 5432 -c "SELECT local_role, peer_role, peer_state, sender_sent_location, receiver_replay_location, sync_state FROM pg_stat_get_wal_senders();"
```

```sql
cm_ctl query -Cvd
```

```sql
gsql -d postgres -p 5432 -c "SELECT * FROM pg_stat_replication WHERE application_name LIKE '%node3%';"
```

**关键发现**: 1. pg_stat_get_wal_senders视图显示，到node3的WAL sender进程状态异常，peer_state为‘Disconnected’。2. cm_ctl query结果显示，node3的DN实例状态为‘Down’，而node1和node2的DN状态为‘Normal’。集群整体状态显示为‘Degraded’（降级）。

**考虑的假设**: A2-RC-02, A2-RC-03, E1-RC-01
**排除的假设**: A2-RC-02（少数派DN磁盘故障）：通过SSH登录node3，检查磁盘空间（df -h）和数据库日志（cat /gaussdb/data/dn1/pg_log/postgresql-*.log），未发现磁盘满或I/O错误日志。数据库进程存在但无法通信。, E1-RC-01（网络带宽不足致同步延迟）：主DN（node1）到另一正常备DN（node2）的复制延迟正常，且网络监控显示整体带宽利用率较低，排除了公共网络带宽瓶颈。

### 根因确认 [T+15m]

聚焦于node3的网络连通性问题。在node1上尝试ping和telnet node3的数据库端口及心跳端口，均失败。登录node3服务器，发现本地数据库进程运行正常，但无法ping通node1和node2。进一步检查发现node3服务器的网络接口eth0的链路状态为DOWN。

**确认根因**: A2-RC-03
**证据**: 1. 在node1上执行 `ping 192.168.1.13` 和 `telnet 192.168.1.13 5432` 均超时。2. 在node3上执行 `ip link show eth0` 显示状态为 `DOWN`。3. node3的数据库日志（/gaussdb/data/dn1/pg_log/）中有大量连接其他节点失败的日志。这确认了少数派DN（node3）发生了网络中断，导致CM心跳超时将其标记为下线，进而中断了主备复制流。

### 修复措施

修复node3的网络故障，并恢复其集群成员资格。

**修复操作**:

- 联系系统管理员，修复node3服务器eth0网卡的物理连接或配置。
- 网络恢复后，在node3上使用 `cm_ctl start -n node3` 启动DN实例。
- 使用 `cm_ctl query -Cvd` 确认node3的DN状态恢复为‘Normal’，集群状态恢复为‘Normal’。
- 观察 `pg_stat_get_wal_senders` 视图，确认node3的复制流恢复，复制延迟逐渐消除。
