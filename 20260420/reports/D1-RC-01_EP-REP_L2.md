# 主备切换后复制延迟持续升高，根因为旧主节点脑裂未完全停止

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `D1-RC-01_EP-REP_L2` |
| 生成模式 | direct |
| 根因 | D1-RC-01 — 主备切换旧主未完全停止（脑裂） |
| 表象入口 | OB-034 — 主备复制延迟持续升高 |
| 入口组 | EP-REP |
| 复杂度等级 | L2 (score=4) |
| 链路深度 | 3 |
| 涉及 OB 数 | 3 |
| 误导假设数 | 0 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 主备
- 节点数: 2
- 数据库版本: openGauss 5.0.0
- 关键配置:
  - `synchronous_standby_names` = `'ANY 1 (node_standby1)'`
  - `replconninfo1` = `localhost=192.168.1.10 localport=5432 localheartbeatport=5434 remotehost=192.168.1.11 remoteport=5432 remoteheartbeatport=5434`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| D1-RC-01 | RC | 主备切换旧主未完全停止（脑裂） | root_cause |
| OB-035 | OB | WAL sender进程断开 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | intermediate |
| OB-034 | OB | 主备复制延迟持续升高 | surface |

### 因果边

- **D1-RC-01** → **OB-035**: 在主备切换过程中，由于网络抖动或进程停止超时，旧主节点（Primary）未能被CM（Cluster Manager）完全终止，其WAL sender进程仍在运行并尝试向新主（原备库）发送WAL日志。新主节点拒绝来自旧主的连接，导致旧主的WAL sender进程反复尝试连接并最终断开或处于异常状态。
- **OB-035** → **OB-004**: 旧主节点的WAL sender进程持续尝试连接新主，消耗了旧主节点的网络和CPU资源。同时，由于旧主节点认为自己仍是Primary，可能仍在接受来自应用的少量读写请求（如果应用未及时切换连接），这些请求与WAL sender的资源争抢，导致旧主节点上的查询响应时间异常升高。
- **OB-004** → **OB-034**: 新主节点（原备库）在接管后，其WAL receiver进程正常接收来自旧主的WAL日志。但由于旧主节点处于异常状态（部分服务停止，部分进程如WAL sender仍在活动），其WAL日志生成和发送变得不稳定、缓慢或中断。这直接导致新主节点接收WAL的速率远低于正常水平，replay_lsn与sent_lsn的差距（即复制延迟）持续增大，监控系统因此告警。

## 诊断过程

### 告警触发 [T+0m]

DBA收到监控系统告警，显示主备集群的复制延迟（replication lag）持续升高，已超过设定的5分钟阈值。告警信息显示备库的replay_lsn远落后于主库的sent_lsn。

**观察到的现象**: OB-034

### 排查过程 [T+5m]

DBA首先登录当前的主库节点（假设为node_primary，IP: 192.168.1.11）进行排查。
1. 检查主备同步状态，发现WAL sender进程状态异常。
2. 检查主库负载，发现存在查询响应时间升高的现象。
3. 初步怀疑是网络或备库回放慢导致。

**观察到的现象**: OB-035, OB-004

**执行的命令**:

```sql
gsql -d postgres -p 5432 -c "SELECT pid, state, sent_location, write_location, flush_location, replay_location FROM pg_stat_get_wal_senders();"
```

```sql
gsql -d postgres -p 5432 -c "SELECT * FROM dbe_perf.session_stat WHERE query_duration > '10s';"
```

```sql
cm_ctl query -Cvid
```

**关键发现**: 1. 在node_primary上查询pg_stat_get_wal_senders()，发现WAL sender进程的state为'startup'或频繁断开重连，sent_location增长极其缓慢。
2. session_stat视图显示有少量查询响应时间超过10秒。
3. cm_ctl query显示集群状态为Normal，但隐约感觉CM显示的主备角色与预期不符（预期node_primary是主，但CM可能显示另一个节点是主）。
关键发现：当前连接的‘主库’（node_primary）的WAL发送异常，且其sent_location增长慢，这不像是正常主库的行为。

**考虑的假设**: E1-RC-01, E1-RC-02
**排除的假设**: E1-RC-01（网络带宽不足）：通过ping和traceroute检查主备间网络，延迟和带宽均正常。, E1-RC-02（备库I/O能力不足）：登录备库节点（node_standby1, IP: 192.168.1.10）检查，发现其WAL receiver进程正在等待接收数据，I/O使用率很低，排除了备库自身回放慢的问题。

### 根因确认 [T+15m]

DBA意识到需要核对CM的集群视图和实际数据库进程。通过CM工具和直接登录另一节点检查，发现了角色冲突。

**确认根因**: D1-RC-01
**证据**: 1. 在备库节点（node_standby1）上执行 `gsql -d postgres -p 5432 -c 'SELECT pg_is_in_recovery();'` 返回 f，证明该节点现在是Primary。
2. 在原先认为的主库（node_primary）上执行相同命令，也返回 f，表明该节点也认为自己是Primary，出现了‘双主’脑裂。
3. 检查CM日志（/var/log/cm/cm_agent.log），发现大约在告警前10分钟有一次切换操作，但日志显示对node_primary的停止命令（`gs_ctl stop -D $GAUSSDATA`）超时后，CM认为其已停止并强制提升了node_standby1。然而，node_primary的数据库主进程实际并未完全退出，部分子进程（如WAL sender）仍在运行，并继续以Primary身份活动，导致了脑裂。

### 修复措施

立即停止脑裂的旧主节点，确保集群单一主库，并修复复制。

**修复操作**:

- 在脑裂的旧主节点（node_primary）上，使用 `cm_ctl stop -n node_primary` 命令，如果失败则使用 `gs_ctl stop -D $GAUSSDATA -m immediate` 强制停止数据库。
- 确认node_primary完全停止后，在现任主库（node_standby1）上，使用 `cm_ctl switchover -n node_standby1` 确认切换状态稳定。
- 重新启动node_primary节点，但以备库模式启动（通常CM会自动处理），命令其从新主库同步数据：`cm_ctl start -n node_primary`。
- 监控复制延迟，确认OB-034告警消除，复制流恢复正常。
- 复盘CM配置，调整节点停止超时时间，并考虑增加更严格的前置健康检查，避免因进程停止不彻底导致脑裂。
