# 备DN复制延迟过高导致主DN故障后集群无主不可用

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `A3-RC-02_EP-QRY_L3` |
| 生成模式 | direct |
| 根因 | A3-RC-02 — 备DN同步落后超阈值致接管被拒 |
| 表象入口 | OB-004 — 查询响应时间异常升高 |
| 入口组 | EP-QRY |
| 复杂度等级 | L3 (score=7) |
| 链路深度 | 4 |
| 涉及 OB 数 | 5 |
| 误导假设数 | 1 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 分布式
- 节点数: 6
- 数据库版本: GaussDB 6.0
- 关键配置:
  - `max_replication_lag` = `1048576KB`
  - `replication_type` = `1`
  - `sync_commit` = `on`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| A3-RC-02 | RC | 备DN同步落后超阈值致接管被拒 | root_cause |
| OB-034 | OB | 主备复制延迟持续升高 | intermediate |
| OB-055 | OB | 备DN拒绝接管 | intermediate |
| OB-045 | OB | 集群进入无主状态 | intermediate |
| OB-041 | OB | 集群进入不可用状态 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | surface |

### 因果边

- **A3-RC-02** → **OB-034**: 备DN因I/O性能瓶颈或网络带宽不足，导致WAL日志回放速度远低于主DN发送速度，复制延迟持续累积并超过健康阈值。
- **OB-034** → **OB-055**: 当主DN发生故障，CM（Cluster Manager）触发故障切换。备DN检测到自身回放LSN落后主DN最后发送的LSN超过配置的max_replication_lag阈值，认为数据不一致，拒绝提升为主DN。
- **OB-055** → **OB-045**: 由于所有备DN均因复制延迟过高而拒绝接管，集群中没有任何DN节点能满足成为新主节点的条件，导致该分片（Shard）进入无主状态。
- **OB-045** → **OB-041**: 分布式集群中，部分DN分片处于无主状态，导致涉及这些分片的分布式事务无法完成，整个集群对外表现为不可用，无法处理写入和部分读取请求。
- **OB-041** → **OB-004**: 集群不可用状态导致应用发起的查询要么被拒绝连接，要么在CN（Coordinator Node）上长时间等待DN的响应，最终表现为查询超时和响应时间异常升高。

## 误导假设

### 假设 1: A3-RC-01 — 网络抖动致选主超时

- 支持该假设的 OB: OB-039, OB-045
- 排除证据: 通过 `cm_ctl query` 检查集群状态，发现CM进程本身运行正常，节点间网络心跳（ping）和指定端口（如数据库端口、CM通信端口）的连通性测试均无丢包和延迟异常。同时，查看CM日志 `/var/log/cm/cm_agent-xxx.log`，未发现频繁的`heartbeat timeout`告警，只有明确的`standby reject promotion due to lag`日志，排除了网络抖动导致选主流程超时的可能。

## 诊断过程

### 告警触发 [T+0m]

DBA收到应用告警，核心业务接口大量超时。通过监控大盘发现，数据库集群平均查询响应时间（P99）从平时的50ms飙升至5s以上，且失败率激增。

**观察到的现象**: OB-004

### 排查过程 [T+5m]

DBA首先登录一个CN节点，使用gsql连接数据库，检查当前活动会话和集群状态。

**观察到的现象**: OB-005, OB-034, OB-041

**执行的命令**:

```sql
gsql -d postgres -p 25308 -c "SELECT * FROM dbe_perf.session_stat_activity WHERE state='active' AND duration > 5000000;"
```

```sql
gsql -d postgres -p 25308 -c "SELECT * FROM pg_stat_replication;"
```

```sql
cm_ctl query -Cvid all
```

**关键发现**: 1. `session_stat_activity`中有大量`active`状态的查询，等待事件多为`cluster wait event`。2. `pg_stat_replication`显示部分备DN的`replay_lag`非常大（超过1GB）。3. `cm_ctl query`显示集群状态为`Unavailable`，且`dn_6001`分片的状态为`Unknown`，其备DN状态为`Standby Need repair`。

**考虑的假设**: A3-RC-01, A3-RC-02
**排除的假设**: 初步怀疑是网络问题（A3-RC-01）导致选主失败。但检查了CM日志和节点间网络，未发现异常心跳超时，暂时排除。

### 根因确认 [T+25m]

DBA聚焦于`dn_6001`分片，进一步分析其备DN拒绝接管的具体原因。检查该备DN的日志和复制状态。

**确认根因**: A3-RC-02
**证据**: 登录到`dn_6001`的备节点，查看其`pg_log`目录下的最新日志，发现关键条目：`FATAL:  could not promote standby because replication lag exceeds the configured limit max_replication_lag (1048576KB)`。同时，使用`gs_ctl query -D /gaussdb/data/dn1`确认该备DN的`Latest replayed LSN`与故障前主DN的`Latest sent LSN`差距巨大（约1.5GB），远超`max_replication_lag`参数（1GB）的限制。结合之前观察到的持续高复制延迟（OB-034），确认根因为备DN同步落后超阈值，在主DN故障时拒绝接管。

### 修复措施

由于集群已不可用，优先恢复服务。然后解决复制延迟的根本问题。

**修复操作**:

- 1. 紧急介入，使用`cm_ctl switchover -n nodeX -D /gaussdb/data/dn1 --force`命令，强制指定一个备DN（即使延迟高）提升为新主，先恢复集群可用性。
- 2. 服务恢复后，分析导致复制延迟的根本原因：检查备DN的磁盘I/O性能（iostat），发现其磁盘util持续100%，存在性能瓶颈。
- 3. 迁移该备DN的数据目录到更高性能的存储上，并重新构建备库。
- 4. 审视并优化`max_replication_lag`阈值，确保与业务RTO匹配，并加强复制延迟的监控告警。
