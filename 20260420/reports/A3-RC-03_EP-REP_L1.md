# CM仲裁模式配置错误导致主备集群选主失败与复制延迟

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `A3-RC-03_EP-REP_L1` |
| 生成模式 | direct |
| 根因 | A3-RC-03 — CM配置错误致选主失败 |
| 表象入口 | OB-034 — 主备复制延迟持续升高 |
| 入口组 | EP-REP |
| 复杂度等级 | L2 (score=3) |
| 链路深度 | 2 |
| 涉及 OB 数 | 2 |
| 误导假设数 | 0 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 主备
- 节点数: 2
- 数据库版本: openGauss 5.0.0
- 关键配置:
  - `max_connections` = `1000`
  - `shared_buffers` = `32GB`
  - `synchronous_commit` = `on`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| A3-RC-03 | RC | CM配置错误致选主失败 | root_cause |
| OB-044 | OB | 选主流程启动未完成 | intermediate |
| OB-034 | OB | 主备复制延迟持续升高 | surface |

### 因果边

- **A3-RC-03** → **OB-044**: CM（Cluster Manager）的配置文件中，`arbitration_mode` 被错误地设置为 `quorum`，但集群实际部署为两节点主备。当主DN因网络抖动短暂失联时，CM根据此配置启动选主流程，但因无法满足仲裁多数派（2/3）的条件，导致选主流程反复启动却无法完成，集群长时间处于无主状态。
- **OB-044** → **OB-034**: 由于选主流程无法完成，集群长时间没有可用的主DN。备DN因无法连接到有效的主DN，WAL sender进程无法建立连接，导致备库的replay_lsn停滞不前。监控系统持续检测到sent_lsn与replay_lsn的差值不断增大，表现为主备复制延迟持续升高。

## 诊断过程

### 告警触发 [T+0m]

监控平台触发告警，显示主备集群的复制延迟持续升高，延迟值从几秒迅速增长到数十分钟，且没有收敛迹象。告警来源为对 `pg_stat_replication` 视图的监控脚本。

**观察到的现象**: OB-034

### 排查过程 [T+5m]

DBA首先通过gsql连接到备库，检查复制状态。发现备库的WAL接收和回放进程存在，但回放位置长时间未更新。尝试连接主库失败，提示连接被拒绝。通过SSH登录到主库物理节点，发现数据库进程存在但无法提供服务。

**观察到的现象**: OB-034, OB-042, OB-041

**执行的命令**:

```sql
gsql -d postgres -p 26000 -c "SELECT pid, application_name, client_addr, state, sent_lsn, write_lsn, flush_lsn, replay_lsn FROM pg_stat_replication;"
```

```sql
gsql -h <primary_ip> -d postgres -p 26000 -c "SELECT 1;"
```

```sql
ps aux | grep gaussdb
```

```sql
cm_ctl query -Cvid
```

**关键发现**: 1. 备库 `pg_stat_replication` 视图显示 `state` 为 `'catchup'`，但 `sent_lsn` 和 `replay_lsn` 差值巨大且 `replay_lsn` 不变。2. 无法连接到主库的26000端口。3. 主节点gaussdb进程存在。4. `cm_ctl query` 显示集群状态为 `Unavailable`，主DN角色显示为 `Unknown`。

**考虑的假设**: A3-RC-01, A3-RC-02, A3-RC-03
**排除的假设**: A3-RC-01: 检查主备节点间网络（ping, traceroute）和防火墙规则，未发现持续的网络抖动或中断。, A3-RC-02: 检查备库日志，未发现因同步落后而被拒绝接管的日志。且在故障前，复制延迟一直正常。

### 根因确认 [T+20m]

DBA检查CM的日志和配置文件。CM日志显示选主流程被反复触发，但每次都因“仲裁节点不足”而失败。对比检查CM的配置文件，发现关键配置错误。

**确认根因**: A3-RC-03
**证据**: 执行命令 `cat /gaussdb/app/cm/cm_server/cm_config.ini | grep arbitration`，发现配置项 `arbitration_mode = quorum`。在只有两个DN节点的主备架构中，`quorum`模式需要至少3个节点才能形成多数派（2/3）。此配置错误导致当主DN异常时，CM无法完成仲裁，选主流程（OB-044）始终无法完成，进而导致集群无主，复制中断（OB-034）。

### 修复措施

修正CM配置，重启CM服务，手动触发选主恢复集群。

**修复操作**:

- 1. 备份原CM配置文件。
- 2. 将 `/gaussdb/app/cm/cm_server/cm_config.ini` 中的 `arbitration_mode` 参数修改为 `paxos`（适用于两节点+仲裁节点模式，本环境未部署仲裁节点，但paxos模式在两节点场景下有降级处理逻辑）。更合适的做法是部署一个轻量级仲裁节点，但本次紧急恢复先修改为paxos。
- 3. 执行 `cm_ctl stop` 停止CM服务。
- 4. 执行 `cm_ctl start` 启动CM服务。
- 5. 观察CM日志，确认选主流程成功，主DN被正确选出。
- 6. 验证主备复制连接和延迟恢复正常。
