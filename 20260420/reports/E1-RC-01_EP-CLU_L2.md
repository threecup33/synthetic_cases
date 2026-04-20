# 网络带宽瓶颈导致主备同步延迟，最终触发集群不可用

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `E1-RC-01_EP-CLU_L2` |
| 生成模式 | direct |
| 根因 | E1-RC-01 — 网络带宽不足致同步延迟 |
| 表象入口 | OB-041 — 集群进入不可用状态 |
| 入口组 | EP-CLU |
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
  - `synchronous_commit` = `remote_apply`
  - `wal_sender_timeout` = `60s`
  - `max_connections` = `1000`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| E1-RC-01 | RC | 网络带宽不足致同步延迟 | root_cause |
| OB-034 | OB | 主备复制延迟持续升高 | intermediate |
| OB-040 | OB | CM检测到DN下线 | intermediate |
| OB-041 | OB | 集群进入不可用状态 | surface |

### 因果边

- **E1-RC-01** → **OB-034**: 主备DN间用于传输WAL日志的网络带宽不足，导致备DN接收和回放WAL的速度远低于主DN生成WAL的速度，复制延迟（sent_lsn - replay_lsn）持续增大。
- **OB-034** → **OB-040**: 当复制延迟超过集群配置的同步超时阈值（如`synchronous_commit = remote_apply`且`wal_sender_timeout`超时）时，主DN的WAL sender进程会因备DN响应超时而断开。CM（Cluster Manager）持续检测到备DN心跳超时或同步状态异常，判定该备DN下线。
- **OB-040** → **OB-041**: 在分布式GaussDB集群中，若因备DN下线导致某个分片（Shard）的可用副本数低于多数派（如1主1备架构中备库下线），该分片将无法提供读写服务。CM检测到这一情况后，会将该分片标记为不可用，进而导致整个集群进入不可用状态，拒绝所有客户端连接。

## 诊断过程

### 告警触发 [T+0m]

监控平台触发集群状态告警，显示集群状态为“不可用”。业务应用反馈所有数据库连接均被拒绝，错误信息提示“FATAL: No DN available for the specified connection.”。

**观察到的现象**: OB-041

### 排查过程 [T+5m]

DBA首先通过cm_ctl工具检查集群状态，确认集群整体状态异常。然后登录到CN节点，使用gsql连接数据库，查询集群内各DN的状态。

**观察到的现象**: OB-040, OB-034

**执行的命令**:

```sql
cm_ctl query -Cvid
```

```sql
gsql -d postgres -p 25308 -c "SELECT node_name, node_type, status, synchronous_standby_names FROM pgxc_node;"
```

```sql
gsql -d postgres -p 25308 -c "SELECT * FROM dbe_perf.global_replication_stat;"
```

**关键发现**: 1. cm_ctl显示集群状态为“Unavailable”。2. pgxc_node视图显示，其中一个分片（例如dn_6001）的备DN（dn_6002）状态为“Down”。3. global_replication_stat视图显示，在故障发生前，dn_6001到dn_6002的replay_lsn与sent_lsn差距巨大且持续增长，最后sender_state变为‘disconnected’。

**考虑的假设**: E1-RC-02, E1-RC-03, E1-RC-01
**排除的假设**: E1-RC-02（备库I/O能力不足）：检查备DN（dn_6002）的磁盘I/O监控，发现iowait和utilization均处于低位，排除I/O瓶颈。, E1-RC-03（大事务致WAL日志量突增）：查询主DN（dn_6001）的pg_stat_activity和pg_current_xlog_location，未发现异常长事务，且WAL生成速率在故障时段内平稳，未出现尖峰。

### 根因确认 [T+25m]

排除备库本地I/O和主库大事务因素后，怀疑是网络问题。检查主备DN间的网络监控数据，并尝试在OS层面测试网络带宽。

**确认根因**: E1-RC-01
**证据**: 1. 网络监控平台显示，在故障时段，主备DN所在服务器间的网络带宽使用率持续接近100%（1Gbps链路）。2. 在OS层面使用iperf3测试，主备DN间实际可用带宽远低于物理链路标称值，且存在高丢包率。3. 结合之前观察到的复制延迟持续升高（OB-034）直至备DN被CM判定下线（OB-040），确认根本原因是网络带宽不足，导致WAL同步流无法及时传输，触发了同步超时和集群保护机制。

### 修复措施

临时恢复集群可用性，并根治网络问题。

**修复操作**:

- 紧急联系网络团队，排查并修复导致带宽不足和丢包的网络设备或链路问题。
- 在网络修复期间，作为临时措施，通过cm_ctl手动将故障分片的同步模式降级为异步（需评估数据丢失风险），命令：`cm_ctl set --param --agent --node=dn_6001 --key="synchronous_standby_names" --value=""`，然后重启主DN使配置生效。
- 集群恢复可用后，重新将同步模式改回`remote_apply`，并观察同步延迟是否在正常范围内。
- 建议扩容主备DN间的网络带宽，或优化业务，减少高峰期的数据同步量。
