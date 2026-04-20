# 备库磁盘I/O瓶颈致复制延迟，主DN故障后集群服务不可用

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `E1-RC-02_EP-CLU_L3` |
| 生成模式 | direct |
| 根因 | E1-RC-02 — 备库I/O能力不足（apply lag） |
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
  - `max_connections` = `500`
  - `wal_keep_segments` = `1024`
  - `recovery_max_workers` = `4`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| E1-RC-02 | RC | 备库I/O能力不足（apply lag） | root_cause |
| OB-034 | OB | 主备复制延迟持续升高 | intermediate |
| OB-055 | OB | 备DN拒绝接管 | intermediate |
| OB-040 | OB | CM检测到DN下线 | intermediate |
| OB-043 | OB | 集群进入降级运行状态 | intermediate |
| OB-041 | OB | 集群进入不可用状态 | surface |

### 因果边

- **E1-RC-02** → **OB-034**: 备库磁盘I/O性能差，导致WAL日志回放速度远低于主库WAL发送速度，复制延迟持续累积升高。
- **OB-034** → **OB-055**: 当主DN发生故障，CM触发备DN接管流程时，备DN因复制延迟过大，其回放LSN严重落后于主DN最后发送的LSN，不满足数据一致性要求，因此拒绝接管。
- **OB-055** → **OB-040**: 备DN拒绝接管后，CM无法在故障节点上恢复服务，经过多次心跳检测失败后，CM将该备DN标记为下线状态。
- **OB-040** → **OB-043**: 由于一个DN被标记下线，该DN分片上的数据无法提供读写服务，集群进入降级运行状态，仅能提供部分数据服务。
- **OB-043** → **OB-041**: 业务应用尝试访问降级分片上的数据时，连接被拒绝或查询超时，从业务视角看，整个集群服务已不可用。

## 误导假设

### 假设 1: E1-RC-01 — 网络带宽不足致同步延迟

- 支持该假设的 OB: OB-034
- 排除证据: DBA使用 `gsql -d postgres -c "select sender_sent_location, receiver_replay_location, sync_percent from pg_stat_get_wal_senders();"` 查看主备同步状态，发现 `sender_sent_location` 与 `receiver_replay_location` 差距巨大，但 `gs_collector --collect-net` 收集的网络监控数据显示主备间网络带宽利用率低于30%，且无丢包。同时，在备DN上使用 `iostat -x 1` 观察到磁盘 `%util` 持续接近100%，`await` 指标异常高，确认瓶颈在磁盘I/O，而非网络。

## 诊断过程

### 告警触发 [T+0m]

监控平台触发集群状态告警，显示集群状态为不可用。业务应用大量报错，提示数据库连接失败或查询超时。

**观察到的现象**: OB-041

### 排查过程 [T+5m]

DBA登录CM管理节点，使用 `cm_ctl query -Cv` 查看集群状态。发现其中一个DN分片（例如dn_6001）状态为 `Down`，其对应的备DN（例如dn_6002）状态为 `Standby` 但未接管。集群整体状态显示为 `Degraded`。初步怀疑是主备切换失败。

**观察到的现象**: OB-043, OB-040

**执行的命令**:

```sql
cm_ctl query -Cv
```

**关键发现**: 集群状态为 Degraded，dn_6001 状态 Down，dn_6002 状态 Standby。

**考虑的假设**: A3-RC-02, E1-RC-01
**排除的假设**: A3-RC-02 (备DN同步落后超阈值致接管被拒) 是可能原因，但需进一步确认落后原因。

### 排查过程 [T+15m]

检查故障前的主备同步状态。连接到原主DN（dn_6001所在主机，进程可能已退出，查看历史监控）和备DN（dn_6002）。首先排查网络问题。

**观察到的现象**: OB-034, OB-031

**执行的命令**:

```sql
gsql -h dn_6002_ip -p 端口 -d postgres -c "select now(), sender_sent_location, receiver_replay_location, (sender_sent_location - receiver_replay_location) as lag_bytes from pg_stat_get_wal_senders();"
```

```sql
gs_collector --collect-net -o /tmp/net_info
```

```sql
iostat -x 1
```

**关键发现**: 1. 备DN上查询显示，在故障前 `lag_bytes` 已持续增长至数十GB级别（OB-034）。2. 网络监控显示主备间带宽充足，无瓶颈。3. 备DN所在服务器的 `iostat` 显示数据盘 `%util` 长期在95%以上，`await` 超过200ms，表明磁盘I/O是瓶颈。

**考虑的假设**: E1-RC-01
**排除的假设**: E1-RC-01 (网络带宽不足致同步延迟)：网络监控数据排除了此假设。

### 根因确认 [T+30m]

综合排查信息，确认根因。备DN由于底层云盘性能突发性下降（或与其他高I/O负载应用混部），导致其I/O能力严重不足，无法及时回放主DN发送的WAL日志，复制延迟持续升高。当主DN因未知原因（如硬件故障）宕机后，CM触发高可用切换，但备DN因数据落后太多，为确保数据一致性而拒绝接管（OB-055），最终导致该分片无主可用，集群降级直至业务不可用。

**确认根因**: E1-RC-02
**证据**: 1. 故障前历史监控图表显示备DN磁盘 `await` 和 `%util` 指标异常。2. 备DN的 `pg_stat_get_wal_receiver` 视图（或相关函数）历史数据或日志显示 `replay_lag` 持续增长。3. CM日志 (`$GAUSSLOG/cm/cm_agent/`) 中明确记录了备DN在接管检查阶段因 `replay location` 不满足条件而拒绝升主的日志条目。

### 修复措施

1. 紧急恢复：通过CM强制指定一个延迟较小的其他同步备DN（如果存在）进行接管，或使用 `gs_ctl build` 从其他健康副本重建故障备DN。2. 根本解决：对备DN的存储进行性能评估与扩容，将数据库部署到专属的高性能磁盘上，并监控磁盘I/O指标。调整 `recovery_max_workers` 参数以适度提升回放并发度（需评估CPU和I/O能力）。

**修复操作**:

- cm_ctl switchover -D /path/to/healthy_standby_dn
- 迁移备DN数据目录至更高性能的云盘
- 调整备DN参数：`gs_guc reload -Z datanode -N hostname -I instance_name -c "recovery_max_workers=8"`
