# 备DN复制延迟过高导致主DN故障后集群无主不可用

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `A3-RC-02_EP-CLU_L3` |
| 生成模式 | direct |
| 根因 | A3-RC-02 — 备DN同步落后超阈值致接管被拒 |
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
  - `candidate_standby_threshold` = `1048576`
  - `wal_receiver_timeout` = `60s`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| A3-RC-02 | RC | 备DN同步落后超阈值致接管被拒 | root_cause |
| OB-034 | OB | 主备复制延迟持续升高 | intermediate |
| OB-055 | OB | 备DN拒绝接管 | intermediate |
| OB-044 | OB | 选主流程启动未完成 | intermediate |
| OB-045 | OB | 集群进入无主状态 | intermediate |
| OB-041 | OB | 集群进入不可用状态 | surface |

### 因果边

- **A3-RC-02** → **OB-034**: 备DN因I/O性能瓶颈或网络带宽不足，导致WAL日志回放速度远低于主DN的生成速度，复制延迟持续累积。
- **OB-034** → **OB-055**: 当主DN故障触发选主时，CM（Cluster Manager）要求备DN的LSN（Log Sequence Number）与旧主DN的LSN差距必须在`candidate_standby_threshold`参数定义的阈值内，才能被选为新的主DN。由于复制延迟过高，备DN的LSN严重落后，不满足接管条件，因此拒绝接管请求。
- **OB-055** → **OB-044**: 所有可用的备DN均因同步落后而拒绝接管，导致CM发起的选主流程无法选出新的主DN，选主流程启动后卡住，无法完成。
- **OB-044** → **OB-045**: 选主流程长时间无法完成，集群内没有节点能成功晋升为主DN，整个DN组进入无主状态。
- **OB-045** → **OB-041**: 在分布式架构中，CN（Coordinator Node）依赖DN（Data Node）处理数据。当DN组处于无主状态时，CN无法将读写请求路由到有效的DN，导致所有涉及该DN组数据的业务请求失败，集群整体服务不可用。

## 误导假设

### 假设 1: A3-RC-01 — 网络抖动致选主超时

- 支持该假设的 OB: OB-044, OB-045
- 排除证据: 通过`cm_ctl query`和`ping`命令检查CM节点与各DN节点间的网络连通性，发现网络RTT（Round-Trip Time）稳定在1ms以内，无丢包。同时检查CM日志`/var/log/cm/cm_agent-xxx.log`，未发现`heartbeat timeout`或网络连接中断的报错。选主流程日志显示CM与各DN通信正常，但收到了备DN明确的`reject takeover`响应，而非超时无响应，因此排除网络问题。

## 诊断过程

### 告警触发 [T+0m]

监控平台触发集群状态告警，显示业务大量报错“无法连接到数据库”。通过管理界面查看，发现集群状态为“Degraded”（降级），其中一个DN组（Group 1）状态为“Unavailable”。应用日志显示所有涉及某业务表的SQL均超时失败。

**观察到的现象**: OB-041

### 排查过程 [T+5m]

DBA立即登录运维平台，使用cm_ctl检查集群状态。发现DN Group 1的主DN（dn1_primary）进程消失，其两个备DN（dn1_standby1, dn1_standby2）进程运行正常但角色仍为“Standby”，集群正在尝试选主但未成功。初步怀疑是网络问题导致选主超时。

**观察到的现象**: OB-044, OB-045

**执行的命令**:

```sql
cm_ctl query -Cvid
```

```sql
gs_ctl query -D /gaussdb/data/dn1
```

```sql
ps -ef | grep gaussdb | grep dn1
```

**关键发现**: cm_ctl显示DN Group 1状态为“Normal”的节点数为2（两个备DN），但“Primary”节点数为0。选主状态为“Electing”。备DN进程存在，但未提升为主。

**考虑的假设**: A3-RC-01

### 排查过程 [T+15m]

为了验证网络抖动假设，DBA检查了CM与各DN节点间的网络状况，并详细查看了CM和备DN的日志。日志显示备DN明确拒绝了CM的接管请求，原因是同步差距过大。这指向了复制延迟问题，而非网络通信超时。随后，DBA检查故障前该DN组的复制状态。

**观察到的现象**: OB-055, OB-034

**执行的命令**:

```sql
ping -c 10 dn1_standby1
```

```sql
cat /var/log/cm/cm_agent-*.log | grep -A5 -B5 'takeover'
```

```sql
gsql -p 25308 -d postgres -c "select * from pg_stat_get_wal_senders();"
```

```sql
gsql -p 25408 -d postgres -c "select * from pg_stat_get_wal_receiver();"
```

**关键发现**: 网络测试正常。CM日志显示来自备DN的响应消息：`reject takeover request for LSN gap 0/2A345678 exceeds threshold 0/1000000`。通过历史监控数据回溯，发现故障前主备DN间的`replay_lag`指标在数小时内从几MB持续增长到了超过40MB。

**考虑的假设**: A3-RC-01, A3-RC-02
**排除的假设**: A3-RC-01

### 根因确认 [T+25m]

DBA深入分析导致高延迟的原因。检查备DN的I/O和CPU历史负载，发现备DN所在主机的磁盘`await`指标在故障前一直处于高位。同时，业务方确认在故障前几小时执行了一个批量历史数据更新作业，产生了大量WAL日志。备DN的I/O性能成为瓶颈，无法及时回放WAL，导致LSN差距不断拉大，最终超过了`candidate_standby_threshold`（默认为1MB）的阈值。当主DN因未知原因（如OOM）崩溃后，两个备DN均因同步落后超标而拒绝接管，导致集群无主。

**确认根因**: A3-RC-02
**证据**: 1. CM日志中备DN拒绝接管的明确报错，指出LSN差距（0x2A345678 ≈ 708MB）远超阈值（0x1000000 = 16MB）。2. 监控系统历史图表显示，在故障窗口期内，主备复制延迟（`sent_lsn` - `replay_lsn`）从低水平持续线性增长至数百MB。3. 备DN主机磁盘性能监控显示同期磁盘利用率持续100%，`await`时间超过500ms。

### 修复措施

1. **紧急恢复**：由于备DN数据较旧，无法自动接管。手动选择延迟相对较小的备DN（dn1_standby1），在其数据目录下执行`gs_ctl failover -D /gaussdb/data/dn1`强制提升为主DN。提升后，旧主DN（dn1_primary）以备库身份重建。2. **根本解决**：a. 优化备DN主机的存储配置，更换为更高性能的SSD盘。b. 评估并调整`candidate_standby_threshold`参数至一个更合理的值（需平衡恢复速度和数据丢失风险）。c. 对产生大量WAL的批量作业进行拆分，并安排在业务低峰期执行。d. 加强复制延迟监控告警，设置阈值早于选主阈值告警。

**修复操作**:

- 手动执行gs_ctl failover强制提升备DN
- 升级备DN主机存储硬件
- 优化批量作业执行策略
- 调整复制延迟监控告警阈值
