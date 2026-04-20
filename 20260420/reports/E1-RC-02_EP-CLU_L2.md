# 备库磁盘I/O瓶颈致复制延迟过高，主DN故障后集群因备DN拒绝接管而不可用

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `E1-RC-02_EP-CLU_L2` |
| 生成模式 | direct |
| 根因 | E1-RC-02 — 备库I/O能力不足（apply lag） |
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
  - `synchronous_standby_names` = `ANY 1(dn_6001, dn_6002)`
  - `recovery_min_apply_delay` = `0`
  - `wal_receiver_timeout` = `60s`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| E1-RC-02 | RC | 备库I/O能力不足（apply lag） | root_cause |
| OB-034 | OB | 主备复制延迟持续升高 | intermediate |
| OB-055 | OB | 备DN拒绝接管 | intermediate |
| OB-041 | OB | 集群进入不可用状态 | surface |

### 因果边

- **E1-RC-02** → **OB-034**: 备库数据节点的磁盘I/O性能（如IOPS、吞吐量、延迟）严重不足，导致WAL日志回放（apply）速度远低于主库WAL发送（send）速度，主备间的LSN差距持续拉大，表现为复制延迟持续升高。
- **OB-034** → **OB-055**: 当主库数据节点（DN）发生故障，集群管理器（CM）触发高可用切换时，备DN需要检查自身回放进度是否满足接管条件（如`recovery_min_apply_delay`、同步状态阈值）。由于备库I/O能力不足导致复制延迟过高，其回放LSN严重落后于故障主库的最后提交LSN，因此备DN判定自身数据不满足一致性要求，拒绝执行接管流程。
- **OB-055** → **OB-041**: 在分布式GaussDB集群中，每个分片（Shard）需要保证多数派可用。当主DN故障且所有符合条件的备DN均因复制延迟过高而拒绝接管时，该分片将无法选举出新的主DN，导致该分片数据不可读写。若多个关键分片同时进入此状态，将导致整个集群对外服务不可用。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发“集群状态异常”告警。DBA通过CM管理界面或`cm_ctl query`命令查看，发现集群状态为“不可用（Unavailable）”，业务应用报告连接数据库失败。

**观察到的现象**: OB-041

### 排查过程 [T+5m]

DBA首先检查集群组件状态。使用`cm_ctl query -Cvid`查看详细状态，发现分片组`group_1`的主DN `dn_6001`状态为“Down”，其两个备DN `dn_6002`和`dn_6003`状态均为“Standby”，但该分片无“Primary”角色，集群处于降级运行状态。尝试手动使用`cm_ctl switchover`命令指定`dn_6002`接管，命令执行失败，日志提示“candidate standby lsn is behind”。

**观察到的现象**: OB-043, OB-055

**执行的命令**:

```sql
cm_ctl query -Cvid
```

```sql
cm_ctl switchover -D /data/dn_6002 -v
```

**关键发现**: 主DN故障，备DN拒绝接管，分片无主。

**考虑的假设**: A3-RC-02, E1-RC-01
**排除的假设**: A3-RC-02：检查备DN日志未发现明显的同步落后阈值配置错误或网络中断导致WAL接收失败的记录。, E1-RC-01：检查主备节点间网络监控，未发现带宽持续占满或丢包率高的现象。

### 根因确认 [T+25m]

深入分析备DN状态。连接到尚可读的备DN `dn_6002`，查询复制延迟和系统性能历史。发现故障前，该备DN的`replay_lsn`长期大幅落后于主DN的`sent_lsn`，延迟达数小时。同时，检查该备DN所在服务器的历史监控，发现其数据盘在业务高峰期间磁盘利用率（util%）持续接近100%，平均等待时间（await）异常高。这表明备DN的磁盘I/O是瓶颈，导致WAL回放缓慢，积累了巨大的复制延迟。当主DN突然故障时，备DN因延迟过高无法满足数据一致性要求，故拒绝接管。

**确认根因**: E1-RC-02
**证据**: 1. 故障前`dbe_perf.replication_stat`视图显示`dn_6002`的`replay_lag`字段持续增长至数小时。2. 服务器监控显示备DN数据盘`await`指标长期高于500ms，`util%`持续在90%以上。3. 备DN日志在拒绝接管时记录“target lsn xxxx, current replay lsn yyyy, lag too large”。

### 修复措施

1. 紧急恢复：因原主DN无法立即恢复，协调业务停机时间，在延迟较低的另一个备DN（`dn_6003`，其I/O压力较小）上，临时调低集群的同步要求或使用`gs_ctl build`从其他完整副本重建，使其优先接管，恢复集群服务。
2. 根本解决：对I/O性能不足的备DN服务器进行硬件升级或优化（如更换高性能SSD、调整I/O调度策略）。同时，优化GaussDB配置，如调整`wal_receiver_timeout`、检查并优化引起大量WAL的批量操作。
3. 加强监控：对备库的复制延迟和底层磁盘I/O指标设置更严格的预警阈值。

**修复操作**:

- 在dn_6003上执行`cm_ctl switchover -D /data/dn_6003 --force`强制切换（评估数据丢失风险后）
- 升级dn_6002服务器磁盘为NVMe SSD
- 在集群层面设置`max_standby_archive_delay`和`max_standby_streaming_delay`以控制极端延迟下的行为
