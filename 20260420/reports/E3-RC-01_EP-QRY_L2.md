# 主备切换前未检查备库状态致集群降级与查询响应飙升

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `E3-RC-01_EP-QRY_L2` |
| 生成模式 | direct |
| 根因 | E3-RC-01 — 前置环境条件检查未通过 |
| 表象入口 | OB-004 — 查询响应时间异常升高 |
| 入口组 | EP-QRY |
| 复杂度等级 | L2 (score=4) |
| 链路深度 | 3 |
| 涉及 OB 数 | 3 |
| 误导假设数 | 0 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 分布式
- 节点数: 6
- 数据库版本: GaussDB 6.0
- 关键配置:
  - `max_connections` = `5000`
  - `wal_keep_segments` = `1024`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| E3-RC-01 | RC | 前置环境条件检查未通过 | root_cause |
| OB-055 | OB | 备DN拒绝接管 | intermediate |
| OB-043 | OB | 集群进入降级运行状态 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | surface |

### 因果边

- **E3-RC-01** → **OB-055**: 运维人员执行主备切换前，未检查备库的同步状态和健康状态。备库因存在未回放的WAL日志或同步延迟，其内部状态未达到可接管主库的条件，因此在收到CM的切换指令后，拒绝执行接管操作。
- **OB-055** → **OB-043**: 由于备DN拒绝接管，集群管理器（CM）无法完成主备切换流程。原主DN因计划内维护或故障已停止，而备DN无法升主，导致该数据分片（Shard）或节点组（Node Group）失去可用的主节点，集群整体进入降级运行状态，部分数据分片不可写。
- **OB-043** → **OB-004**: 集群降级后，所有写入请求和部分涉及降级分片的查询请求会被路由到CN，CN需要等待或重试，导致请求堆积。同时，由于部分数据分片不可用，涉及这些分片的查询会超时或返回错误，从应用视角看整体查询响应时间异常升高。

## 诊断过程

### 告警触发 [T+0m]

DBA收到应用告警，多个核心业务查询响应时间（P99）从正常的200ms内飙升至10秒以上，大量请求超时，用户投诉系统卡顿。通过监控大盘，发现整体TPS下降，但活跃连接数（pg_stat_activity）居高不下。

**观察到的现象**: OB-004

### 排查过程 [T+5m]

DBA首先登录CN节点，使用gsql检查集群状态和慢查询。发现大量查询状态为‘active’，但执行时间远超正常。检查dbe_perf.session_stat_activity，发现许多查询在等待‘DN connection’。同时，应用日志显示大量连接CN超时。

**观察到的现象**: OB-043

**执行的命令**:

```sql
gsql -d postgres -c "SELECT * FROM dbe_perf.session_stat_activity WHERE state='active' AND now() - state_change > interval '5 second';"
```

```sql
cm_ctl query -Cvid
```

```sql
gsql -d postgres -c "SELECT * FROM pg_stat_activity WHERE application_name LIKE '%业务应用%' AND state='active' ORDER BY query_start DESC LIMIT 10;"
```

**关键发现**: 1. 大量业务查询卡在CN，等待DN响应。2. 执行cm_ctl query发现，集群状态为‘Degraded’。3. 进一步查看CM日志（/var/log/cm/cm_agent/xxx.log），发现关于DN Group 1的告警，提示主备切换失败，备节点拒绝升主。

**考虑的假设**: C1-RC-01, B4-RC-01, A3-RC-02
**排除的假设**: C1-RC-01: 检查CN和DN节点CPU使用率，均未超过70%，排除CPU瓶颈。, B4-RC-01: 检查线程池使用情况（pg_stat_threadpool），未达到上限，排除线程池满。, A3-RC-02: 虽然现象类似备库落后，但根本触发点是人为切换操作，而非自然的同步延迟超阈值。

### 根因确认 [T+20m]

DBA聚焦于DN Group 1切换失败的问题。查看故障时间点附近的CM管理日志和备DN的pg_log。发现运维人员在T-10m执行了计划内主备切换命令（cm_ctl switchover），但命令执行后返回了失败信息。备DN的日志显示在收到升主请求时，因‘recovery is not in progress’或‘WAL replay lag too large’等状态检查未通过，拒绝了接管请求。进一步核查，发现运维人员在执行cm_ctl switchover前，未使用gsql连接到备库查询pg_stat_replication确认同步状态，也未使用cm_ctl check检查集群健康度，直接执行了切换命令。

**执行的命令**:

```sql
tail -100 /var/log/cm/cm_server/cm_server.log | grep -A5 -B5 'switchover'
```

```sql
ssh standby_dn "tail -50 /gaussdb/data/db1/pg_log/postgresql-*.log | grep -i 'reject.*takeover'"
```

```sql
gsql -h original_standby_ip -d postgres -c "SELECT * FROM pg_stat_get_wal_receiver();" --（切换失败后执行，用于复盘）
```

**确认根因**: E3-RC-01
**证据**: 1. CM日志明确记录switchover操作因备节点拒绝而失败。2. 备DN的数据库日志中存在明确条目：‘rejecting takeover request because recovery is not in a consistent state’。3. 运维操作记录显示，执行切换前无任何对备库同步状态（sent_lsn, replay_lsn, sync_state）或健康状态（cm_ctl check）的检查步骤。

### 修复措施

1. 紧急恢复：由于原主DN已正常停止，且数据完好，立即在原主DN节点上启动数据库进程（gs_ctl start），使其重新加入集群作为主节点。2. 集群状态恢复：CM检测到原主DN上线后，自动将其恢复为主角色，集群状态从‘Degraded’恢复为‘Normal’。3. 流程整改：修订主备切换SOP，强制要求在切换前必须执行以下检查：a) 使用`cm_ctl check`确保集群整体健康。b) 在备库执行`SELECT * FROM pg_stat_replication;`确认同步状态为‘Sync’或‘Potential’，且replay_lsn接近sent_lsn。c) 检查备库无长时间运行的查询或事务。

**修复操作**:

- 在原主DN节点执行: gs_ctl start -D /gaussdb/data/db1 -Z datanode
- 监控集群状态直到恢复: cm_ctl query -Cvid
- 观察应用监控，确认查询响应时间恢复正常。
