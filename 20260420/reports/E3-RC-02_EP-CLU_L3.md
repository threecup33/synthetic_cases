# 执行物理备份时网络中断触发集群无主不可用

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `E3-RC-02_EP-CLU_L3` |
| 生成模式 | direct |
| 根因 | E3-RC-02 — 网络中断致运维操作中断 |
| 表象入口 | OB-041 — 集群进入不可用状态 |
| 入口组 | EP-CLU |
| 复杂度等级 | L2 (score=7) |
| 链路深度 | 4 |
| 涉及 OB 数 | 5 |
| 误导假设数 | 1 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 分布式
- 节点数: 3
- 数据库版本: GaussDB 6.0
- 关键配置:
  - `max_connections` = `500`
  - `cmserver_heartbeat_timeout` = `5s`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| E3-RC-02 | RC | 网络中断致运维操作中断 | root_cause |
| OB-039 | OB | 多个DN心跳连续超时 | intermediate |
| OB-040 | OB | CM检测到DN下线 | intermediate |
| OB-044 | OB | 选主流程启动未完成 | intermediate |
| OB-045 | OB | 集群进入无主状态 | intermediate |
| OB-041 | OB | 集群进入不可用状态 | surface |

### 因果边

- **E3-RC-02** → **OB-039**: DBA在备DN节点执行`gs_basebackup`进行物理备份，备份进程需要与主DN建立网络连接以拉取数据文件。网络中断导致备份进程与主DN的连接断开，同时该网络中断也影响了CM（Cluster Manager）与备DN之间的心跳通信，导致CM无法收到备DN的心跳响应，连续超时。
- **OB-039** → **OB-040**: CM在连续多个心跳周期（例如默认5次）内未收到备DN的响应，根据集群管理协议，CM判定该备DN节点已下线，并更新集群状态视图，触发DN下线事件。
- **OB-040** → **OB-044**: CM检测到备DN下线后，认为当前集群的DN副本数不足以保证高可用，需要触发选主流程以重新选举一个主DN。但由于网络分区，CM与剩余DN节点的通信也不稳定，导致选主消息无法在法定节点间达成一致，选主流程反复启动但无法完成。
- **OB-044** → **OB-045**: 选主流程长时间无法完成，导致集群在超过预设的超时时间后，仍然没有成功选举出主DN。此时，所有DN节点均处于等待或候选状态，没有节点能提供读写服务，集群进入无主状态。
- **OB-045** → **OB-041**: 集群处于无主状态，意味着没有可用的数据服务节点（DN）来处理客户端请求。CM将集群整体状态标记为不可用，并拒绝所有新的业务连接请求，集群对外表现为完全不可用。

## 误导假设

### 假设 1: E3-RC-01 — 前置环境条件检查未通过

- 支持该假设的 OB: OB-040, OB-041
- 排除证据: DBA检查了运维操作（`gs_basebackup`）开始前的日志。在`$GAUSSLOG/pg_log/dn_6001/postgresql-*.log`中，没有发现备份进程因环境检查（如磁盘空间、权限、版本）失败而退出的记录。相反，日志显示备份进程已成功启动并开始传输数据（`streaming replication successfully connected to primary`），随后才出现`could not receive data from WAL stream: Connection timed out`的错误。这表明操作开始时环境是满足条件的，故障发生在执行过程中。

## 诊断过程

### 告警触发 [T+0m]

监控平台触发“集群状态异常”告警，显示集群状态为不可用。业务应用反馈所有数据库连接失败，报错“FATAL: The cluster is unavailable.”。

**观察到的现象**: OB-041

### 排查过程 [T+5m]

DBA立即登录CM节点，使用`cm_ctl query -Cv`查看集群状态。发现集群状态为`Unavailable`，DN实例列表中，主DN状态为`Unknown`，两个备DN一个状态为`Down`，另一个为`Pending`。告警日志显示有DN下线及选主失败事件。同时，DBA回忆起故障发生前，正在其中一个备DN节点上执行全量物理备份命令`gs_basebackup`。

**观察到的现象**: OB-040, OB-044, OB-045

**执行的命令**:

```sql
cm_ctl query -Cv
```

```sql
tail -100 $GAUSSLOG/cm/cm_agent/current/cm_agent.log
```

```sql
tail -100 $GAUSSLOG/cm/cm_server/current/cm_server.log
```

**关键发现**: CM日志显示：1. 备DN_6002心跳连续超时，被标记为Down。2. 随后触发选主，但日志中反复出现“waiting for vote response from dn_xxxx”和“election timeout, restart election”。集群无主。

**考虑的假设**: E3-RC-01, E3-RC-02
**排除的假设**: E3-RC-01 (通过检查备份开始日志，未发现环境检查失败)

### 根因确认 [T+20m]

DBA登录发生故障的备DN节点（6002），检查系统日志和数据库日志。首先排除了本地磁盘满或OOM的可能。接着检查网络连通性，发现该节点与CM节点及主DN节点之间的网络存在严重丢包和延迟。同时，在数据库日志中发现了备份进程因网络超时而中断的记录。结合CM心跳超时的日志时间点，确认网络中断与运维操作（备份）同时发生，且是导致心跳丢失和备份失败的共同原因。

**确认根因**: E3-RC-02
**证据**: 1. 在备DN_6002上执行`ping -c 10 <CM_IP>`和`ping -c 10 <Primary_DN_IP>`，显示80%的包丢失，延迟高达数秒。2. 备DN日志`$GAUSSLOG/pg_log/dn_6002/postgresql-*.log`中，在故障时间点有记录：`gs_basebackup: could not receive data from WAL stream: Connection timed out`。3. 系统日志`/var/log/messages`显示同一时间点有网络接口`eth0`的`carrier lost`和`link becomes ready`的波动记录。

### 修复措施

1. 立即联系网络团队，检查并修复底层网络设备（交换机）的故障端口，恢复网络稳定性。2. 网络恢复后，通过CM手动执行`cm_ctl switchover -n <node_id>`，指定一个健康的备DN提升为主DN，快速恢复集群服务。3. 待集群稳定后，重新执行中断的备份任务。4. 制定运维规范：在执行可能影响集群心跳或稳定性的运维操作（如大数据量备份、迁移）前，需在监控中设置更敏感的网络健康度告警，并评估在业务低峰期进行。

**修复操作**:

- 修复底层网络故障
- 使用cm_ctl switchover手动恢复集群
- 重新执行备份操作
