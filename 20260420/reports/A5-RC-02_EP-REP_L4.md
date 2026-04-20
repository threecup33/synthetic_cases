# 容灾倒换脚本配置错误与资源不足共同导致倒换失败及复制延迟告警

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `A5-RC-02_EP-REP_L4` |
| 生成模式 | direct |
| 根因 | A5-RC-02 — 倒换脚本配置错误 |
| 表象入口 | OB-034 — 主备复制延迟持续升高 |
| 入口组 | EP-REP |
| 复杂度等级 | L3 (score=11) |
| 链路深度 | 5 |
| 涉及 OB 数 | 7 |
| 误导假设数 | 2 |
| 根因汇聚数 | 2 |

## 环境信息

- 集群类型: 分布式
- 节点数: 8
- 数据库版本: GaussDB 6.0
- 关键配置:
  - `max_process_memory` = `32GB`
  - `wal_keep_segments` = `1024`
  - `archive_mode` = `on`
  - `archive_command` = `gs_archive -X log -D /archive_dir/%f`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| A5-RC-02 | RC | 倒换脚本配置错误 | root_cause |
| A5-RC-05 | RC | 备集群资源不足无法启动 | root_cause |
| OB-055 | OB | 备DN拒绝接管 | intermediate |
| OB-044 | OB | 选主流程启动未完成 | intermediate |
| OB-045 | OB | 集群进入无主状态 | intermediate |
| OB-041 | OB | 集群进入不可用状态 | intermediate |
| OB-035 | OB | WAL sender进程断开 | intermediate |
| OB-037 | OB | 归档命令执行失败 | intermediate |
| OB-034 | OB | 主备复制延迟持续升高 | surface |

### 因果边

- **A5-RC-02** → **OB-055**: 倒换脚本中指定了错误的备DN节点ID，导致CM向错误的备DN发送接管指令，该备DN因非自身角色而拒绝接管请求。
- **A5-RC-05** → **OB-055**: 倒换脚本未正确检查备集群资源，备DN所在节点内存不足，导致备DN进程启动失败，无法响应CM的接管指令，表现为拒绝接管。
- **OB-055** → **OB-044**: CM在发起选主流程后，因指定的备DN拒绝接管，导致选主流程无法完成，CM日志显示选主超时。
- **OB-044** → **OB-045**: 选主流程超时未完成，导致该数据分片（Shard）在容灾集群中长时间没有主DN，集群状态进入无主状态。
- **OB-045** → **OB-041**: 无主状态意味着该分片无法提供读写服务，CM检测到分片不可用，上报集群进入不可用状态，客户端连接被拒绝。
- **OB-041** → **OB-035**: 集群不可用状态触发主集群（生产侧）的保护机制，主集群的WAL sender进程检测到对端集群状态异常，主动断开与容灾备集群的复制连接。
- **OB-035** → **OB-037**: WAL sender进程断开导致主备复制链路中断，主集群产生的WAL日志无法发送到备集群，归档进程尝试将WAL归档到备集群的指令因网络超时而持续失败。
- **OB-037** → **OB-034**: 归档命令执行失败，导致主集群的WAL日志在pg_xlog目录下持续堆积，无法及时清理。监控系统通过对比主备LSN，计算出复制延迟持续增长并告警。

## 误导假设

### 假设 1: A5-RC-01 — 容灾网络中断致数据未同步

- 支持该假设的 OB: OB-034, OB-035
- 排除证据: DBA使用 `ping` 和 `traceroute` 命令检查主备集群间网络，延迟和丢包率正常。进一步使用 `gsql -h 主CN -p 端口 -c "SELECT * FROM pg_stat_get_wal_senders();"` 查看，发现WAL sender状态为 `STOPPED` 而非 `STREAMING`，且停止原因为 `peer down`，表明是备端主动不可达导致连接断开，而非中间网络中断。同时，检查同一网络平面的其他服务通信正常，排除网络分区。

### 假设 2: A5-RC-03 — 备集群数据未追齐主集群

- 支持该假设的 OB: OB-034, OB-055
- 排除证据: DBA在倒换前检查过复制延迟。通过登录原主集群CN，执行 `gsql -c "SELECT sent_location, write_location, flush_location, replay_location FROM pg_stat_get_wal_sender_replication_status() WHERE peer_role='Standby';"`，确认所有备DN的replay_location与sent_location差距极小（< 1MB）。同时，检查CM日志，未发现因同步差距大而拒绝接管的告警。备DN拒绝接管的日志明确显示原因为 `Invalid promotion request` 和 `Startup failed`，而非 `sync gap too large`。

## 诊断过程

### 告警触发 [T+0m]

监控平台触发告警：生产主集群到容灾备集群的复制延迟持续升高，已超过30分钟阈值。同时，容灾演练平台显示倒换流程卡住，状态为'进行中'但长时间无进展。

**观察到的现象**: OB-034

### 排查过程 [T+15m]

DBA首先检查主集群复制状态和网络连通性，排除了网络中断（A5-RC-01）和数据未追齐（A5-RC-03）的可能性。随后登录容灾集群的CM节点，查看倒换过程和集群状态。

**观察到的现象**: OB-035, OB-044, OB-055, OB-041

**执行的命令**:

```sql
gsql -h 生产CN -p 25308 -c "SELECT application_name, client_addr, state, sync_state, sent_lsn, write_lsn, flush_lsn, replay_lsn FROM pg_stat_replication WHERE application_name LIKE '%DR_Cluster%';"
```

```sql
ping -c 10 容灾集群VIP
```

```sql
ssh 容灾CM节点 'cm_ctl query -Cvid'
```

```sql
ssh 容灾CM节点 'tail -100 /var/log/cm/cm_server.log'
```

```sql
ssh 容灾CM节点 'cm_ctl check -B'
```

**关键发现**: 1. 主集群WAL sender状态为停止，原因为对端关闭连接。2. 网络连通性正常。3. CM查询显示部分分片状态为'Unknown'，CM日志显示选主超时，有错误日志'Promotion request rejected by node X'和'Startup process failed due to insufficient memory'。4. CM健康检查显示部分DN节点状态异常。

**考虑的假设**: A5-RC-01, A5-RC-03, A5-RC-02, A5-RC-05
**排除的假设**: A5-RC-01, A5-RC-03

### 根因确认 [T+45m]

深入分析倒换脚本和备集群资源。发现两个独立根因共同导致故障。

**确认根因**: A5-RC-02, A5-RC-05
**证据**: 1. 检查倒换脚本 `/opt/huawei/script/dr_failover.sh`，发现其中硬编码的备DN实例ID `dn_6002` 在当前容灾集群拓扑中不存在，实际应为 `dn_6003`。CM日志中明确记录了向 `dn_6002` 发送提升指令被拒绝（Invalid promotion request）。2. 对另一个本应接管的备DN节点（`dn_6005`）进行检查，发现其所在物理机在倒换前刚部署了其他内存消耗型应用，导致可用内存不足。通过 `gs_ctl query -D /data/dn6005` 查看DN日志，显示启动失败，报错 'Cannot allocate memory for shared memory'。CM日志对应记录为 'Startup process failed'。这两个原因共同导致所有候选备DN都无法成功接管，进而引发后续连锁故障。

### 修复措施

修正配置并清理资源后，重新执行倒换。

**修复操作**:

- 1. 停止错误的倒换流程：在容灾CM节点执行 `cm_ctl stop failover`。
- 2. 修正倒换脚本：将目标DN ID从 `dn_6002` 更正为 `dn_6003`，并增加参数校验逻辑。
- 3. 扩容资源：临时迁移 `dn_6005` 节点上的其他应用，释放内存，并调整GaussDB的 `max_process_memory` 参数为更合理的值。
- 4. 重启容灾集群受影响DN：`cm_ctl restart -n dn_6003 -n dn_6005`。
- 5. 重新触发倒换测试，并全程监控CM日志和集群状态。
- 6. 倒换成功后，主备复制链路自动重建，复制延迟告警清除。
