# 备DN复制延迟过高导致主DN故障后集群无主不可用

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `A3-RC-02_EP-REP_L3` |
| 生成模式 | direct |
| 根因 | A3-RC-02 — 备DN同步落后超阈值致接管被拒 |
| 表象入口 | OB-034 — 主备复制延迟持续升高 |
| 入口组 | EP-REP |
| 复杂度等级 | L2 (score=7) |
| 链路深度 | 4 |
| 涉及 OB 数 | 5 |
| 误导假设数 | 1 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 分布式
- 节点数: 6
- 数据库版本: GaussDB 6.0
- 关键配置:
  - `candidate_standby_threshold` = `1048576`
  - `recovery_time_target` = `60`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| A3-RC-02 | RC | 备DN同步落后超阈值致接管被拒 | root_cause |
| OB-034 | OB | 主备复制延迟持续升高 | surface |
| OB-055 | OB | 备DN拒绝接管 | intermediate |
| OB-044 | OB | 选主流程启动未完成 | intermediate |
| OB-045 | OB | 集群进入无主状态 | intermediate |
| OB-041 | OB | 集群进入不可用状态 | intermediate |

### 因果边

- **A3-RC-02** → **OB-034**: 备DN因I/O性能瓶颈，WAL回放速度远低于主DN发送速度，导致sent_lsn与replay_lsn差距持续拉大，复制延迟持续升高。
- **OB-034** → **OB-055**: 当主DN因硬件故障宕机，CM触发故障切换时，备DN检测到自身replay_lsn落后主DN最后发送的sent_lsn超过预设阈值（如candidate_standby_threshold），为避免数据丢失，拒绝执行接管操作。
- **OB-055** → **OB-044**: 备DN拒绝接管导致CM发起的选主流程无法选出新的主DN，选主流程在等待备DN响应或尝试其他备DN时卡住，无法完成。
- **OB-044** → **OB-045**: 选主流程长时间无法完成，导致该分片（Shard）或实例组内没有可用的主DN，集群进入无主状态。
- **OB-045** → **OB-041**: 无主状态意味着该数据分片无法提供读写服务，对于依赖该分片的业务，整个集群表现为不可用状态，客户端请求失败。

## 误导假设

### 假设 1: A3-RC-01 — 网络抖动致选主超时

- 支持该假设的 OB: OB-044, OB-045
- 排除证据: 通过 `cm_ctl query` 和 `ping` 命令检查CM节点与各DN节点间网络连通性，发现网络RTT正常且无丢包。同时，查看CM日志 `/var/log/cm/cm_agent-xxx.log` 未发现大量网络超时或连接重置的记录，排除了网络抖动导致选主超时的可能。

## 诊断过程

### 告警触发 [T+0m]

监控平台触发告警，显示集群中某个分片（Shard 1）的主备复制延迟持续升高，超过10分钟未恢复。同时，业务侧反馈部分查询超时。

**观察到的现象**: OB-034

### 排查过程 [T+15m]

DBA登录OMS和其中一个CN节点，开始排查复制延迟原因。首先检查主备DN状态和复制进度。

**观察到的现象**: OB-034, OB-031

**执行的命令**:

```sql
gsql -p 25308 -d postgres -c "SELECT * FROM pg_stat_get_wal_senders();"
```

```sql
gsql -h standby_dn_ip -p 25308 -d postgres -c "SELECT * FROM pg_stat_get_wal_receiver();"
```

```sql
gsql -p 25308 -d postgres -c "SELECT sent_location, write_location, flush_location, replay_location FROM pg_stat_get_wal_senders() s, pg_stat_get_wal_receiver() r WHERE s.pid = r.pid;"
```

```sql
iostat -x 1 10 (在备DN节点执行)
```

**关键发现**: 发现备DN（node3）的replay_location严重落后于主DN（node2）的sent_location，延迟达数GB。iostat显示备DN数据盘util持续100%，await高达数百毫秒，表明存在严重I/O瓶颈。

**考虑的假设**: A3-RC-01, A3-RC-02
**排除的假设**: A3-RC-01 (通过检查网络连通性和CM日志排除)

### 根因确认 [T+40m]

在排查期间，主DN（node2）所在物理机因磁盘控制器故障突然宕机。CM立即触发故障切换，但集群状态迅速恶化。DBA紧急检查CM和备DN日志。

**执行的命令**:

```sql
cm_ctl query -Cvid
```

```sql
tail -f /var/log/cm/cm_server-xxx.log
```

```sql
ssh node3 'tail -f /path/to/gaussdb/log/pg_log/postgresql-xxx.log'
```

```sql
gs_ctl query -D /data/dn1 (在node3上执行)
```

**确认根因**: A3-RC-02
**证据**: CM日志显示已向备DN（node3）发送‘failover’指令。但备DN（node3）的数据库日志中出现关键错误：`"could not start WAL streaming: ERROR:  could not connect to the primary server: the replication lsn gap exceeds the limit, candidate_standby_threshold is 1048576"` 及 `"rejecting promotion request due to lag"`。同时，`cm_ctl query` 显示Shard 1状态为“Unavailable”，`gs_ctl query` 显示node3仍为“Standby”。这证实了由于复制延迟（OB-034）超过阈值，备DN拒绝接管（OB-055），是导致选主失败（OB-044）和集群无主（OB-045）的根本原因。

### 修复措施

由于原主DN硬件故障短期内无法恢复，且备DN因I/O问题无法接管，需采取紧急恢复措施。

**修复操作**:

- 1. 临时修复备DN的I/O问题：经硬件同事确认，备DN磁盘阵列缓存电池故障导致写策略降级。临时调整阵列写策略为‘Write Through’以恢复I/O性能。
- 2. 强制提升备DN：在确认备DN I/O性能恢复且延迟逐步缩小后，使用 `cm_ctl switchover -n node3 -D /data/dn1` 尝试切换，此时成功。
- 3. 数据修复与预防：原主DN修复后，通过 `gs_basebackup` 从新主DN重建，作为新备库加入集群。调整监控，对备DN的I/O性能和复制延迟设置更严格的告警阈值。
