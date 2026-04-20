# 网络分区引发脑裂导致主备复制延迟持续告警

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `A3-RC-04_EP-REP_L2` |
| 生成模式 | direct |
| 根因 | A3-RC-04 — 脑裂致多节点同时竞选 |
| 表象入口 | OB-034 — 主备复制延迟持续升高 |
| 入口组 | EP-REP |
| 复杂度等级 | L1 (score=4) |
| 链路深度 | 3 |
| 涉及 OB 数 | 3 |
| 误导假设数 | 0 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 主备
- 节点数: 3
- 数据库版本: openGauss 5.0.0
- 关键配置:
  - `synchronous_standby_names` = `ANY 1(node1,node2)`
  - `replconninfo1` = `localhost=192.168.1.10 localport=5432 localheartbeatport=5434 remotehost=192.168.1.11 remoteport=5432 remoteheartbeatport=5434`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| A3-RC-04 | RC | 脑裂致多节点同时竞选 | root_cause |
| OB-039 | OB | 多个DN心跳连续超时 | intermediate |
| OB-044 | OB | 选主流程启动未完成 | intermediate |
| OB-034 | OB | 主备复制延迟持续升高 | surface |

### 因果边

- **A3-RC-04** → **OB-039**: 网络分区导致集群分裂为两个或多个无法通信的子集，每个子集内的节点相互可见，但子集间心跳探测（通过CM组件）持续失败，表现为多个DN节点报告对端心跳超时。
- **OB-039** → **OB-044**: 心跳连续超时触发CM的故障检测机制，CM判断原主节点失联，在各自所在的网络分区内启动选主流程。但由于网络分区未恢复，两个分区内的备DN都认为自己是多数派并尝试竞选，导致选主流程在全局层面无法达成共识，陷入僵局。
- **OB-044** → **OB-034**: 选主流程未完成，导致集群长时间处于无主状态。WAL发送进程（WAL sender）因无法确定有效的主DN而停止工作或频繁启停，备库接收不到新的WAL日志，replay_lsn停滞不前，与sent_lsn（或主库的flush_lsn）的差距持续拉大，表现为复制延迟不断升高。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发告警，显示备库（Standby）的复制延迟（replay_lag）持续升高，已超过10分钟，且延迟值仍在不断增长。同时收到备库WAL接收进程状态异常的告警。

**观察到的现象**: OB-034

### 排查过程 [T+5m]

DBA首先登录备库，检查复制状态和WAL接收进程。发现备库的pg_stat_replication视图中没有记录，意味着WAL sender连接已断开。尝试连接主库失败。转而通过集群管理工具检查集群状态。

**观察到的现象**: OB-034, OB-041, OB-044

**执行的命令**:

```sql
gsql -d postgres -p 5432 -c "SELECT pid, application_name, client_addr, state, sync_state, sent_lsn, write_lsn, flush_lsn, replay_lsn, write_lag, flush_lag, replay_lag FROM pg_stat_replication;"
```

```sql
gsql -d postgres -p 5432 -c "SELECT pg_last_wal_receive_lsn(), pg_last_wal_replay_lsn(), pg_last_xact_replay_timestamp();"
```

```sql
cm_ctl query -Cvid
```

```sql
cm_ctl query -cms
```

**关键发现**: 1. 备库pg_stat_replication为空。2. 备库的pg_last_wal_replay_lsn长时间未变化。3. cm_ctl查询显示集群状态为“Unavailable”，且CM服务日志中有大量关于节点间心跳失败和选主启动的报错。

**考虑的假设**: E1-RC-01, A3-RC-02
**排除的假设**: E1-RC-01 (网络带宽不足致同步延迟)：备库完全收不到任何WAL，而非带宽不足导致的缓慢接收，且集群状态为不可用，非单纯性能问题。, A3-RC-02 (备DN同步落后超阈值致接管被拒)：当前集群处于无主状态，并非备库拒绝接管，而是根本无主可接。

### 根因确认 [T+15m]

进一步检查CM和DN的日志，并分析网络状况。发现主、备节点之间的物理网络交换机存在瞬时环路，触发STP协议收敛，导致主备节点间网络出现约30秒的分区。分区期间，原主和原备均与第三方仲裁节点（例如ETCD或另一个CM节点）失去联系，各自认为对方故障并尝试发起选主，形成脑裂。网络恢复后，由于双方都曾进入“竞选”状态且未妥善处理冲突，选主流程卡住。

**确认根因**: A3-RC-04
**证据**: 1. CM日志（/var/log/cm/cm_agent-xxx.log）中，在告警时间点附近，同时出现来自不同节点的“begin election”日志条目。2. 操作系统日志（/var/log/messages）显示网络接口有“link down/up”记录，与CM心跳超时时间点吻合。3. 使用cm_ctl check -B命令检查脑裂状态，输出确认存在脑裂风险或历史脑裂事件。

### 修复措施

解决网络分区问题后，需人工介入打破脑裂僵局，强制指定主节点，并重建健康的复制关系。

**修复操作**:

- 1. 联系网络团队确认并修复交换机配置，消除网络环路。
- 2. 停止所有节点的CM服务：`cm_ctl stop`。
- 3. 根据数据一致性判断（比较各节点的pg_control文件中的最新检查点LSN），选择LSN最大的节点作为新的主节点。
- 4. 在选定的新主节点上，以非CM模式启动数据库（`gs_ctl start -D /data/db1 -M primary`），并修改其postgresql.conf，移除`synchronous_standby_names`配置以防等待不存在的备库。
- 5. 在其他节点上，清理数据目录并使用gs_basebackup从新主节点重建备库。
- 6. 重新配置并启动所有节点的CM服务，恢复一主多备架构。
