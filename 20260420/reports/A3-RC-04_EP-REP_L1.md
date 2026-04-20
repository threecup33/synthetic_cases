# 网络分区引发脑裂，选主僵局导致主备复制延迟飙升

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `A3-RC-04_EP-REP_L1` |
| 生成模式 | direct |
| 根因 | A3-RC-04 — 脑裂致多节点同时竞选 |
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
  - `enable_auto_switchover` = `on`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| A3-RC-04 | RC | 脑裂致多节点同时竞选 | root_cause |
| OB-044 | OB | 选主流程启动未完成 | intermediate |
| OB-034 | OB | 主备复制延迟持续升高 | surface |

### 因果边

- **A3-RC-04** → **OB-044**: 由于网络分区（脑裂）导致集群分裂为两个或多个无法通信的组，每个组内的节点都认为自己是多数派，从而各自启动选主流程，试图选举出新的主DN。多个选主流程同时进行，相互冲突，导致任何一个流程都无法获得足够多的选票来完成选举。
- **OB-044** → **OB-034**: 选主流程持续进行但无法完成，集群长时间处于无主状态。在此期间，原有的主备复制链路（WAL sender/receiver）因主节点角色不确定而中断或无法建立稳定的同步关系，导致备库无法接收和应用新的WAL日志，复制延迟（sent_lsn - replay_lsn）持续增长。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发告警，显示某业务库的主备复制延迟持续升高，已超过10分钟，且延迟值仍在不断增长。告警规则基于 `dbe_perf.gs_stat_replication` 视图中的 `sent_lsn` 与 `replay_lsn` 差值判断。

**观察到的现象**: OB-034

### 排查过程 [T+5m]

DBA登录其中一个CN节点，尝试检查复制状态和集群状态。首先通过gsql连接到数据库，查询复制状态。发现查询响应很慢，且部分查询超时。使用cm_ctl工具检查集群状态。发现集群状态异常，显示为“Unavailable”。进一步查询CM的详细状态。

**观察到的现象**: OB-034, OB-044, OB-041

**执行的命令**:

```sql
gsql -d postgres -p 5432 -c "SELECT pid, application_name, client_addr, state, sent_lsn, write_lsn, flush_lsn, replay_lsn FROM dbe_perf.gs_stat_replication;"
```

```sql
cm_ctl query -Cvid
```

```sql
cm_ctl query -cms
```

```sql
cm_ctl query -detail
```

**关键发现**: 1. `gs_stat_replication` 查询返回结果极慢，最终显示部分WAL sender进程状态异常（如 `startup` 或 `catchup`），且 `sent_lsn` 远大于备库的 `replay_lsn`，延迟巨大。2. `cm_ctl query -Cvid` 显示集群状态为“Unavailable”。3. `cm_ctl query -detail` 显示三个DN节点中，有两个节点（DN1, DN2）报告自己正在参与“Leader Election”，另一个节点（DN3）状态为“Unknown”。集群无法形成多数派共识。

**考虑的假设**: A3-RC-02, A3-RC-03, A3-RC-04
**排除的假设**: A3-RC-02（备DN同步落后超阈值致接管被拒）：检查备库日志和CM日志，未发现因同步落后而拒绝接管的明确日志。且当前问题是多个节点在竞选，而非单个备库拒绝。, A3-RC-03（CM配置错误致选主失败）：检查所有节点的 `cm_server` 配置文件，`replconninfo` 等关键配置一致无误，且此前集群运行正常，近期无配置变更。

### 根因确认 [T+20m]

深入分析CM和DN日志，寻找选主僵局的根本原因。检查三个DN节点的 `pg_log` 和CM的 `cm_log`，重点关注网络心跳和选举相关的消息。发现关键时间点附近，网络设备日志显示核心交换机的一个端口曾发生短暂故障并恢复，导致集群节点间网络出现分区。

**确认根因**: A3-RC-04
**证据**: 1. 在DN1和DN2的 `cm_agent.log` 中，几乎同一时间点出现日志：“`[FATAL] heartbeat to node X is timeout`”，但超时的目标节点不同。DN1报告与DN3心跳超时，DN2报告与DN1心跳超时。这表明网络分区导致节点间形成了两个互不连通的子网（DN1-DN2一组，DN2-DN3另一组，视图不一致）。2. 随后，两个子网内的节点都检测到“主节点丢失”，并根据配置 `enable_auto_switchover=on` 启动了选主流程。由于每个子网都认为自己拥有多数派（2个节点中的1个认为有2个，视图错误），导致两个选举进程同时进行，互相竞争，无法达成一致，形成脑裂。`cm_server.log` 中反复出现“`vote failed, need to start a new election round`”的日志。3. 网络设备日志确认了该时间点存在端口闪断。

### 修复措施

修复网络分区，并手动干预恢复集群。

**修复操作**:

- 1. 联系网络团队确认并修复了核心交换机的故障端口，确保所有数据库节点间网络连通性完全恢复。
- 2. 由于集群已陷入脑裂僵局，手动停止所有节点的数据库实例和CM进程。命令：`cm_ctl stop -n all` 和 `gs_ctl stop -D /gaussdb/data/dn1 -m fast`（在各节点执行）。
- 3. 根据仲裁，选择数据最新的节点（通过比较各节点数据目录下的 `pg_xlog/` 或 `pg_wal/` 中的LSN）作为新的主节点。
- 4. 以选定的主节点为基准，在其他节点上使用 `gs_ctl build -b full -D /gaussdb/data/dnX` 重建备库。
- 5. 确认主备数据同步后，重新启动CM管理集群：`cm_ctl start -n all`。
- 6. 验证集群状态：`cm_ctl query -Cvid` 显示状态恢复为“Normal”，`gs_stat_replication` 显示复制延迟已消除。
