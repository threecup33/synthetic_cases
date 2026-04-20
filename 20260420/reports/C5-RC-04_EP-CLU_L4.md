# 网络双工模式配置错误与单点网卡故障叠加导致GaussDB集群不可用

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `C5-RC-04_EP-CLU_L4` |
| 生成模式 | direct |
| 根因 | C5-RC-04 — 网络设备配置不当（限速/双工） |
| 表象入口 | OB-041 — 集群进入不可用状态 |
| 入口组 | EP-CLU |
| 复杂度等级 | L3 (score=11) |
| 链路深度 | 5 |
| 涉及 OB 数 | 7 |
| 误导假设数 | 2 |
| 根因汇聚数 | 2 |

## 环境信息

- 集群类型: 分布式
- 节点数: 6
- 数据库版本: GaussDB 6.0
- 关键配置:
  - `max_connections` = `1000`
  - `wal_sender_timeout` = `60s`
  - `replconninfo1` = `'localhost=192.168.1.11 localport=5433 remotehost=192.168.1.12 remoteport=5433'`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| C5-RC-04 | RC | 网络设备配置不当（限速/双工） | root_cause |
| A2-RC-03 | RC | 少数派DN网络中断 | root_cause |
| OB-033 | OB | 网络设备丢包率上升 | intermediate |
| OB-032 | OB | 网络带宽使用率接近上限 | intermediate |
| OB-039 | OB | 多个DN心跳连续超时 | intermediate |
| OB-040 | OB | CM检测到DN下线 | intermediate |
| OB-034 | OB | 主备复制延迟持续升高 | intermediate |
| OB-035 | OB | WAL sender进程断开 | intermediate |
| OB-041 | OB | 集群进入不可用状态 | surface |

### 因果边

- **C5-RC-04** → **OB-033**: 网络交换机端口被错误配置为半双工模式，导致数据包在同时收发时发生冲突和重传，丢包率显著上升。
- **C5-RC-04** → **OB-032**: 半双工模式下的冲突重传，以及端口被错误限速至100Mbps，导致有效吞吐量远低于物理链路能力，网络带宽使用率（基于有效吞吐量）持续接近配置上限。
- **OB-033** → **OB-039**: 网络丢包导致集群管理器（CM）Agent之间的心跳包丢失，多个DN节点连续多次无法收到对端心跳，触发心跳超时告警。
- **OB-032** → **OB-034**: 受限的网络带宽无法承载正常的WAL流复制流量，备库接收WAL日志的速度远低于主库产生的速度，导致复制延迟（sent_lsn - replay_lsn）持续增大。
- **OB-034** → **OB-035**: 由于复制延迟过高，备库的接收缓冲区（wal_receiver）可能积压，或主库的WAL sender在尝试发送下一批日志时，因网络拥塞（由限速和丢包导致）而超时断开连接。
- **A2-RC-03** → **OB-039**: 少数派DN所在服务器的物理网卡故障，导致该DN与集群其他节点完全网络中断，CM Agent心跳完全无法送达。
- **OB-039** → **OB-040**: CM连续检测到多个DN（包括网络中断的DN和因网络质量差而心跳超时的DN）心跳超时，根据集群仲裁规则，将这些DN标记为下线状态。
- **OB-035** → **OB-040**: WAL sender进程断开导致主备复制链路中断，CM的健康检查探测到备库数据同步异常，可能将备库DN也标记为不健康或下线状态。
- **OB-040** → **OB-041**: 超过半数的DN被CM检测为下线，导致集群无法满足多数派（Quorum）要求，CM触发集群状态切换，整个集群进入不可用状态，拒绝所有读写请求。

## 误导假设

### 假设 1: C5-RC-01 — 大量数据复制/迁移占用带宽

- 支持该假设的 OB: OB-032, OB-034
- 排除证据: 通过 `gsql` 连接数据库，查询 `dbe_perf.session_stat` 和 `pg_stat_replication`，未发现正在进行的大规模 `COPY`、`INSERT ... SELECT` 或逻辑解码任务。同时检查后台进程 `ps aux | grep -E '(gs_dump|gs_basebackup)'` 也无相关进程。网络流量监控显示高带宽使用率是持续性的，并非在特定数据迁移任务期间突发。

### 假设 2: C5-RC-02 — 主备同步数据量突增

- 支持该假设的 OB: OB-032, OB-034, OB-035
- 排除证据: 分析主库 `pg_log` 日志，未发现大事务（如批量更新/删除上千万条记录）的提交记录。查询 `pg_stat_database` 对比历史 `xlog` 生成速率 `pg_stat_database.datname, pg_stat_database.xlog_insered`，当前WAL生成速率处于业务正常基线水平，并未出现数量级的突增。

## 诊断过程

### 告警触发 [T+0m]

监控平台触发“集群状态异常”告警。DBA尝试通过 `gsql` 连接集群VIP执行简单查询超时失败。通过 `cm_ctl query -Cvid` 查看集群状态，显示集群状态为 `Unavailable`。

**观察到的现象**: OB-041

### 排查过程 [T+5m]

DBA登录到集群管理节点，使用 `cm_ctl query` 详细查看。发现3个DN显示状态为 `Down`。检查 `/var/log/cm/cm_agent.log`，发现大量关于DN心跳超时和WAL同步失败的错误日志。初步怀疑是网络或节点故障。

**观察到的现象**: OB-040, OB-039

**执行的命令**:

```sql
cm_ctl query
```

```sql
tail -100 /var/log/cm/cm_agent.log
```

**关键发现**: CM报告 DN1, DN3, DN5 状态为 Down。Agent日志显示与这些DN的TCP连接超时或重置。

**考虑的假设**: A1-RC-02, C5-RC-01
**排除的假设**: A1-RC-02: 网络分区通常影响一组节点，但当前Down的DN分布在不同的物理服务器上，不符合典型分区特征，需进一步排查。

### 排查过程 [T+20m]

DBA开始分头排查。一方面检查Down节点服务器状态，另一方面检查网络。在仍存活的CN节点上，通过 `gsql` 查询系统视图，发现存活的备DN复制延迟极高且WAL sender有断开记录。同时，运维团队提供的网络监控截图显示，数据库业务网段带宽使用率持续在95Mbps左右（接近100Mbps），且丢包率异常高（>5%）。

**观察到的现象**: OB-034, OB-035, OB-032, OB-033

**执行的命令**:

```sql
gsql -d postgres -c "SELECT * FROM pg_stat_replication;"
```

```sql
gsql -d postgres -c "SELECT application_name, client_addr, state, sync_state, sent_lsn, write_lsn, flush_lsn, replay_lsn, write_lag, flush_lag, replay_lag FROM pg_stat_replication;"
```

**关键发现**: `pg_stat_replication` 中部分备库的 `replay_lag` 显示为几十GB，`state` 字段间歇性从 `streaming` 变为 `null`（表示断开）。网络监控确认带宽瓶颈和丢包。

**考虑的假设**: C5-RC-01, C5-RC-02, C5-RC-04
**排除的假设**: C5-RC-01，C5-RC-02: 通过检查数据库内部会话和WAL生成速率，排除了业务数据流导致带宽占用的可能。（证据见 red_herrings）

### 根因确认 [T+45m]

网络团队介入。首先登录核心交换机，检查连接数据库服务器的端口配置。发现连接DN1所在服务器的端口被错误地配置为 `speed 100` 和 `duplex half`。同时，对DN3服务器进行带外管理检查，发现其物理网卡灯状态异常，`ethtool` 检查确认网卡链路断开（`Link detected: no`）。

**确认根因**: C5-RC-04, A2-RC-03
**证据**: 1. 交换机端口配置截图显示 `speed 100`，`duplex half`。2. 在DN3服务器上执行 `ethtool eth0` 显示 `Link detected: no`，且 `ping` 网关不通。3. 将交换机端口改为 `auto-negotiation` 后，该端口链路恢复为 `speed 1000`，`duplex full`，丢包率降至0%，带宽使用率峰值恢复至正常水平（200-300Mbps）。DN3的网卡故障是独立的硬件问题。

### 修复措施

1. 紧急修复：将交换机上所有误配置的端口模式改为自动协商（`auto-negotiation`）。2. 隔离故障节点：对于网卡故障的DN3服务器，通过 `cm_ctl set --param --server -D /path/to/data -k down` 将其从集群中隔离，并启动硬件维修流程。3. 集群恢复：由于集群因多数派DN下线而不可用，在修复网络配置并隔离DN3后，剩余5个DN中仍有2个因之前网络问题被标记Down。手动使用 `cm_ctl start -n nodeX` 启动这两个DN的实例。待所有DN启动并同步后，集群状态恢复为 `Normal`。4. 事后加固：制定网络变更核对清单，禁止手动强制设置双工和速率；加强服务器硬件健康巡检。

**修复操作**:

- 交换机端口配置更正为 auto-negotiation
- 隔离网卡故障的DN3节点
- 手动启动因网络问题停机的DN实例
- 验证集群状态恢复 `cm_ctl query -Cvid`
