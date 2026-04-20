# 主DN故障后因备库同步延迟超阈值导致集群无主不可用

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `A3-RC-02_EP-CLU_L1` |
| 生成模式 | direct |
| 根因 | A3-RC-02 — 备DN同步落后超阈值致接管被拒 |
| 表象入口 | OB-041 — 集群进入不可用状态 |
| 入口组 | EP-CLU |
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
  - `candidate_standby_threshold` = `1048576`
  - `replconninfo1` = `localhost=192.168.1.101 localport=5432 remotehost=192.168.1.102 remoteport=5432`
  - `replconninfo2` = `localhost=192.168.1.101 localport=5432 remotehost=192.168.1.103 remoteport=5432`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| A3-RC-02 | RC | 备DN同步落后超阈值致接管被拒 | root_cause |
| OB-055 | OB | 备DN拒绝接管 | intermediate |
| OB-041 | OB | 集群进入不可用状态 | surface |

### 因果边

- **A3-RC-02** → **OB-055**: 主DN因硬件故障异常退出后，集群管理组件（CM）触发自动选主。备DN检查自身回放进度，发现其回放LSN（replay_lsn）与故障前主DN的发送LSN（sent_lsn）差距超过配置的同步阈值（例如，超过candidate_standby_threshold），判定自身数据不满足一致性要求，因此拒绝提升为主DN。
- **OB-055** → **OB-041**: 由于所有可用的备DN均因同步落后而拒绝接管，集群中没有任何一个DN节点能够成功晋升为主DN。集群管理组件（CM）无法完成选主流程，导致整个集群（或该分片）失去可提供读写服务的主节点，进入不可用状态，所有客户端连接请求均失败。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发集群状态告警，显示集群状态为“不可用”。应用侧报告所有数据库连接均失败，错误信息为“could not connect to server: Connection refused”。通过gsql尝试连接任意CN节点均被拒绝。

**观察到的现象**: OB-041

### 排查过程 [T+5m]

登录到集群管理节点，使用cm_ctl工具检查集群状态。发现其中一个分片（例如，dn_6001）的状态异常，其主节点显示为“Unknown”，备节点状态为“Standby Need repair”或“Standby”。尝试手动执行switchover操作也失败。进一步查看CM的日志（/var/log/cm/cm_agent.log），发现大量关于选主失败和备节点拒绝提升的日志条目。

**观察到的现象**: OB-055, OB-044

**执行的命令**:

```sql
cm_ctl query -Cvid
```

```sql
cm_ctl switchover -n dn_6001 -D /gaussdb/data/dn1
```

```sql
tail -100 /var/log/cm/cm_agent.log | grep -E "failover|switchover|promote"
```

**关键发现**: cm_ctl query显示dn_6001分片无主节点。CM日志显示错误：“Candidate DN xxxx refused promotion because its replay lsn is behind the required lsn beyond threshold.”

**考虑的假设**: A3-RC-01, A3-RC-02, A3-RC-03
**排除的假设**: A3-RC-01 (网络抖动致选主超时)：检查网络监控和CM日志，未发现网络丢包或节点间心跳大规模超时的记录。, A3-RC-03 (CM配置错误致选主失败)：检查cm_agent.conf配置文件，复制连接信息和仲裁配置均正确，且其他分片选主正常。

### 根因确认 [T+15m]

登录到故障分片的备DN节点，检查其WAL回放状态。通过系统视图查询主备同步延迟历史，并检查数据库日志，确认在故障发生前，备库已经存在持续且较大的复制延迟。

**确认根因**: A3-RC-02
**证据**: 1. 在备DN上执行查询：`select * from pg_stat_get_wal_senders();` 和 `select * from pg_stat_get_wal_receiver();`，发现receiver的replay_lsn远小于sender的sent_lsn。
2. 查询历史延迟：`gsql -d postgres -c "select write_location, replay_location from pg_stat_replication;"` （在故障前主DN的残留日志或监控历史中），确认延迟已超过candidate_standby_threshold（1MB）配置。
3. 备DN的pg_log日志中存在记录：`LOG: standby promote is refused because the gap between receive LSN and replay LSN exceeds the threshold.` 这直接证明了备DN因同步落后而拒绝接管。

### 修复措施

由于自动选主失败，需要人工介入。方案一：如果业务允许短暂数据丢失，可以强制指定一个备DN提升为主（需确认数据差距可接受）。方案二：优先尝试修复原主DN（例如更换故障硬件），然后重启原主DN，使其重新加入集群。我们选择了方案二，并同步优化了导致复制延迟的慢查询。

**修复操作**:

- 1. 修复原主DN节点的硬件故障（更换故障磁盘）。
- 2. 使用原数据目录启动原主DN进程：`gs_ctl start -D /gaussdb/data/dn_6001 -M primary`。
- 3. 待原主DN启动并完成数据恢复后，通过cm_ctl重新将其设置为主节点：`cm_ctl set --mode primary -n dn_6001 -D /gaussdb/data/dn_6001`。
- 4. 集群状态恢复正常后，分析并优化导致备库回放慢的大事务或批量操作。
