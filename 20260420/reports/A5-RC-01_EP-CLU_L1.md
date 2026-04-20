# 容灾网络中断导致主备数据同步停滞，最终触发集群不可用

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `A5-RC-01_EP-CLU_L1` |
| 生成模式 | direct |
| 根因 | A5-RC-01 — 容灾网络中断致数据未同步 |
| 表象入口 | OB-041 — 集群进入不可用状态 |
| 入口组 | EP-CLU |
| 复杂度等级 | L2 (score=3) |
| 链路深度 | 2 |
| 涉及 OB 数 | 2 |
| 误导假设数 | 0 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 主备
- 节点数: 2
- 数据库版本: GaussDB 6.0
- 关键配置:
  - `synchronous_standby_names` = `ANY 1(dn_standby1)`
  - `recovery_max_retry_time` = `120s`
  - `wal_sender_timeout` = `60s`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| A5-RC-01 | RC | 容灾网络中断致数据未同步 | root_cause |
| OB-034 | OB | 主备复制延迟持续升高 | intermediate |
| OB-041 | OB | 集群进入不可用状态 | surface |

### 因果边

- **A5-RC-01** → **OB-034**: 容灾网络中断导致主集群与备集群之间的WAL日志传输完全停止，备集群无法接收到新的数据变更，主备复制延迟（replay_lsn与sent_lsn的差值）开始持续累积并升高。
- **OB-034** → **OB-041**: 当主备复制延迟超过集群配置的最大容忍阈值（如`recovery_max_retry_time`或CM的仲裁超时时间）后，集群管理器（CM）判定备集群已无法作为有效副本，导致多数派DN（主集群DN）因无法满足法定副本数而进入不可用状态，整个集群服务中断。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发集群状态变更告警，显示生产集群状态为“不可用”。业务应用反馈所有数据库连接均失败。

**观察到的现象**: OB-041

### 排查过程 [T+5m]

登录集群管理节点，使用cm_ctl检查集群状态，发现主DN状态为“Primary”，但备DN状态为“Unknown”，集群仲裁状态异常。

**观察到的现象**: OB-035, OB-041

**执行的命令**:

```sql
cm_ctl query -Cv
```

```sql
cm_ctl check
```

**关键发现**: cm_ctl query显示集群状态为“Unavailable”。主DN日志显示大量“WAL sender to standby timed out”警告。备DN进程存在但无法连接主DN。

**考虑的假设**: A5-RC-03, A5-RC-01, A2-RC-03
**排除的假设**: A5-RC-03（备集群数据未追齐主集群）：检查备DN的pg_stat_replication视图（通过历史监控快照）发现，在故障发生前，sent_lsn与replay_lsn差值极小，同步状态健康，排除历史积压。, A2-RC-03（少数派DN网络中断）：当前是主备双节点架构，备DN故障等同于多数派故障，与‘少数派’场景不符。且故障表现为同步中断而非节点失联。

### 根因确认 [T+15m]

深入排查网络层和复制状态。在主DN上查询历史复制状态，并检查操作系统网络连接和路由。

**执行的命令**:

```sql
gsql -d postgres -c "SELECT pid, application_name, client_addr, state, sent_lsn, write_lsn, replay_lsn, sync_state, sync_priority FROM pg_stat_replication;"
```

```sql
ping -c 5 <standby_ip>
```

```sql
traceroute <standby_ip>
```

```sql
netstat -anp | grep :<port> | grep ESTABLISHED
```

**确认根因**: A5-RC-01
**证据**: 1. `pg_stat_replication`查询结果为空，确认WAL sender进程已断开。2. 从主节点ping备节点IP完全不通，traceroute在到达核心交换机后中断。3. 与网络团队确认，在告警时间点，连接主备数据中心的光纤线路因施工被意外切断，导致容灾网络完全中断。这直接导致主备复制停止，延迟(OB-034)无限增长直至触发集群保护机制，使集群不可用(OB-041)。

### 修复措施

优先恢复业务，然后修复网络。

**修复操作**:

- 1. 鉴于容灾网络短期内无法恢复，执行紧急预案：通过cm_ctl手动将集群模式修改为单节点模式（`cm_ctl set --param --server -k cluster_mode -v single_node`），并重启CM服务，使主DN恢复服务。
- 2. 协调网络团队紧急抢通光纤线路。
- 3. 网络恢复后，使用gs_basebackup从主DN重建备DN，重新建立主备同步关系。
- 4. 将集群模式改回主备模式，并验证数据同步状态。
