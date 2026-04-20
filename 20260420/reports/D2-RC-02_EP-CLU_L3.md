# 网络分区引发脑裂致数据分叉与集群不可用

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `D2-RC-02_EP-CLU_L3` |
| 生成模式 | direct |
| 根因 | D2-RC-02 — 脑裂致主备数据分叉 |
| 表象入口 | OB-041 — 集群进入不可用状态 |
| 入口组 | EP-CLU |
| 复杂度等级 | L3 (score=7) |
| 链路深度 | 4 |
| 涉及 OB 数 | 5 |
| 误导假设数 | 1 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 分布式
- 节点数: 3
- 数据库版本: GaussDB 6.0
- 关键配置:
  - `replication_mode` = `1主2备同步流复制`
  - `cmserver_heartbeat_timeout` = `10s`
  - `enable_xlog_prune` = `on`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| D2-RC-02 | RC | 脑裂致主备数据分叉 | root_cause |
| OB-039 | OB | 多个DN心跳连续超时 | intermediate |
| OB-045 | OB | 集群进入无主状态 | intermediate |
| OB-055 | OB | 备DN拒绝接管 | intermediate |
| OB-042 | OB | 客户端连接全部被拒绝 | intermediate |
| OB-041 | OB | 集群进入不可用状态 | surface |

### 因果边

- **D2-RC-02** → **OB-039**: 网络分区导致主DN与部分备DN之间的心跳网络中断，CM（Cluster Manager）无法在超时时间内收到心跳响应。
- **OB-039** → **OB-045**: CM根据心跳超时判断主DN失联，触发选主流程。但由于网络分区，存活的备DN之间也无法有效通信，无法达成多数派共识，导致选主失败，集群进入无主状态。
- **OB-045** → **OB-055**: 在无主状态下，运维人员尝试手动指定一个备DN进行强制接管（gs_ctl failover）。但该备DN在检查自身数据一致性时，发现其回放点（replay_lsn）与从旧主DN最后接收到的WAL位置（sent_lsn）存在无法对齐的差异，表明在脑裂期间旧主可能仍在写入，导致数据分叉，因此拒绝接管以保护数据。
- **OB-055** → **OB-042**: 由于没有可用的主DN（旧主因网络分区被CM隔离，新主无法选出），CN（Coordinator Node）无法建立到任何有效DN的连接，因此拒绝所有新的客户端连接请求。
- **OB-042** → **OB-041**: 客户端连接全部被拒绝，意味着数据库服务对外完全中断，CM的集群状态视图显示所有DN角色异常，集群整体进入不可用状态。

## 误导假设

### 假设 1: D2-RC-01 — 硬件故障致数据页损坏

- 支持该假设的 OB: OB-055
- 排除证据: 备DN拒绝接管的日志中明确提示“WAL replay position mismatch”或“inconsistent timeline”，而非“page verification failed”或“invalid page header”。使用gs_check工具对备DN数据目录进行离线检查（gs_check -i CheckDataDir），未报告任何数据页checksum错误或坏块。同时，检查操作系统日志（/var/log/messages）和磁盘SMART状态，未发现硬件I/O错误或预警。因此排除硬件或数据页损坏导致备库拒绝接管的可能。

## 诊断过程

### 告警触发 [T+0m]

监控平台触发“集群状态异常”告警。DBA登录CM管理节点，使用cm_ctl查询集群状态，发现集群状态为“Unavailable”。同时，业务应用日志显示大量数据库连接失败错误。

**观察到的现象**: OB-041

### 排查过程 [T+5m]

DBA首先检查CM日志（/opt/huawei/install/data/cm/cm_server/日志）和集群状态详情。发现告警前有大量DN心跳超时记录。尝试连接CN执行简单查询失败。

**观察到的现象**: OB-039, OB-045, OB-042

**执行的命令**:

```sql
cm_ctl query -Cvid
```

```sql
tail -100 /opt/huawei/install/data/cm/cm_server/log/cm_server-*.log
```

```sql
gsql -d postgres -p 25308 -c 'select 1;'
```

**关键发现**: cm_ctl query显示三个DN实例状态均为“Unknown”，集群无主。CM日志显示在告警时间点附近，DN1（原主）与DN2、DN3之间的心跳连续超时。gsql连接CN返回“could not connect to server: Connection refused”。

**考虑的假设**: D2-RC-01, D2-RC-02
**排除的假设**: 初步怀疑硬件或数据损坏（D2-RC-01），但需要进一步检查备库拒绝接管的具体原因。

### 根因确认 [T+25m]

DBA登录到其中一个备DN（DN2）节点，检查其数据库日志（pg_log/）。发现关键日志：在心跳超时期间，旧主DN1的WAL发送进程断开，但稍后DN2又收到了来自DN1的WAL数据，随后出现时间线分支错误。同时，尝试手动激活DN2失败，日志明确提示时间线不一致。结合网络团队报告，确认在故障时段存在跨机柜网络交换机的短暂分区，导致DN1与DN2、DN3网络隔离，但DN1与部分CN和应用网络仍通，形成了脑裂。

**确认根因**: D2-RC-02
**证据**: 1. 网络故障报告证实了分区场景。2. DN2的数据库日志显示“received WAL from old primary after split-brain detected”和“new timeline diverged from current timeline”。3. 使用gs_ctl querybuild -D <DN2_data_dir> 显示其最新回放LSN与从DN1最后接收的LSN不连续，且时间线ID高于归档中的记录，证实脑裂期间两端都产生了写入，导致数据分叉。

### 修复措施

由于脑裂导致数据分叉，需人工决策以哪个数据副本为基础恢复集群。评估后决定以数据更完整的旧主DN1（网络恢复后已自动停止服务）为基础，重建备库。

**修复操作**:

- 1. 确保旧主DN1实例完全停止。
- 2. 使用gs_basebackup从DN1拉取全新的基础备份，部署到DN2和DN3节点。
- 3. 修改DN2、DN3的recovery.conf指向DN1作为新的主库。
- 4. 启动DN2、DN3作为新备库，建立复制。
- 5. 在CM中重新注册并启动DN1为主DN，DN2、DN3为备DN。
- 6. 验证集群状态恢复正常，业务连接成功。
- 7. 与网络团队复盘，优化网络架构，增加心跳链路冗余，并调整CM心跳超时与仲裁策略。
