# 交换机端口限速配置错误导致GaussDB分布式集群不可用

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `C5-RC-04_EP-CLU_L2` |
| 生成模式 | direct |
| 根因 | C5-RC-04 — 网络设备配置不当（限速/双工） |
| 表象入口 | OB-041 — 集群进入不可用状态 |
| 入口组 | EP-CLU |
| 复杂度等级 | L2 (score=4) |
| 链路深度 | 3 |
| 涉及 OB 数 | 3 |
| 误导假设数 | 0 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 分布式
- 节点数: 5
- 数据库版本: GaussDB 6.0
- 关键配置:
  - `max_connections` = `500`
  - `wal_sender_timeout` = `60s`
  - `replconninfo1` = `localhost=192.168.1.11 localport=5433 remotehost=192.168.1.12 remoteport=5433`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| C5-RC-04 | RC | 网络设备配置不当（限速/双工） | root_cause |
| OB-032 | OB | 网络带宽使用率接近上限 | intermediate |
| OB-039 | OB | 多个DN心跳连续超时 | intermediate |
| OB-041 | OB | 集群进入不可用状态 | surface |

### 因果边

- **C5-RC-04** → **OB-032**: 网络交换机端口被错误地配置为100Mbps半双工模式，远低于物理链路1Gbps的能力。当集群内部数据同步流量（如WAL传输、心跳包）达到此错误配置的带宽上限时，网络接口立即饱和，有效吞吐量极低且冲突增加。
- **OB-032** → **OB-039**: 网络带宽饱和导致数据包排队和延迟急剧增加。集群协调器（CM）与数据节点（DN）之间的心跳包无法在规定时间内（如默认的5秒）完成往返，CM连续检测到多个DN心跳超时，认为这些节点已失联。
- **OB-039** → **OB-041**: 根据GaussDB分布式集群的多数派共识协议，当超过半数的DN节点被CM判定为下线时，集群无法维持可用状态（如无法选举出主DN或无法满足多数派写要求），CM将集群状态置为不可用（Unavailable），停止对外服务。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发集群状态告警，显示GaussDB集群状态为“不可用”。通过gsql连接任意CN节点均失败，返回“FATAL: cluster is unavailable”。CM管理界面显示集群状态为“Unavailable”。

**观察到的现象**: OB-041

### 排查过程 [T+5m]

登录到部署CM的节点，使用cm_ctl工具检查集群详细状态。发现多个DN节点状态显示为“Down”。检查DN节点的数据库进程和日志，发现进程仍在运行，但日志中频繁出现与CM通信超时的警告。

**观察到的现象**: OB-039

**执行的命令**:

```sql
cm_ctl query -Cvid
```

```sql
cm_ctl check
```

```sql
tail -f /gaussdb/data/dn1/pg_log/postgresql-*.log
```

**关键发现**: cm_ctl query结果显示DN1, DN2, DN3状态为“Down”，DN4, DN5状态为“Normal”。DN1的日志显示：`WARNING: could not receive data from CM server: Connection timed out`。这表明是网络通信问题，而非DN进程崩溃。

**考虑的假设**: A1-RC-02, A4-RC-03
**排除的假设**: A1-RC-02 (网络分区致多数派DN失联)：检查物理网络拓扑，所有节点在同一交换机下，未进行VLAN隔离，初步排除逻辑分区。, A4-RC-03 (CN与DN连接中断)：问题表现为CM与DN间心跳超时，且涉及多数派DN，非单个CN问题。

### 根因确认 [T+20m]

怀疑是集群内部网络带宽或质量问题。在CM节点上使用系统命令检查网络状态，发现与故障DN节点间网卡吞吐量极低但丢包率不高。进一步登录机房交换机CLI，检查连接数据库服务器的端口配置。

**确认根因**: C5-RC-04
**证据**: 执行`show running-config interface GigabitEthernet 0/10`（连接DN1的端口），发现配置行包含`speed 100`和`duplex half`。而服务器网卡均支持1Gbps全双工。此错误配置将端口硬性限制在100Mbps半双工模式。在业务高峰时段，集群内部WAL同步、节点间查询数据交换等流量叠加，瞬间打满此错误带宽，导致心跳包严重延迟和丢失，触发多数派DN下线。

### 修复措施

修复网络设备配置，并恢复集群。

**修复操作**:

- 1. 在交换机上，将相关端口的配置修改为自动协商或强制设置为1Gbps全双工：`interface GigabitEthernet 0/10`， `speed 1000`， `duplex full`。
- 2. 配置生效后，在CM节点上执行 `cm_ctl start -n all` 尝试自动恢复所有DN节点。
- 3. 使用 `cm_ctl query -Cvid` 确认所有DN状态恢复为“Normal”，集群状态恢复为“Available”。
- 4. 对集群内所有网络交换机的数据库服务器端口配置进行审计，确保配置正确。
