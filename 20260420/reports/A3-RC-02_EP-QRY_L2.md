# 备DN同步延迟超阈值导致主DN故障后集群无主，业务查询超时

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `A3-RC-02_EP-QRY_L2` |
| 生成模式 | direct |
| 根因 | A3-RC-02 — 备DN同步落后超阈值致接管被拒 |
| 表象入口 | OB-004 — 查询响应时间异常升高 |
| 入口组 | EP-QRY |
| 复杂度等级 | L2 (score=5) |
| 链路深度 | 3 |
| 涉及 OB 数 | 3 |
| 误导假设数 | 0 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 分布式
- 节点数: 6
- 数据库版本: GaussDB 6.0
- 关键配置:
  - `replconninfo1` = `localhost=192.168.1.11 localport=5433 remotehost=192.168.1.12 remoteport=5433`
  - `max_size_for_xlog_replay` = `100GB`
  - `synchronous_standby_names` = `*`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| A3-RC-02 | RC | 备DN同步落后超阈值致接管被拒 | root_cause |
| OB-034 | OB | 主备复制延迟持续升高 | intermediate |
| OB-055 | OB | 备DN拒绝接管 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | surface |

### 因果边

- **A3-RC-02** → **OB-034**: 由于备DN同步落后，其回放LSN（replay_lsn）与主DN发送的LSN（sent_lsn）之间的差距持续增大，导致主备复制延迟监控指标持续升高。
- **OB-034** → **OB-055**: 当主DN因硬件故障（如磁盘I/O错误）异常退出后，集群管理组件（CM）触发选主流程。备DN在启动前会检查自身数据同步状态，若其replay_lsn落后主DN最后发送的sent_lsn超过预设阈值（如max_size_for_xlog_replay），则认为数据差异过大，拒绝提升为主DN，以确保数据一致性。
- **OB-055** → **OB-004**: 备DN拒绝接管导致该数据分片（Shard）长时间处于无主状态。发往该分片的业务查询（DML/查询）因无法找到可用的主DN进行读写操作，连接被拒绝或长时间等待，最终表现为应用端查询响应时间异常升高或超时。

## 诊断过程

### 告警触发 [T+0m]

DBA收到监控告警，显示核心业务应用大量查询超时，响应时间（P99）从平时的50ms飙升至5秒以上。应用日志显示连接到数据库特定分片时出现连接超时或执行超时错误。

**观察到的现象**: OB-004

### 排查过程 [T+5m]

DBA首先登录到协调节点（CN），使用gsql检查集群状态和活动会话。发现部分查询在等待某个特定DN（假设为dn_6001）的响应。进一步检查该DN状态。

**观察到的现象**: OB-055, OB-044

**执行的命令**:

```sql
gsql -d postgres -c "SELECT node_name, node_type, state FROM pgxc_node;"
```

```sql
gsql -d postgres -c "SELECT query, waiting, state FROM dbe_perf.session_stat WHERE waiting = true;"
```

```sql
cm_ctl query -Cvid dn_6001
```

**关键发现**: cm_ctl查询显示dn_6001的状态为“Down”。其对应的备DN（dn_6001_standby）状态为“Standby”，但未自动提升为“Primary”。集群管理日志（/var/log/cm/cm_agent.log）显示选主流程已启动但未完成，备DN拒绝了提升请求。

**考虑的假设**: A3-RC-01, A3-RC-03, A3-RC-02
**排除的假设**: A3-RC-01（网络抖动致选主超时）：检查网络监控和CM日志，未发现选主期间有大规模网络丢包或延迟抖动。, A3-RC-03（CM配置错误致选主失败）：对比其他正常DN的CM配置，未发现dn_6001相关配置有差异。

### 根因确认 [T+15m]

DBA登录到备DN（dn_6001_standby）主机，检查其数据库日志和数据同步状态。重点查看故障前的主备延迟情况以及备DN启动时的检查日志。

**确认根因**: A3-RC-02
**证据**: 1. 查询备DN的pg_stat_replication视图历史快照（若有监控）或检查其pg_log日志，发现故障前主备延迟（sent_lsn - replay_lsn）已持续增长至超过80GB。
2. 检查备DN的启动日志（/gaussdb/data/dn_6001_standby/pg_log/postgresql-*.log），发现明确错误信息：“FATAL: the difference between receiveLsn and replayLsn is 85GB, larger than max_size_for_xlog_replay(100GB), can not start as primary.” 这表明备DN因同步落后过多，在选主时主动拒绝了提升。
3. 追溯发现，故障前主DN（dn_6001）曾执行一个持续数小时的大型数据批处理作业（未分批），产生了海量WAL日志，导致备DN回放速度跟不上。

### 修复措施

由于原主DN因磁盘故障已无法恢复，且备DN数据落后过多无法直接接管，需进行数据重建以恢复该分片服务。

**修复操作**:

- 1. 使用cm_ctl工具将故障的dn_6001从集群配置中暂时移除。
- 2. 在另一台健康服务器上，使用gs_basebackup从当前最新的备DN（dn_6001_standby）拉取基础备份。
- 3. 由于备DN数据非最新，需从归档中恢复故障后产生的WAL日志（需确保归档完整）。
- 4. 将重建后的DN以新节点身份加入集群，并配置为主DN。
- 5. 事后优化：对批处理作业进行拆分，增加中间提交点；调整备DN的回放相关参数（如wal_receiver_buffer_size），并加强主备延迟监控告警。
