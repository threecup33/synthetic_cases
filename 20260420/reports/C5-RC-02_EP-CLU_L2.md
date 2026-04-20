# 大规模数据加载致网络带宽耗尽，备库延迟超阈值引发集群不可用

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `C5-RC-02_EP-CLU_L2` |
| 生成模式 | direct |
| 根因 | C5-RC-02 — 主备同步数据量突增 |
| 表象入口 | OB-041 — 集群进入不可用状态 |
| 入口组 | EP-CLU |
| 复杂度等级 | L2 (score=4) |
| 链路深度 | 3 |
| 涉及 OB 数 | 3 |
| 误导假设数 | 0 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 主备
- 节点数: 2
- 数据库版本: GaussDB 6.0
- 关键配置:
  - `synchronous_commit` = `on`
  - `wal_sender_timeout` = `60s`
  - `replconninfo1` = `localhost=192.168.1.2 localport=5433 remotehost=192.168.1.3 remoteport=5433`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| C5-RC-02 | RC | 主备同步数据量突增 | root_cause |
| OB-032 | OB | 网络带宽使用率接近上限 | intermediate |
| OB-034 | OB | 主备复制延迟持续升高 | intermediate |
| OB-041 | OB | 集群进入不可用状态 | surface |

### 因果边

- **C5-RC-02** → **OB-032**: 主库执行了大规模数据迁移或批量数据加载操作，产生了远超日常的WAL日志量。这些WAL日志需要通过流复制通道实时传输到备库，导致主备间的网络流量激增，迅速消耗了可用带宽。
- **OB-032** → **OB-034**: 网络带宽被主备同步数据流占满，导致备库接收WAL日志的速度远低于主库产生的速度。备库的WAL接收进程（walreceiver）和应用进程（startup）无法及时处理积压的日志，导致备库的replay_lsn与主库的sent_lsn差距持续拉大，复制延迟不断升高。
- **OB-034** → **OB-041**: 在GaussDB主备集群中，当主库发生故障触发自动切换时，集群管理器（CM）会检查备库的复制延迟。如果备库的延迟超过预设的阈值（例如，`replconninfo`中配置的`replconn_timeout`或CM的`candidate_standby_delay`），CM会认为备库数据不完整，拒绝其升主。此时，集群中没有可用的主节点，导致整个集群进入不可用状态，所有读写请求被拒绝。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发告警，显示数据库集群状态为不可用（Degraded）。应用反馈所有数据库连接均失败，返回“无法连接到服务器”错误。通过gsql尝试连接主库和备库均被拒绝。

**观察到的现象**: OB-041

### 排查过程 [T+5m]

登录到部署数据库的服务器，使用cm_ctl工具检查集群状态。发现CM服务运行正常，但集群状态显示为“Unavailable”。进一步查询CM的详细状态，发现主库进程已停止，备库处于“Standby”角色但CM日志显示其因复制延迟过高而被拒绝升主。

**观察到的现象**: OB-041, OB-034

**执行的命令**:

```sql
cm_ctl query -Cvid
```

```sql
cm_ctl check
```

```sql
tail -100 /gaussdb/app/cm/cm_server/log/cm_ctl-*.log
```

**关键发现**: CM日志关键行：`[FATAL] The standby node's delay exceeds the threshold, cannot be promoted as primary.` 集群状态为：`cluster_state   : Unavailable`。

**考虑的假设**: A3-RC-02, C5-RC-02
**排除的假设**: A3-RC-02: 备DN同步落后超阈值致接管被拒。此RC是结果，需要排查导致落后的根本原因。

### 根因确认 [T+15m]

检查备库的复制状态和系统资源。首先在备库上查询复制延迟，发现延迟高达数小时。接着检查主备服务器间的网络状况。通过历史监控数据发现，在故障发生前约1小时，主备间网络带宽使用率从平时的10%飙升至接近100%并持续至今。同时，查询主库的pg_stat_replication视图历史快照（如有）或检查主库pg_log，发现故障前有大量INSERT操作日志。最终与业务团队确认，他们在故障时间点附近启动了一个历史数据迁移任务，向主库批量导入了数TB的数据。

**执行的命令**:

```sql
gsql -d postgres -p 5433 -c "SELECT now() - pg_last_xact_replay_timestamp() AS replication_delay;"
```

```sql
gsql -d postgres -p 5432 -c "SELECT pid, application_name, client_addr, state, sent_lsn, write_lsn, flush_lsn, replay_lsn, write_lag, flush_lag, replay_lag FROM pg_stat_replication;"
```

```sql
sar -n DEV 1 5 | grep eth0
```

```sql
grep 'INSERT INTO' /gaussdb/data/dn1/pg_log/postgresql-$(date +%Y-%m-%d).log | head -20
```

**确认根因**: C5-RC-02
**证据**: 1. 网络监控图表显示主备间带宽在故障前1小时起持续饱和（OB-032）。2. 备库查询显示复制延迟巨大（OB-034）。3. 主库日志和业务方确认存在大规模数据加载操作。4. CM日志明确指出备库因延迟超阈值无法升主，导致集群不可用（OB-041）。因果链清晰：大规模数据加载 -> 网络带宽饱和 -> 复制延迟激增 -> 故障切换时备库因延迟过高无法接管。

### 修复措施

1. 紧急暂停业务方的数据迁移任务。2. 由于原主库进程已异常停止，且备库延迟过高，选择在原主库服务器上以原数据目录重启数据库进程（`gs_ctl start -D /gaussdb/data/dn1 -M primary`），并通知CM将其重新加入集群作为主库。3. 待集群恢复可用后，与业务方重新规划数据迁移方案，建议在业务低峰期进行，并考虑分批执行、调整`max_wal_senders`和`wal_sender_timeout`、或临时提升主备间网络带宽。4. 优化CM配置，针对此类预期内的大数据操作，可临时调整备库升主的延迟容忍阈值（需谨慎评估数据丢失风险）。

**修复操作**:

- 通知业务暂停数据迁移任务
- gs_ctl start -D /gaussdb/data/dn1 -M primary
- cm_ctl set --param --agent --key=restart_timeout --value=300
- 与业务方制定分批迁移方案
