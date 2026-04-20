# 数据迁移引发网络拥塞致GaussDB分布式集群不可用

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `C5-RC-01_EP-CLU_L4` |
| 生成模式 | direct |
| 根因 | C5-RC-01 — 大量数据复制/迁移占用带宽 |
| 表象入口 | OB-041 — 集群进入不可用状态 |
| 入口组 | EP-CLU |
| 复杂度等级 | L3 (score=11) |
| 链路深度 | 5 |
| 涉及 OB 数 | 7 |
| 误导假设数 | 2 |
| 根因汇聚数 | 2 |

## 环境信息

- 集群类型: 分布式
- 节点数: 9
- 数据库版本: GaussDB 6.0
- 关键配置:
  - `max_connections` = `5000`
  - `thread_pool_workers` = `512`
  - `wal_sender_timeout` = `60s`
  - `heartbeat_timeout` = `10s`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| C5-RC-01 | RC | 大量数据复制/迁移占用带宽 | root_cause |
| A4-RC-03 | RC | CN与DN连接中断 | root_cause |
| OB-032 | OB | 网络带宽使用率接近上限 | intermediate |
| OB-033 | OB | 网络设备丢包率上升 | intermediate |
| OB-039 | OB | 多个DN心跳连续超时 | intermediate |
| OB-040 | OB | CM检测到DN下线 | intermediate |
| OB-044 | OB | 选主流程启动未完成 | intermediate |
| OB-045 | OB | 集群进入无主状态 | intermediate |
| OB-041 | OB | 集群进入不可用状态 | surface |

### 因果边

- **C5-RC-01** → **OB-032**: 业务部门在凌晨执行跨数据中心的数据迁移任务，使用 gs_dump/gs_restore 工具，导致 CN 与 DN 之间、DN 与 DN 之间的网络带宽被大量数据流占用。
- **OB-032** → **OB-033**: 网络带宽持续饱和导致交换机端口队列拥塞，超出队列缓冲能力的数据包被丢弃，网络设备监控显示丢包率显著上升。
- **OB-033** → **OB-039**: 网络丢包导致集群管理组件（CM Agent）发送的 DN 节点间心跳包丢失，多个 DN 节点连续多次无法收到对端心跳，触发心跳超时告警。
- **OB-039** → **OB-040**: CM Server 持续收到来自多个 CM Agent 报告的心跳超时事件，根据集群仲裁规则，判定这些 DN 节点已下线，更新集群状态视图。
- **A4-RC-03** → **OB-039**: 由于网络拥塞和丢包，CN 节点与部分 DN 节点的 TCP 连接频繁中断并重连，连接不稳定导致 CN 发往这些 DN 的探活请求（或查询）超时，被 CM Agent 误判为 DN 心跳超时。
- **OB-040** → **OB-044**: CM 检测到多个 DN 下线，触发了受影响分片的选主流程，尝试从剩余的在线副本中选举新的主 DN。
- **OB-044** → **OB-045**: 选主流程中，候选节点间因网络质量差无法有效通信和达成多数派共识，导致选主投票超时，流程无法完成，相关分片长时间处于无主状态。
- **OB-045** → **OB-041**: 集群中多个关键分片（Data Shard）因无主而无法提供读写服务，CM 根据全局状态判定集群整体服务能力严重受损，进入不可用状态，并向上层管理平台发送告警。

## 误导假设

### 假设 1: C5-RC-02 — 主备同步数据量突增

- 支持该假设的 OB: OB-032, OB-034
- 排除证据: 检查主备同步状态：使用 gsql 连接主库查询 `select * from pg_stat_replication;`，发现 `sent_lsn` 与 `replay_lsn` 差距正常，`sync_state` 为 'Async'，且 `pg_current_xlog_location()` 增长平稳。同时检查 `dbe_perf.replication_stat` 视图，未发现 WAL 发送速率有异常尖峰。结合业务确认，近期无大事务或批量数据变更，排除了主备同步流量导致带宽占满的可能。

### 假设 2: C5-RC-03 — 业务查询返回超大结果集

- 支持该假设的 OB: OB-004, OB-032
- 排除证据: 分析慢查询：通过 `dbe_perf.statement` 视图和 `pg_stat_activity` 查看故障时段活跃会话。发现大量会话状态为 'idle' 或 'idle in transaction'，执行中的查询多为简单点查。使用 `gsql` 的 `\watch` 命令监控 `select sum(sent_size) from dbe_perf.statement;`，未发现单个会话或总体会话的发送数据量有异常激增。同时，应用日志也未报告有导出大量数据的业务操作。

## 诊断过程

### 告警触发 [T+0m]

凌晨2:15，监控平台触发“集群状态异常”告警，显示集群状态为不可用。DBA尝试通过gsql连接任意CN节点，均返回连接超时错误。集群管理页面显示整体健康状态为红色。

**观察到的现象**: OB-041

### 排查过程 [T+5m]

DBA首先通过带外管理网络登录到其中一个CM Server节点，使用cm_ctl工具检查集群状态。

**观察到的现象**: OB-040, OB-044, OB-045

**执行的命令**:

```sql
cm_ctl query -Cvid
```

```sql
cm_ctl check
```

```sql
cm_ctl view
```

**关键发现**: `cm_ctl view` 显示集群状态为 `Unavailable`。详细视图显示有3个DN分片（Shard）状态为 `Unknown` 或 `Down`，且这些分片均处于“无主”状态。CM日志显示选主流程反复启动但超时失败。

**考虑的假设**: A1-RC-02, C5-RC-02
**排除的假设**: A1-RC-02: 登录到报告下线的DN节点，发现gaussdb进程运行正常，本地`gs_ctl status`检查为Primary或Standby，排除节点本身故障。

### 排查过程 [T+20m]

怀疑是网络问题导致节点失联。DBA检查集群节点间的网络状况。首先检查操作系统层网络指标，然后深入数据库内部连接状态。

**观察到的现象**: OB-032, OB-033, OB-039

**执行的命令**:

```sql
ssh ${DN_IP} 'sar -n DEV 1 5'
```

```sql
ssh ${DN_IP} 'netstat -s | grep -E "segments retransmited|packet errors"'
```

```sql
gsql -p ${PORT} -d postgres -c "select * from dbe_perf.global_network_rtt where rtt > 100;"
```

```sql
gsql -p ${PORT} -d postgres -c "select nodename, remote_host, state, send_s, recv_s from pg_stat_ssl where state != 'streaming' or send_s > 10485760;"
```

**关键发现**: 1. `sar` 命令显示 CN 与 DN 间网卡（eth0）的接收和发送带宽利用率均持续超过95%。2. `netstat` 显示 TCP 重传报文段数量在故障期间急剧增加。3. `dbe_perf.global_network_rtt` 显示部分节点间RTT（往返时延）高达数百毫秒，且有大量丢包。4. `pg_stat_ssl` 中观察到大量非流复制连接（即业务连接）的发送速率（send_s）异常高。

**考虑的假设**: C5-RC-02, C5-RC-03
**排除的假设**: C5-RC-02, C5-RC-03: 证据见上方 red_herrings 部分。

### 根因确认 [T+40m]

排除了主备同步和业务查询的原因后，DBA聚焦于异常高的网络流量来源。通过结合系统进程和数据库会话分析，定位到数据迁移任务。

**确认根因**: C5-RC-01, A4-RC-03
**证据**: 1. 在CN节点上执行 `ps aux | grep -E '(gs_dump|gs_restore)'`，发现存在多个高CPU和高网络I/O的 `gs_dump` 进程，其命令行参数显示正在从生产集群导出TB级大表到远程服务器。2. 同时，在目标端服务器发现对应的 `gs_restore` 进程。3. 时间线与带宽激增、集群故障时间完全吻合。4. 网络拥塞（C5-RC-01）直接导致CN与DN间TCP连接不稳定和中断（A4-RC-03），两者共同触发了CM的心跳超时和选主失败连锁反应。

### 修复措施

立即暂停数据迁移任务，恢复网络带宽；待集群自愈失败后手动介入恢复。

**修复操作**:

- 1. 联系业务部门，立即停止所有正在进行的 `gs_dump` 和 `gs_restore` 进程。
- 2. 网络带宽迅速恢复正常，CM Agent 心跳恢复。但部分分片仍处于无主状态。
- 3. 使用 `cm_ctl switchover -D ${DATA_PATH} -n ${NODE_NAME}` 手动指定并提升一个健康的备DN为主DN。
- 4. 对所有受影响分片执行手动选主后，`cm_ctl view` 显示集群状态恢复为 `Normal`。
- 5. 制定策略：后续大数据迁移需在业务低峰期进行，并限制迁移任务并发度和网络带宽（如使用 `trickle` 或 `wondershaper`），同时调整集群 `heartbeat_timeout` 和选举超时参数以适应短暂网络波动。
