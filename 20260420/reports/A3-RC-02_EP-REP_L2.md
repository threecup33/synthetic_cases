# 备库同步延迟过高导致主DN故障后集群无主不可用

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `A3-RC-02_EP-REP_L2` |
| 生成模式 | direct |
| 根因 | A3-RC-02 — 备DN同步落后超阈值致接管被拒 |
| 表象入口 | OB-034 — 主备复制延迟持续升高 |
| 入口组 | EP-REP |
| 复杂度等级 | L2 (score=4) |
| 链路深度 | 3 |
| 涉及 OB 数 | 3 |
| 误导假设数 | 0 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 分布式
- 节点数: 3
- 数据库版本: GaussDB 6.0
- 关键配置:
  - `recovery_min_apply_delay` = `0`
  - `synchronous_standby_names` = `ANY 1(node1,node2)`
  - `wal_keep_segments` = `1024`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| A3-RC-02 | RC | 备DN同步落后超阈值致接管被拒 | root_cause |
| OB-055 | OB | 备DN拒绝接管 | intermediate |
| OB-045 | OB | 集群进入无主状态 | intermediate |
| OB-034 | OB | 主备复制延迟持续升高 | surface |

### 因果边

- **A3-RC-02** → **OB-055**: 当主DN因硬件故障或进程异常退出时，集群管理组件（CM）会触发故障切换（failover）。备DN在接管前会检查自身的数据同步状态（replay_lsn与sent_lsn的差距）。如果同步延迟超过预设的阈值（如`recovery_min_apply_delay`或CM内部健康检查阈值），备DN会认为自身数据不够新，拒绝提升为主，以防止数据丢失。
- **OB-055** → **OB-045**: 在分布式或主备集群中，一个数据分片（Shard/DN）必须有一个主节点来提供读写服务。当所有可用的备DN都因同步延迟超阈值而拒绝接管时，该分片将没有节点能成为新的主节点。集群管理组件（CM）无法为该分片选出主节点，导致该分片进入无主状态，进而使得整个集群（或该分片相关的服务）不可用。
- **OB-045** → **OB-034**: 集群进入无主状态后，客户端对该分片的读写请求会全部失败或超时。监控系统在故障切换期间持续检测主备复制延迟，但由于主节点已不存在，WAL发送进程停止，备库的`replay_lsn`不再增长，而监控探针可能仍以最后记录的主库`sent_lsn`为基准，计算出的延迟值会持续显示为高位或不断增长，触发告警。

## 诊断过程

### 告警触发 [T+0m]

监控平台连续告警，显示集群中某个数据节点（DN分片）的主备复制延迟（`replay_lag`）持续升高，已超过5分钟。同时，该分片的部分查询开始出现超时。

**观察到的现象**: OB-034

### 排查过程 [T+5m]

DBA登录到CN节点，使用gsql连接数据库，首先检查告警分片的复制状态。发现主DN进程已消失，备DN处于`Standby`状态但未自动提升。通过CM工具查看集群状态，确认该分片无主节点。

**观察到的现象**: OB-045, OB-055

**执行的命令**:

```sql
gsql -d postgres -c "SELECT * FROM pg_stat_get_wal_senders();"
```

```sql
gsql -d postgres -c "SELECT application_name, client_addr, state, sync_state, sent_lsn, write_lsn, flush_lsn, replay_lsn FROM pg_stat_replication WHERE usename = 'repl';"
```

```sql
cm_ctl query -Cvid
```

```sql
cm_ctl query -cms
```

**关键发现**: 1. `pg_stat_replication`视图中，目标分片的主DN记录已消失。2. `cm_ctl query`显示目标DN分片状态为`Unknown`，集群状态为`Degraded`。3. 登录到备DN节点，查看`pg_log`发现日志中有`"could not connect to the primary server"`和`"rejecting promotion request due to lagging too much behind the primary"`的记录。

**考虑的假设**: A3-RC-01, A3-RC-02, A1-RC-03
**排除的假设**: A3-RC-01（网络抖动致选主超时）：检查备DN与CM之间的网络连通性正常，CM日志未显示选主过程因网络超时而中断。, A1-RC-03（存储介质硬件故障）：检查原主DN服务器硬件日志（如dmesg, smartctl），未发现磁盘错误告警。故障更偏向于进程级。

### 根因确认 [T+20m]

深入分析备DN的日志和数据库系统视图，确认根因。

**确认根因**: A3-RC-02
**证据**: 1. 在备DN上查询`pg_last_xlog_replay_location()`并与故障前从监控系统获取的主DN最后发送的LSN对比，差距巨大（超过100GB WAL）。2. 检查备DN的`recovery.conf`（或`postgresql.auto.conf`）及CM配置，确认`recovery_min_apply_delay`未设置，但存在内部健康检查阈值。3. 备DN的`pg_log`中明确记录：`WARNING:  rejecting promotion request, replay lag (xxxxx bytes) exceeds the maximum allowed lag (yyyyy bytes).`。结合时间线推断，在故障发生前，该主备链路因未知原因（可能是短暂的网络拥塞或备库I/O瓶颈）已存在高延迟，导致备库数据严重落后。当主库意外崩溃时，落后的备库因不满足数据一致性要求而拒绝接管。

### 修复措施

由于备库数据落后过多且原主库无法恢复，选择从备份重建备库并重新加入集群。

**修复操作**:

- 1. 使用`gs_basebackup`从存活的另一个同步备库（如果存在）或最近的物理备份中，重建一个全新的备DN实例。
- 2. 配置新的备DN连接到当前被强制指定为新的主DN（通过`cm_ctl setrunmode`强制指定一个节点为主，此操作可能导致数据丢失，需业务确认）。
- 3. 调整监控告警阈值，对复制延迟设置更严格的预警。
- 4. 复盘并优化备库的硬件资源配置（如磁盘I/O），并考虑调整`wal_receiver_timeout`等参数以增强同步鲁棒性。
