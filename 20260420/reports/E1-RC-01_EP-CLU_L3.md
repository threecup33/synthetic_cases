# 网络带宽瓶颈引发WAL积压，最终导致分布式集群不可用

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `E1-RC-01_EP-CLU_L3` |
| 生成模式 | direct |
| 根因 | E1-RC-01 — 网络带宽不足致同步延迟 |
| 表象入口 | OB-041 — 集群进入不可用状态 |
| 入口组 | EP-CLU |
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
  - `max_wal_senders` = `8`
  - `wal_keep_segments` = `1024`
  - `replconninfo1` = `localhost=192.168.1.10 localport=5433 remotehost=192.168.1.11 remoteport=5433`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| E1-RC-01 | RC | 网络带宽不足致同步延迟 | root_cause |
| OB-034 | OB | 主备复制延迟持续升高 | intermediate |
| OB-025 | OB | WAL目录大小异常增长 | intermediate |
| OB-035 | OB | WAL sender进程断开 | intermediate |
| OB-055 | OB | 备DN拒绝接管 | intermediate |
| OB-041 | OB | 集群进入不可用状态 | surface |

### 因果边

- **E1-RC-01** → **OB-034**: 主备节点间网络带宽不足，导致WAL日志传输速率低于主库生成速率，备库回放位置持续落后于主库发送位置，复制延迟持续升高。
- **OB-034** → **OB-025**: 由于复制延迟持续升高，备库无法及时确认WAL日志接收，导致主库上的WAL日志文件无法被pg_archivecleanup或归档进程及时清理，WAL目录占用空间持续异常增长。
- **OB-025** → **OB-035**: WAL目录空间持续增长，最终导致主库磁盘空间耗尽，WAL sender进程尝试写入新的WAL段文件时因磁盘空间不足而失败，进程异常断开。
- **OB-035** → **OB-055**: 主库WAL sender进程断开，导致备库无法接收新的WAL日志。当主库因磁盘满或其他原因发生故障时，CM（Cluster Manager）触发主备切换。备库在接管前检查自身回放状态，发现与故障主库的最后同步点差距过大（因长期延迟），不符合接管条件，因此拒绝接管。
- **OB-055** → **OB-041**: 备DN拒绝接管，导致该数据分片（Shard）没有可用的主节点。在分布式集群中，如果多数派DN无法形成有效的主节点集合，CM将判定集群进入不可用状态，无法提供读写服务。

## 误导假设

### 假设 1: E1-RC-02 — 备库I/O能力不足（apply lag）

- 支持该假设的 OB: OB-034
- 排除证据: 通过登录备库节点检查，使用 `iostat -x 1` 观察磁盘I/O利用率低于50%，`dbe_perf.session_stat` 视图显示备库回放进程（WAL Receiver/Apply）状态为 `streaming` 但无I/O等待。同时，查询 `pg_stat_replication` 视图，发现 `sent_lsn` 与 `write_lsn` 的差距远大于 `write_lsn` 与 `flush_lsn` 的差距，表明延迟主要发生在网络传输阶段，而非备库的磁盘写入或回放阶段，排除了备库I/O能力不足的假设。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发告警，显示集群状态为不可用。业务应用反馈所有数据库连接失败，错误信息为 'could not connect to server'。通过CM管理界面查看，集群状态显示为 'Unavailable'。

**观察到的现象**: OB-041

### 排查过程 [T+5m]

首先通过 cm_ctl 查询集群详细状态，发现其中一个数据节点（DN1）的主备角色异常，原主库状态为 'Down'，备库状态为 'Standby' 但未成功升级为主。尝试手动执行切换命令 `cm_ctl switchover -D /gaussdb/data/dn1` 失败，报错提示备库同步状态不满足条件。

**观察到的现象**: OB-055

**执行的命令**:

```sql
cm_ctl query -Cvid
```

```sql
cm_ctl switchover -D /gaussdb/data/dn1 --time-out=30
```

**关键发现**: DN1备库拒绝接管，集群因关键分片无主而不可用。

**考虑的假设**: E1-RC-02, A3-RC-02
**排除的假设**: A3-RC-02 (备DN同步落后超阈值致接管被拒) 是当前现象的直接原因，但需要进一步探究同步落后的根源。

### 排查过程 [T+15m]

登录原主库节点（已宕机，但日志可查）和备库节点进行调查。检查原主库的 pg_log，发现宕机前有大量 'could not write to log file 0000XXXXXXXX: No space left on device' 错误。检查备库的 pg_log，发现切换前有 'remote query result failed: FATAL:  terminating walreceiver process due to administrator command' 以及 'requested WAL segment 0000XXXXXXXX has already been removed' 的警告。在备库上查询历史复制状态。

**观察到的现象**: OB-025, OB-035, OB-034

**执行的命令**:

```sql
tail -100 /gaussdb/data/dn1/pg_log/postgresql-*.log
```

```sql
gsql -p 5433 -d postgres -c "SELECT * FROM pg_stat_get_wal_senders();"
```

```sql
gsql -p 5433 -d postgres -c "SELECT slot_name, active, restart_lsn, confirmed_flush_lsn FROM pg_replication_slots;"
```

**关键发现**: 原主库WAL目录磁盘空间耗尽。备库显示在故障前，`pg_stat_get_wal_senders()` 中对应连接的状态曾长时间为 `streaming`，但 `sent_lsn` 与 `flush_lsn` 差距巨大（超过100GB）。同时，发现WAL目录（`pg_xlog`）占用异常高。

**考虑的假设**: E1-RC-02, C3-RC-01, E1-RC-01
**排除的假设**: E1-RC-02 (备库I/O能力不足) 被排除，证据见 red_herrings。C3-RC-01 (归档进程长期阻塞) 被排除，检查归档日志和配置，归档命令正常执行，但网络传输慢导致WAL产生速度大于归档清理速度。

### 根因确认 [T+30m]

结合网络监控数据深入分析。查询主备节点间的网络流量历史，发现在业务高峰时段（进行大规模数据批处理），主备间网络带宽利用率持续达到95%以上，接近物理上限。同时，在备库上使用 `gsql` 查询 `pg_stat_replication` 历史快照（如有）或分析日志时间戳，确认 `write_lsn` 的增长速率与网络带宽上限能支持的传输速率基本吻合，远低于主库 `sent_lsn` 的增长速率。

**确认根因**: E1-RC-01
**证据**: 1. 网络监控图表显示，在故障发生前24小时，主备节点间网络带宽持续饱和。2. 备库 `pg_stat_replication` 视图中，`sent_lsn` - `write_lsn` 的差值持续扩大，而 `write_lsn` - `flush_lsn` 差值很小，证明瓶颈在传输环节。3. 主库WAL生成速率估算（根据业务批处理量）超过当时可用网络带宽的传输能力。根本原因是网络带宽不足，无法承载突增的WAL同步流量，导致复制延迟累积。

### 修复措施

1. 紧急清理原主库WAL目录释放空间（移动或删除已归档的WAL文件）。2. 重启原主库DN进程，使其作为备库重新加入集群，从当前新主（临时提升其他节点或修复后）同步数据。3. 与网络团队协调，扩容主备数据库节点间的网络带宽。4. 优化批处理作业，将其拆分为更小的批次，避免短时间内产生海量WAL日志。5. 设置更积极的WAL归档和清理策略，并增加对主库WAL目录使用率和主备复制延迟的监控告警阈值。

**修复操作**:

- 清理主库磁盘空间并重启DN
- 协调网络扩容
- 优化批处理业务逻辑
- 增强监控告警
