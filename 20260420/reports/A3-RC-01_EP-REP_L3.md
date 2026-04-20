# 网络抖动引发DN选主超时，导致集群无主与复制延迟告警

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `A3-RC-01_EP-REP_L3` |
| 生成模式 | direct |
| 根因 | A3-RC-01 — 网络抖动致选主超时 |
| 表象入口 | OB-034 — 主备复制延迟持续升高 |
| 入口组 | EP-REP |
| 复杂度等级 | L3 (score=7) |
| 链路深度 | 4 |
| 涉及 OB 数 | 5 |
| 误导假设数 | 1 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 分布式
- 节点数: 3
- 数据库版本: GaussDB 6.0
- 关键配置:
  - `most_available_sync` = `1048576`
  - `cmserver_heartbeat_timeout` = `5s`
  - `cmserver_elction_timeout` = `15s`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| A3-RC-01 | RC | 网络抖动致选主超时 | root_cause |
| OB-039 | OB | 多个DN心跳连续超时 | intermediate |
| OB-040 | OB | CM检测到DN下线 | intermediate |
| OB-044 | OB | 选主流程启动未完成 | intermediate |
| OB-045 | OB | 集群进入无主状态 | intermediate |
| OB-034 | OB | 主备复制延迟持续升高 | surface |

### 因果边

- **A3-RC-01** → **OB-039**: 集群节点间网络链路发生间歇性高延迟和丢包，导致CM（Cluster Manager）组件发送的心跳包无法在规定时间内得到响应，多个DN节点被报告心跳超时。
- **OB-039** → **OB-040**: CM在连续多个心跳周期内未收到DN的响应后，根据集群仲裁规则，判定该DN节点已失联或故障，将其状态标记为下线，并触发集群状态变更流程。
- **OB-040** → **OB-044**: CM检测到主DN下线后，立即启动选主流程，尝试从存活的备DN中选举新的主节点。但由于网络抖动是全局性的，备DN之间的投票和状态同步消息同样无法及时送达，导致选主投票超时，流程无法在预定时间内完成。
- **OB-044** → **OB-045**: 选主流程因超时而失败，集群中没有任何一个DN节点能成功晋升为主节点，整个数据分片（Shard）或主备组进入无主状态，无法提供读写服务。
- **OB-045** → **OB-034**: 在无主状态下，原有的主备复制链路（WAL sender/receiver）因主节点缺失而中断。监控系统持续探测复制延迟，由于没有新的WAL日志从主库发送，备库的replay_lsn停滞不前，与一个不存在的sent_lsn的“差距”被计算为持续增长的延迟，触发告警。

## 误导假设

### 假设 1: A3-RC-02 — 备DN同步落后超阈值致接管被拒

- 支持该假设的 OB: OB-034, OB-055
- 排除证据: DBA通过gsql连接CM，使用`cm_ctl query -Cv`查看集群详细状态，发现备DN的同步状态在故障发生前一直是`Normal`，且`replay_diff`远低于配置的`most_available_sync`阈值。同时，检查备DN的pg_log，并未发现‘standby is not consistent with primary’或‘cannot promote standby due to lag’等拒绝接管的日志。这表明备库同步状态良好，并非因落后而被拒绝接管。

## 诊断过程

### 告警触发 [T+0m]

DBA收到监控平台告警，显示集群中某个分片（DN分片1）的主备复制延迟（replication lag）持续升高，已超过10分钟，且延迟值仍在不断增长。同时，该分片的部分只读查询开始报连接超时错误。

**观察到的现象**: OB-034

### 排查过程 [T+5m]

DBA首先尝试定位复制延迟的来源。通过gsql连接CN，查询`dbe_perf.replication_stat`视图，发现分片1的sent_lsn和replay_lsn差值巨大，且sent_lsn长时间未更新。登录到原主DN节点，发现gsql无法连接，提示‘could not connect to server’。使用`cm_ctl query`查看集群状态，发现分片1的主DN状态为`Unknown`，两个备DN状态为`Normal`但角色未变。此时，应用连接该分片的写操作全部失败，报‘cluster state is not normal’错误。

**观察到的现象**: OB-034, OB-042, OB-041

**执行的命令**:

```sql
gsql -d postgres -p 25308 -c "SELECT * FROM dbe_perf.replication_stat WHERE usename = 'repl';"
```

```sql
gsql -h dn1_primary -p 5432 -d postgres -c "\q"
```

```sql
cm_ctl query
```

**关键发现**: 复制延迟源于主DN失联，sent_lsn停止增长。集群CM显示主DN状态异常，但备DN未成功接管。

**考虑的假设**: A3-RC-02, A3-RC-01, A1-RC-02
**排除的假设**: A3-RC-02：检查备DN日志和同步状态，确认其并非因落后而拒绝接管。A1-RC-02：检查其他分片和CM节点，网络连通性正常，排除大规模网络分区。

### 根因确认 [T+20m]

DBA深入分析CM日志（`/var/log/cm/cm_server/`）。发现故障时间点附近，CM日志频繁出现‘heartbeat timeout from dn1_primary’和‘heartbeat timeout from dn1_standby1’等记录，表明多个DN同时出现心跳超时。紧接着，日志显示‘start election for dn1’但随后出现‘election timeout, no leader elected’。同时，运维团队提供的同一时间段内服务器网络监控图表显示，承载DN流量的物理交换机端口存在严重的包延迟抖动和少量丢包。结合CM选举超时配置（15秒）和网络抖动持续时间（超过20秒），确认选主流程因网络问题超时失败。

**确认根因**: A3-RC-01
**证据**: 1. CM日志显示多个DN心跳连续超时（OB-039）并触发选主（OB-044）。2. CM日志明确记录‘election timeout, no leader elected’，导致集群无主（OB-045）。3. 网络监控数据与CM心跳、选举超时时间线完全吻合，证实是网络抖动导致通信超时，进而使选主流程失败。

### 修复措施

1. 紧急联系网络团队，排查并修复底层网络交换机的端口故障，消除网络抖动。2. 网络恢复稳定后，通过CM手动强制指定一个备DN作为新的主节点：`cm_ctl switchover -D /data/dn1_standby1 -n dn1_standby1`。3. 验证新主DN状态为`Primary`，复制链路恢复，延迟告警消除。4. 事后复盘，评估并适当调整CM的`cmserver_heartbeat_timeout`和`cmserver_elction_timeout`参数，使其对短暂网络抖动更具容忍度，同时建议部署网络质量监控与CM组件的联动告警。

**修复操作**:

- 修复底层网络故障
- cm_ctl switchover 手动强制切换
- 调整CM超时参数
- 建立网络-CM联动监控
