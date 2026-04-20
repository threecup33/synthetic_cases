# 分布式GaussDB因少数派DN网络中断导致查询性能严重下降

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `A2-RC-03_EP-QRY_L3` |
| 生成模式 | direct |
| 根因 | A2-RC-03 — 少数派DN网络中断 |
| 表象入口 | OB-004 — 查询响应时间异常升高 |
| 入口组 | EP-QRY |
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
  - `max_connections` = `500`
  - `thread_pool_attr` = `'16,128'`
  - `replconninfo1` = `'localhost=192.168.1.2 localport=5433 remotehost=192.168.1.3 remoteport=5433'`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| A2-RC-03 | RC | 少数派DN网络中断 | root_cause |
| OB-039 | OB | 多个DN心跳连续超时 | intermediate |
| OB-040 | OB | CM检测到DN下线 | intermediate |
| OB-043 | OB | 集群进入降级运行状态 | intermediate |
| OB-005 | OB | 语句长时间running无进展 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | surface |

### 因果边

- **A2-RC-03** → **OB-039**: 少数派DN（例如DN2）与集群管理器（CM）及其他DN之间的网络链路中断，导致CM无法收到这些DN的心跳包，连续多次心跳探测失败。
- **OB-039** → **OB-040**: CM在连续检测到DN2心跳超时后，根据集群仲裁规则，判定该DN节点故障，将其标记为下线状态。
- **OB-040** → **OB-043**: 由于故障的DN2属于少数派（例如3副本中的1个），集群多数派（剩余2个DN）仍健康，因此集群整体未宕机，但进入降级运行状态，部分数据分片（位于DN2上的数据）不可读写。
- **OB-043** → **OB-005**: 应用发起的查询，如果其数据分布涉及已下线的DN2，CN节点将无法从DN2获取数据，查询会在等待DN2响应时长时间挂起，表现为running状态无进展。
- **OB-005** → **OB-004**: 大量涉及故障DN2分片的查询长时间挂起，最终超时失败；同时，CN需要处理这些失败查询的重试或错误，导致整体查询响应时间异常升高，用户感知为应用卡顿或超时。

## 误导假设

### 假设 1: A2-RC-02 — 少数派DN磁盘故障

- 支持该假设的 OB: OB-040, OB-043
- 排除证据: 通过SSH登录到故障DN2所在主机，检查磁盘状态（`df -h`，`lsblk`）和系统日志（`dmesg`）未发现磁盘I/O错误或文件系统异常。使用`gs_ctl query -D /gaussdb/data/dn2`查询DN进程状态，发现进程仍在运行但日志显示无法连接其他节点，这更指向网络问题而非磁盘故障。进一步使用`ping`和`traceroute`测试DN2到CM及其他DN的网络连通性，确认存在网络中断。

## 诊断过程

### 告警触发 [T+0m]

DBA收到应用团队告警，核心业务系统大量查询超时，应用监控显示数据库平均响应时间从平时的50ms飙升至5秒以上。通过gsql连接CN，执行简单查询也感觉明显卡顿。

**观察到的现象**: OB-004

### 排查过程 [T+5m]

首先检查CN和活跃DN的负载。使用gsql连接CN，查询`dbe_perf.session_stat_activity`视图，发现大量查询状态为'active'但执行时间已远超正常范围，且等待事件多为'Streaming'或'DataNode'相关。怀疑有DN节点异常。

**观察到的现象**: OB-005, OB-034

**执行的命令**:

```sql
gsql -d postgres -p 25308 -c "SELECT node_name, state, sender_sent_location, receiver_replay_location FROM pg_stat_get_wal_senders();"
```

```sql
gsql -d postgres -p 25308 -c "SELECT query, state, duration, waiting FROM dbe_perf.session_stat_activity WHERE state='active' ORDER BY duration DESC LIMIT 10;"
```

**关键发现**: 发现部分查询的等待事件指向数据节点`dn_6002`。同时，WAL发送者状态显示到`dn_6002`的`sent_lsn`与`replay_lsn`差距巨大且不再更新。

**考虑的假设**: A2-RC-02, A2-RC-03
**排除的假设**: A2-RC-02 (通过后续的节点状态和网络检查排除)

### 根因确认 [T+20m]

使用集群管理工具`cm_ctl`检查集群状态，发现DN2被标记为Down。登录CM节点和DN2所在主机进行深入排查。

**确认根因**: A2-RC-03
**证据**: 1. 执行`cm_ctl query -Cvid`显示，节点2（对应`dn_6002`）状态为`Down`，且`cm_agent`日志显示连续心跳超时（OB-039 -> OB-040）。
2. 登录DN2主机，`ps aux | grep gaussdb`确认DN进程存在。检查`/gaussdb/log/pg_log/dn_6002/`下最新日志，发现大量"could not connect to server: Connection timed out"和"FATAL:  connection to cm_server failed"错误，指向网络连接失败。
3. 在DN2主机上执行`ping`测试CM IP和同AZ其他DN IP，均无响应。检查网络配置和交换机日志，确认该主机所在机架接入交换机发生故障，导致DN2网络隔离。这直接导致CM将其判定下线，集群进入降级状态（OB-043）。

### 修复措施

联系网络团队修复交换机故障。网络恢复后，执行集群恢复操作。

**修复操作**:

- 1. 网络团队修复接入交换机。
- 2. 在CM主节点，使用`cm_ctl start -n 2`尝试启动DN2的`cm_agent`。
- 3. 使用`cm_ctl build -n 2`命令，让DN2以备机身份重新加入集群，从其他健康副本同步数据。
- 4. 数据同步完成后，集群状态恢复为`Normal`，应用查询响应时间恢复正常。
