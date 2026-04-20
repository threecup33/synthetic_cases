# 备DN同步延迟超阈值导致主DN故障后集群无主不可用

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `A3-RC-02_EP-CLU_L2` |
| 生成模式 | direct |
| 根因 | A3-RC-02 — 备DN同步落后超阈值致接管被拒 |
| 表象入口 | OB-041 — 集群进入不可用状态 |
| 入口组 | EP-CLU |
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
  - `recovery_max_workers` = `2`
  - `catchup2normal_wait_time` = `300s`
  - `sync_repl_timeout` = `10s`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| A3-RC-02 | RC | 备DN同步落后超阈值致接管被拒 | root_cause |
| OB-034 | OB | 主备复制延迟持续升高 | intermediate |
| OB-055 | OB | 备DN拒绝接管 | intermediate |
| OB-041 | OB | 集群进入不可用状态 | surface |

### 因果边

- **A3-RC-02** → **OB-034**: 由于备DN的I/O处理能力不足，无法及时应用主DN发送的WAL日志，导致备DN的replay_lsn持续落后于主DN的sent_lsn，复制延迟持续升高。
- **OB-034** → **OB-055**: 当主DN因硬件故障（如磁盘故障）意外宕机后，CM（Cluster Manager）触发故障切换流程。备DN在启动前会检查自身数据同步状态，发现其replay_lsn落后主DN最后发送的sent_lsn超过预设的阈值（如`recovery_max_workers`或`catchup2normal_wait_time`相关配置），认为数据同步不完整，拒绝提升为主DN。
- **OB-055** → **OB-041**: 由于所有可用的备DN均因同步落后而拒绝接管，集群中没有任何一个DN节点能够成功提升为主DN提供服务，导致整个集群（或该分片）进入无主状态，所有读写请求均无法被处理，集群对外表现为不可用。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发集群状态告警，显示集群状态为“不可用”。应用侧反馈所有数据库连接均失败，业务完全中断。通过gsql尝试连接任意CN节点均返回连接被拒绝的错误。

**观察到的现象**: OB-041

### 排查过程 [T+5m]

登录到集群管理节点，使用cm_ctl工具检查集群状态。发现其中一个分片（Shard）的DN实例状态异常。进一步查看该分片内各DN节点的详细状态。

**观察到的现象**: OB-034, OB-055, OB-041

**执行的命令**:

```sql
cm_ctl query
```

```sql
cm_ctl query -Cvd
```

```sql
gsql -p 25308 -d postgres -c "SELECT * FROM pg_stat_get_wal_senders();"
```

```sql
gsql -p 25309 -d postgres -c "SELECT * FROM pg_stat_get_wal_receiver();"
```

```sql
gsql -p 25309 -d postgres -c "SELECT pg_current_xlog_location(), pg_last_xlog_replay_location();"
```

**关键发现**: 1. cm_ctl query显示集群状态为“Unavailable”。2. 详细视图显示分片1的Primary DN（端口25308）状态为“Down”，其两个Standby DN（端口25309, 25310）状态为“Normal”但角色未变。3. 查询历史日志发现，在Primary DN宕机前，其WAL发送进程状态显示备DN的replay位置持续落后。4. 查询当前备DN（25309）的复制状态，显示其`replay_lsn`远落后于从已宕机主DN获取的最后`sent_lsn`。

**考虑的假设**: A3-RC-01, A3-RC-03, A3-RC-02
**排除的假设**: A3-RC-01: 网络监控显示DN节点间网络连通性正常，无丢包或延迟突增，排除网络抖动。, A3-RC-03: 检查cm_agent日志及配置文件，CM选举参数配置正确，且其他分片切换正常，排除CM配置错误。

### 根因确认 [T+25m]

深入分析备DN的日志和性能数据，确认同步落后的根本原因。检查备DN所在服务器的资源使用历史。

**确认根因**: A3-RC-02
**证据**: 1. 备DN（25309, 25310）的`pg_log`中存在大量日志"WAL receiver: waiting for WAL on timeline X to become available"，但随后是持续的应用延迟警告。2. 服务器监控历史显示，在故障发生前数小时，备DN所在物理机的磁盘I/O使用率持续接近100%，平均await时间高达数百毫秒，导致WAL回放进程（WAL replayer）应用日志极其缓慢。3. 查询`dbe_perf.session_stat`历史快照，发现备DN上存在一个长时间运行的分析型查询，占用了大量I/O资源。4. 综合判断，备DN因I/O资源被挤占，回放速度远低于主DN产生WAL的速度，造成严重且持续的复制延迟（OB-034）。当主DN故障时，落后的备DN因数据不完整而拒绝接管（OB-055），最终导致集群无主不可用（OB-041）。

### 修复措施

首先恢复集群可用性，然后解决根本问题。

**修复操作**:

- 1. 紧急方案：在确认数据可接受丢失风险后，手动修改备DN的恢复参数，临时调高`recovery_max_workers`并设置`catchup2normal_wait_time`为0，强制指定一个备DN（25309）提升为新的Primary DN。命令：`gs_ctl failover -D /gaussdb/data/dn1_standby1 -m fast`，然后通过cm_ctl刷新配置。
- 2. 根本解决：a. 终止备DN上影响I/O的慢查询。b. 优化该分析查询，避免在备库进行全表扫描等重I/O操作。c. 考虑将备DN部署到I/O性能更好的存储上，或进行读写分离路由优化，避免业务查询冲击备库回放。d. 设置更精细的备库资源组（resource pool），限制回放进程以外的查询资源使用。
- 3. 修复原Primary DN的硬件故障后，将其重新加入集群作为新的Standby DN。
