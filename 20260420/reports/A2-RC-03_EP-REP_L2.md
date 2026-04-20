# 分布式集群中因少数派DN网络中断导致的复制延迟告警

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `A2-RC-03_EP-REP_L2` |
| 生成模式 | direct |
| 根因 | A2-RC-03 — 少数派DN网络中断 |
| 表象入口 | OB-034 — 主备复制延迟持续升高 |
| 入口组 | EP-REP |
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
  - `replconninfo1` = `'localhost=192.168.1.11 localport=5433 localheartbeatport=5434 remotehost=192.168.1.12 remoteport=5433 remoteheartbeatport=5434'`
  - `wal_sender_timeout` = `60s`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| A2-RC-03 | RC | 少数派DN网络中断 | root_cause |
| OB-039 | OB | 多个DN心跳连续超时 | intermediate |
| OB-040 | OB | CM检测到DN下线 | intermediate |
| OB-034 | OB | 主备复制延迟持续升高 | surface |

### 因果边

- **A2-RC-03** → **OB-039**: 少数派DN（备DN）与主DN及CM之间的网络链路中断，导致TCP连接超时，CM无法收到这些DN的心跳包。
- **OB-039** → **OB-040**: CM（Cluster Manager）在连续多个心跳周期内未收到特定DN的心跳响应，根据集群仲裁规则，判定该DN节点故障，将其状态标记为下线（Down）。
- **OB-040** → **OB-034**: CM将故障备DN标记为下线后，主DN的WAL Sender进程会检测到与备DN的连接断开，停止向该备DN发送WAL日志，导致该备DN的复制延迟（sent_lsn - replay_lsn）持续增长且无法恢复。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发告警，显示集群中DN2实例的复制延迟持续升高，且无恢复迹象。告警规则基于 `dbe_perf.gs_stat_replication` 视图中的 `write_lsn` 与 `flush_lsn` 差值超过阈值。

**观察到的现象**: OB-034

### 排查过程 [T+5m]

DBA登录主CN节点，首先检查集群状态和复制链路。

**观察到的现象**: OB-034, OB-040

**执行的命令**:

```sql
gsql -d postgres -p 25308 -c "SELECT node_name, node_type, status FROM pgxc_node;"
```

```sql
gsql -d postgres -p 25308 -c "SELECT application_name, client_addr, state, write_lsn, flush_lsn, sync_state FROM dbe_perf.gs_stat_replication WHERE usename = 'repl';"
```

```sql
cm_ctl query -Cvd
```

**关键发现**: 1. `pgxc_node` 显示所有DN节点状态均为 'Normal'。2. `gs_stat_replication` 显示连接到备DN2的WAL sender进程状态为 'startup'，`write_lsn` 远大于 `flush_lsn`，且长时间无变化。3. `cm_ctl query` 显示DN2的状态为 'Down'，与pgxc_node视图不一致。

**考虑的假设**: A2-RC-02, A2-RC-03, E1-RC-02
**排除的假设**: A2-RC-02: 登录备DN2所在主机，检查磁盘空间和I/O状态正常，未发现磁盘错误日志。, E1-RC-02: 备DN2的CPU和内存使用率正常，`dbe_perf.gs_wal_receiver` 显示接收进程未启动，非I/O能力不足导致apply lag。

### 根因确认 [T+15m]

进一步检查CM日志和网络连通性，确认根因。

**执行的命令**:

```sql
ssh 192.168.1.12 "tail -100 /gaussdb/log/cm/cm_agent.log"
```

```sql
ping -c 5 192.168.1.12
```

```sql
ssh 192.168.1.12 "netstat -an | grep 5433"
```

**确认根因**: A2-RC-03
**证据**: 1. CM Agent日志显示连续出现 `"heartbeat to DN(2) timeout"` 错误。2. 从主DN所在主机（192.168.1.11）ping备DN2的IP（192.168.1.12）完全不通。3. 备DN2主机上未监听5433端口。综合判断为备DN2所在服务器网络接口或交换机端口故障，导致其与集群其他节点网络中断，CM判定其下线，主DN复制中断。

### 修复措施

修复网络故障，并恢复备DN节点。

**修复操作**:

- 协调网络团队修复192.168.1.12服务器的网络连接。
- 网络恢复后，在CM主节点执行 `cm_ctl start -n 2` 启动DN2实例。
- 验证 `cm_ctl query` 和 `dbe_perf.gs_stat_replication`，确认DN2状态恢复为 'Normal'，复制延迟逐渐消除。
