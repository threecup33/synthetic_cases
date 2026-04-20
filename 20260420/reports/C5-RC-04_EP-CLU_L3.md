# 交换机双工模式配置错误导致GaussDB分布式集群不可用

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `C5-RC-04_EP-CLU_L3` |
| 生成模式 | direct |
| 根因 | C5-RC-04 — 网络设备配置不当（限速/双工） |
| 表象入口 | OB-041 — 集群进入不可用状态 |
| 入口组 | EP-CLU |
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
  - `max_connections` = `1000`
  - `wal_sender_timeout` = `60s`
  - `replconninfo1` = `localhost=192.168.1.10 localport=5432 remotehost=192.168.1.11 remoteport=5432`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| C5-RC-04 | RC | 网络设备配置不当（限速/双工） | root_cause |
| OB-032 | OB | 网络带宽使用率接近上限 | intermediate |
| OB-033 | OB | 网络设备丢包率上升 | intermediate |
| OB-039 | OB | 多个DN心跳连续超时 | intermediate |
| OB-040 | OB | CM检测到DN下线 | intermediate |
| OB-041 | OB | 集群进入不可用状态 | surface |

### 因果边

- **C5-RC-04** → **OB-032**: 交换机端口被错误地配置为半双工模式，导致同一时间只能单向传输数据，有效可用带宽减半。当集群内部通信（心跳、数据同步）流量达到一定阈值时，半双工模式下的冲突和重传导致网络带宽利用率在监控上显示接近上限。
- **C5-RC-04** → **OB-033**: 半双工模式下的数据冲突和端口速率不匹配（如一端为1000M全双工，另一端为100M半双工），导致大量数据包在物理层被丢弃，操作系统网络接口计数器显示丢包率显著上升。
- **OB-032** → **OB-039**: 网络带宽瓶颈和丢包导致集群管理（CM）节点与数据节点（DN）之间的心跳包（keepalive）传输延迟增大甚至丢失。连续多次心跳超时触发CM的节点健康判定机制。
- **OB-033** → **OB-039**: 网络丢包直接导致心跳包丢失，使得DN无法在规定时间内响应CM的心跳检测，被记录为心跳超时。
- **OB-039** → **OB-040**: CM根据配置的心跳超时阈值和连续失败次数，判断多个DN节点已失联，在集群状态中将这些DN标记为下线（down）状态。
- **OB-040** → **OB-041**: 在分布式GaussDB集群中，当超过半数的DN被CM检测为下线时，集群无法满足多数派（quorum）要求，无法继续提供读写服务，集群状态由‘Normal’变为‘Unavailable’。

## 误导假设

### 假设 1: C5-RC-01 — 大量数据复制/迁移占用带宽

- 支持该假设的 OB: OB-032
- 排除证据: 通过 `gsql` 连接数据库，查询 `dbe_perf.session_stat` 和 `pg_stat_replication`，未发现正在进行的大规模数据迁移任务（如 `COPY`、逻辑复制订阅者）或异常高的WAL发送速率。同时，检查后台作业记录和 `pg_stat_activity`，排除了ETL任务集中执行的可能性。网络流量监控显示，问题发生时业务查询流量正常，但基础的心跳和元数据同步流量已出现异常延迟和丢包，这与‘业务数据占用’的特征不符。

## 诊断过程

### 告警触发 [T+0m]

监控平台触发“集群状态异常”告警。DBA通过 `cm_ctl query -Cv` 命令查看集群状态，发现集群状态为“Unavailable”，多数DN节点显示为“Down”。业务应用反馈所有数据库连接均失败。

**观察到的现象**: OB-041

### 排查过程 [T+5m]

首先检查集群管理日志（`/var/log/gaussdb/cm/cm_agent-xxx.log`）和DN日志（`/var/log/gaussdb/pg_log/dn_6001/postgresql-xxx.log`）。发现CM日志中频繁出现“heartbeat timeout”告警，指向多个DN（dn_6001, dn_6002, dn_6003）。DN日志未发现进程崩溃或OOM记录。初步怀疑网络问题。

**观察到的现象**: OB-039, OB-040

**执行的命令**:

```sql
cm_ctl query -Cv
```

```sql
tail -100 /var/log/gaussdb/cm/cm_agent-2024-01-01.log
```

```sql
grep -E "timeout|fatal" /var/log/gaussdb/pg_log/dn_6001/postgresql-2024-01-01*.log
```

**关键发现**: CM日志显示 dn_6001, 6002, 6003 连续心跳超时，最终被标记为Down。DN进程仍在运行但无法与CM正常通信。

**考虑的假设**: C5-RC-01, A2-RC-03
**排除的假设**: A2-RC-03 (少数派DN网络中断) — 被排除，因为故障涉及超过半数的DN，且它们分布在不同的物理服务器上，同时发生硬件网络中断概率极低。

### 排查过程 [T+15m]

在CM节点和其中一个故障DN节点上，使用系统命令检查网络连通性和质量。发现ping延迟波动巨大且伴有丢包。检查操作系统网络接口统计信息，发现接收错误（RX errors）和冲突（collisions）计数异常高。同时查看集群内部网络流量监控，发现带宽使用率图表显示持续接近100Mbps（而链路是千兆），但实际业务流量并不高。

**观察到的现象**: OB-032, OB-033

**执行的命令**:

```sql
ping -c 20 192.168.1.11
```

```sql
ethtool eth0
```

```sql
ifconfig eth0 | grep -E "errors|collisions"
```

```sql
sar -n DEV 1 10
```

```sql
gsql -p 5432 -c "SELECT * FROM pg_stat_replication;"
```

```sql
gsql -p 5432 -c "SELECT query, state FROM pg_stat_activity WHERE state != 'idle';"
```

```sql
netstat -s | grep -i retrans
```

**关键发现**: 1. `ethtool eth0` 显示DN节点网卡速度为1000Mb/s，双工模式为‘Half’。2. `ifconfig` 显示 `collisions` 计数持续快速增加。3. `sar` 显示 eth0 接收错误率高。4. 数据库内无大规模数据复制会话。

**考虑的假设**: C5-RC-04
**排除的假设**: C5-RC-01 — 被排除，证据见 red_herrings 部分。

### 根因确认 [T+25m]

进一步检查连接这些数据库节点的接入层交换机配置。登录交换机CLI，检查对应端口的配置。发现端口速率被设置为‘auto’，但实际协商结果为100Mbps半双工，而服务器网卡期望并支持1000Mbps全双工。这种不匹配导致了严重的链路层冲突和性能劣化。

**确认根因**: C5-RC-04
**证据**: 交换机配置显示端口 `GigabitEthernet 0/10` (连接 dn_6001) 的当前状态为：`Speed 100Mbps, Duplex half`。而服务器 `dn_6001` 上 `ethtool` 报告支持的能力包含 `1000baseT/Full`，但当前链接为 `1000Mb/s, Half`。这种速率/双工不匹配是导致网络带宽利用率虚高、丢包剧增，进而引发集群心跳超时和不可用的根本原因。

### 修复措施

在交换机上将故障端口的速率和双工模式强制设置为与服务器匹配的1000Mbps全双工（命令：`speed 1000`, `duplex full`）。等待端口重新连接后，在CM节点上使用 `cm_ctl start -n <node_name>` 命令逐个启动被标记为Down的DN节点，并观察其重新加入集群。最后使用 `cm_ctl query -Cv` 确认集群状态恢复为“Normal”。

**修复操作**:

- 登录交换机，执行 `interface GigabitEthernet 0/10`, `speed 1000`, `duplex full`
- cm_ctl start -n dn_6001
- cm_ctl start -n dn_6002
- cm_ctl start -n dn_6003
- cm_ctl query -Cv
