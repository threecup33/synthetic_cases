# 容灾倒换因备集群数据延迟失败致集群不可用

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `A5-RC-03_EP-CLU_L2` |
| 生成模式 | direct |
| 根因 | A5-RC-03 — 备集群数据未追齐主集群 |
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
  - `synchronous_standby_names` = `ANY 1(node1,node2)`
  - `recovery_min_apply_delay` = `0`
  - `wal_keep_segments` = `1024`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| A5-RC-03 | RC | 备集群数据未追齐主集群 | root_cause |
| OB-034 | OB | 主备复制延迟持续升高 | intermediate |
| OB-055 | OB | 备DN拒绝接管 | intermediate |
| OB-041 | OB | 集群进入不可用状态 | surface |

### 因果边

- **A5-RC-03** → **OB-034**: 由于容灾演练或主集群故障，触发容灾倒换流程。但备集群（灾备集群）的DN节点因网络或I/O瓶颈，其回放LSN（replay_lsn）长期落后于主集群的发送LSN（sent_lsn），导致主备复制延迟持续升高，数据未同步。
- **OB-034** → **OB-055**: 当主集群发生故障，CM（Cluster Manager）尝试在备集群中选举新的主DN。根据GaussDB高可用策略，备DN在接管前会检查自身数据同步状态。由于复制延迟过高，备DN的replay_lsn与故障主DN的flush_lsn差距超过`synchronous_standby_names`或内部健康检查阈值，备DN判定自身数据不完整，拒绝提升为主DN。
- **OB-055** → **OB-041**: 多个备DN均因数据延迟而拒绝接管，导致集群中无任何DN节点能成功晋升为主DN。CM无法组建新的可用多数派，整个集群（或该分片）失去读写服务能力，进入不可用状态。

## 诊断过程

### 告警触发 [T+0m]

监控平台触发“集群状态异常”告警。DBA通过CM管理界面或gs_ctl工具查询，发现整个数据库集群状态为“Unavailable”，所有业务连接均失败。

**观察到的现象**: OB-041

### 排查过程 [T+5m]

DBA首先登录CM管理节点，使用cm_ctl查询集群状态，发现多个DN实例状态为“Unknown”或“Down”。尝试手动指定节点进行主备切换（switchover）或故障切换（failover）时，命令执行失败。进一步检查各DN日志。

**观察到的现象**: OB-043, OB-055

**执行的命令**:

```sql
cm_ctl query -Cv
```

```sql
cm_ctl switchover -n <node_name> -D <data_path>
```

```sql
tail -100 /gaussdb/data/dn1/pg_log/postgresql-*.log
```

**关键发现**: cm_ctl query显示集群处于降级状态，部分DN离线。switchover命令报错提示“Candidate standby is not ready for promotion”。DN日志中存在大量“WARNING: remote query failed”、“FATAL: could not connect to the primary server”以及“LOG: rejecting promotion due to incomplete recovery”等记录。

**考虑的假设**: A5-RC-01, A5-RC-04, A5-RC-03
**排除的假设**: A5-RC-01 (容灾网络中断)：检查备集群节点间及与主集群历史网络连接记录，未发现大规模中断告警。, A5-RC-04 (倒换时主集群未完全停止)：检查原主集群节点，确认其进程已因硬件故障被OS终止，不存在残留进程。

### 根因确认 [T+25m]

DBA聚焦于备集群数据同步状态。通过查询备集群DN的系统视图，并与故障前主集群的监控快照对比，确认数据延迟是根本原因。

**确认根因**: A5-RC-03
**证据**: 在幸存的备DN上执行查询：`SELECT pid, application_name, sent_lsn, write_lsn, flush_lsn, replay_lsn FROM pg_stat_replication;` 发现replay_lsn严重落后于sent_lsn（差距达数十GB）。进一步查询`SELECT * FROM pg_stat_get_wal_senders();` 并结合历史监控图表，发现在故障发生前数小时，主备复制延迟（OB-034）已开始持续升高并维持在高位，这意味着备集群数据长期未追齐主集群。当主集群故障时，备DN数据不完整，拒绝接管。

### 修复措施

由于主集群已完全故障且数据延迟过大，无法快速恢复服务。采取紧急措施：1. 优先尝试从归档日志中恢复备集群至最新状态。2. 若时间不允许，则基于最新的可用备份（备集群当前数据）重建新集群，并接受部分数据丢失。事后优化：加强主备复制延迟监控告警，优化备集群I/O配置，并定期进行容灾演练验证数据同步状态。

**修复操作**:

- 1. 使用gs_ctl在备DN执行`build -b standby_full -D <data_dir>`尝试从远程归档拉取缺失的WAL日志进行恢复。
- 2. 评估数据延迟gap的可接受性，若无法等待恢复，则利用gs_basebackup从当前最新的备DN拉取数据，搭建新集群。
- 3. 调整备集群`recovery_parallel_workers`参数以加速回放，并检查存储I/O性能。
