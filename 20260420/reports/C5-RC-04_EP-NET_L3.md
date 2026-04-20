# 网络双工模式配置错误导致备库下线及带宽突发告警

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `C5-RC-04_EP-NET_L3` |
| 生成模式 | direct |
| 根因 | C5-RC-04 — 网络设备配置不当（限速/双工） |
| 表象入口 | OB-032 — 网络带宽使用率接近上限 |
| 入口组 | EP-NET |
| 复杂度等级 | L2 (score=7) |
| 链路深度 | 4 |
| 涉及 OB 数 | 5 |
| 误导假设数 | 1 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 主备
- 节点数: 2
- 数据库版本: openGauss 5.0.0
- 关键配置:
  - `synchronous_standby_names` = `'*'`
  - `wal_sender_timeout` = `60s`
  - `replconninfo1` = `localhost=192.168.1.10 localport=5432 remotehost=192.168.1.11 remoteport=5432`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| C5-RC-04 | RC | 网络设备配置不当（限速/双工） | root_cause |
| OB-033 | OB | 网络设备丢包率上升 | intermediate |
| OB-034 | OB | 主备复制延迟持续升高 | intermediate |
| OB-035 | OB | WAL sender进程断开 | intermediate |
| OB-040 | OB | CM检测到DN下线 | intermediate |
| OB-032 | OB | 网络带宽使用率接近上限 | surface |

### 因果边

- **C5-RC-04** → **OB-033**: 网络交换机端口被错误配置为半双工模式，导致主备节点间数据包在同时收发时发生冲突和重传，丢包率显著上升。
- **OB-033** → **OB-034**: 主备间WAL日志传输因丢包重传而效率低下，备库接收WAL的速度远低于主库生成速度，导致复制延迟（sent_lsn - replay_lsn）持续增大。
- **OB-034** → **OB-035**: 备库长时间无法追平主库，主库的WAL sender进程因TCP发送缓冲区积压或网络超时而断开连接，pg_stat_replication显示state从'streaming'变为'startup'或'disconnected'。
- **OB-035** → **OB-040**: CM（Cluster Manager）通过心跳和状态检测发现备库的WAL receiver进程异常，且备库长时间无法建立有效的复制连接，CM判定该备DN节点健康状态异常，将其标记为下线。
- **OB-040** → **OB-032**: CM尝试自动重建备库连接，触发主库向备库发起全量数据同步（如gs_basebackup），产生巨大的网络数据流，导致主备间网络链路的带宽使用率瞬间飙升至接近物理上限。

## 误导假设

### 假设 1: C5-RC-01 — 大量数据复制/迁移占用带宽

- 支持该假设的 OB: OB-032
- 排除证据: 通过gsql连接主库，查询dbe_perf.session_stat视图，未发现长时间运行的gs_basebackup、gs_dump或大规模INSERT...SELECT等数据迁移会话。同时检查后台作业调度记录，故障时间段内无计划内的数据复制任务。网络流量突增与CM触发备库重建的时间点完全吻合，而非由业务数据迁移引起。

## 诊断过程

### 告警触发 [T+0m]

监控平台触发告警，显示主备数据库节点间网络链路（eth1）的带宽使用率持续超过95%，接近1Gbps上限。同时，Zabbix监控显示该链路丢包率有轻微上升。

**观察到的现象**: OB-032

### 排查过程 [T+5m]

DBA首先登录主库节点，使用gsql检查数据库状态和会话，并排查是否有大规模数据操作。同时检查CM集群状态。

**观察到的现象**: OB-034, OB-035, OB-040

**执行的命令**:

```sql
gsql -d postgres -c "SELECT pid, application_name, state, query FROM dbe_perf.session_stat WHERE query LIKE '%backup%' OR query LIKE '%copy%' OR query LIKE '%insert%select%';"
```

```sql
cm_ctl query -Cvid
```

```sql
gsql -d postgres -c "SELECT local_role, db_state FROM pg_stat_get_stream_replications();"
```

```sql
gsql -d postgres -c "SELECT * FROM pg_stat_replication;"
```

**关键发现**: 1. 无活跃的数据迁移会话，排除C5-RC-01。2. CM显示备DN状态为'Down'。3. pg_stat_replication中备库连接状态异常，多次出现断开重连，且sent_lsn与flush_lsn差距巨大。

**考虑的假设**: C5-RC-01, C5-RC-04, E1-RC-01
**排除的假设**: C5-RC-01：排查未发现任何数据复制任务，流量高峰与CM重建动作同步。

### 根因确认 [T+25m]

聚焦网络层排查。在操作系统层面检查网络接口统计和配置，并联系网络管理员检查交换机端口配置。

**确认根因**: C5-RC-04
**证据**: 在主库节点执行`ethtool eth1`，显示'Duplex: Half'。联系网络团队检查连接数据库主备节点的交换机端口，确认该端口被误配置为半双工模式，而数据库服务器网卡为自适应（最终协商为半双工）。半双工模式无法同时收发数据，在数据库持续流式传输WAL日志的高并发场景下，导致冲突和丢包（OB-033），进而引发后续一系列复制和集群状态问题。使用`ethtool -s eth1 duplex full`临时强制为全双工后，丢包停止，复制延迟快速下降。

### 修复措施

修复网络设备配置，并恢复集群状态。

**修复操作**:

- 协调网络管理员将连接数据库主备节点的交换机端口配置修改为强制全双工（1000full）模式。
- 在数据库服务器上，将网卡eth1也配置为强制全双工模式，确保匹配。
- 使用`cm_ctl start -n 2`命令，在CM管理下重新启动备DN节点，使其重新加入集群并同步数据。
- 观察pg_stat_replication，确认复制状态恢复为'streaming'，且sent_lsn与flush_lsn差距逐渐缩小至0。
