# CM仲裁节点配置错误导致集群无主及复制延迟告警

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `A3-RC-03_EP-REP_L3` |
| 生成模式 | direct |
| 根因 | A3-RC-03 — CM配置错误致选主失败 |
| 表象入口 | OB-034 — 主备复制延迟持续升高 |
| 入口组 | EP-REP |
| 复杂度等级 | L2 (score=7) |
| 链路深度 | 4 |
| 涉及 OB 数 | 5 |
| 误导假设数 | 1 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 分布式
- 节点数: 5
- 数据库版本: GaussDB 6.0
- 关键配置:
  - `enable_dcf` = `on`
  - `cms_enable_arbitration` = `on`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| A3-RC-03 | RC | CM配置错误致选主失败 | root_cause |
| OB-044 | OB | 选主流程启动未完成 | intermediate |
| OB-045 | OB | 集群进入无主状态 | intermediate |
| OB-041 | OB | 集群进入不可用状态 | intermediate |
| OB-042 | OB | 客户端连接全部被拒绝 | intermediate |
| OB-034 | OB | 主备复制延迟持续升高 | surface |

### 因果边

- **A3-RC-03** → **OB-044**: CM（Cluster Manager）配置文件中关于仲裁节点（arbiter）的IP地址配置错误，导致CM无法正确识别仲裁节点，从而无法完成选主流程所需的多数派判定。
- **OB-044** → **OB-045**: 由于选主流程因配置错误而无法完成，集群中没有任何一个DN节点能够成功晋升为主节点，导致整个集群进入无主状态。
- **OB-045** → **OB-041**: 在无主状态下，所有DN节点都处于非主（Standby）或异常状态，无法处理任何读写请求，导致集群整体不可用。
- **OB-041** → **OB-042**: 集群不可用状态导致CN（Coordinator Node）无法连接到可用的主DN，因此CN会拒绝所有新的客户端连接请求。
- **OB-042** → **OB-034**: 虽然主备复制链路在物理上可能仍然存在，但由于集群无主，备库的WAL接收进程（walreceiver）无法从有效的主库获取新的WAL日志，导致备库的replay_lsn停滞不前，监控系统检测到复制延迟持续升高并触发告警。

## 误导假设

### 假设 1: A3-RC-01 — 网络抖动致选主超时

- 支持该假设的 OB: OB-044, OB-045
- 排除证据: DBA使用 `ping` 和 `cm_ctl query -Cv` 检查了集群内所有节点（包括CM节点和DN节点）之间的网络连通性和延迟，发现网络稳定，无丢包和高延迟现象。同时，检查 `/var/log/cm/cm_agent.log` 和 `/var/log/cm/cm_server.log` 日志，未发现网络超时或连接重置的错误信息，排除了网络问题导致选主超时的可能性。

## 诊断过程

### 告警触发 [T+0m]

监控平台触发告警，显示生产集群的备DN节点复制延迟持续升高，已超过阈值。同时，应用团队反馈部分业务查询超时。

**观察到的现象**: OB-034

### 排查过程 [T+5m]

DBA首先登录到告警的备DN节点，使用gsql连接本地实例，查询复制状态。发现 `sent_lsn` 和 `replay_lsn` 差距巨大且不再变化。尝试连接主DN失败。随即使用cm_ctl检查集群状态。

**观察到的现象**: OB-045, OB-041

**执行的命令**:

```sql
gsql -d postgres -p 26000 -c "select * from pg_stat_get_wal_senders();"
```

```sql
gsql -d postgres -p 26000 -c "select * from pg_stat_get_wal_receiver();"
```

```sql
cm_ctl query -Cvid
```

**关键发现**: 1. 备库WAL接收进程状态为 `streaming`，但 `receiver_replay_location` 长时间未更新。2. `cm_ctl query` 显示集群状态为 `Unavailable`，所有DN的 `instance_role` 均为 `Unknown` 或 `Standby`，没有 `Primary`。这表明集群处于无主状态。

**考虑的假设**: A3-RC-01, A3-RC-03
**排除的假设**: A3-RC-01 (排查过程见red_herrings)

### 根因确认 [T+25m]

排除了网络问题后，DBA开始检查CM的配置和日志。重点检查了与仲裁和选主相关的配置项。

**确认根因**: A3-RC-03
**证据**: DBA检查了CM主节点的配置文件 `/cluster/config/cm_server.ini`，发现 `arbitration_member` 配置项中指定的仲裁节点IP地址为 `192.168.10.100`。然而，通过 `ip addr` 命令核实，实际的仲裁节点IP是 `192.168.10.101`。CM日志 `/var/log/cm/cm_server.log` 中反复出现错误：`[FATAL] connect to arbitration member(192.168.10.100:xxxx) failed`。这个配置错误导致CM无法与仲裁节点建立连接，从而在触发选主时无法达成多数派共识，选主流程始终无法完成。

### 修复措施

修正CM配置并重启CM服务以恢复集群。

**修复操作**:

- 1. 登录CM主节点，备份原配置文件。
- 2. 编辑 `/cluster/config/cm_server.ini`，将 `arbitration_member` 的IP地址更正为 `192.168.10.101`。
- 3. 使用 `cm_ctl stop` 停止CM集群。
- 4. 使用 `cm_ctl start` 启动CM集群。
- 5. 使用 `cm_ctl query -Cvid` 确认集群状态恢复为 `Normal`，并出现了 `Primary` DN。
- 6. 验证业务连接和复制延迟告警是否消除。
