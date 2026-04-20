# 运维账号权限不足导致集群切换失败并进入不可用状态

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `E3-RC-05_EP-CLU_L1` |
| 生成模式 | direct |
| 根因 | E3-RC-05 — 运维账号权限不足 |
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
- 数据库版本: openGauss 5.0.0
- 关键配置:
  - `enable_switchover` = `on`
  - `cmserver_ha_connect_timeout` = `2s`
  - `cmserver_ha_heartbeat_timeout` = `6s`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| E3-RC-05 | RC | 运维账号权限不足 | root_cause |
| OB-040 | OB | CM检测到DN下线 | intermediate |
| OB-041 | OB | 集群进入不可用状态 | surface |

### 因果边

- **E3-RC-05** → **OB-040**: 运维人员使用权限不足的账号执行 cm_ctl switchover 命令，该命令需要操作系统 root 权限或数据库安装用户权限才能成功修改集群状态。权限不足导致命令执行失败，但 CM 在尝试切换过程中，错误地标记了主 DN 为异常状态，触发了下线检测。
- **OB-040** → **OB-041**: CM 检测到主 DN 下线后，尝试启动备 DN 接管。但由于之前的 switchover 操作未完成且状态混乱，备 DN 无法成功启动或拒绝接管（OB-055），导致集群中无可用主 DN，整个集群进入不可用状态，所有客户端连接被拒绝。

## 诊断过程

### 告警触发 [T+0m]

监控平台触发集群状态告警，显示数据库集群状态为“不可用”。业务应用报告所有数据库连接失败，错误信息为“could not connect to server: Connection refused”。

**观察到的现象**: OB-041

### 排查过程 [T+5m]

DBA 登录到集群管理节点，首先检查集群管理器（CM）状态。使用 cm_ctl 查询集群状态，发现主 DN 显示为“Down”，备 DN 状态为“Standby”，但集群无主节点，CM 自身状态正常。检查系统日志 /var/log/gaussdb/omm/cm/cm_agent.log，发现大量关于主 DN 心跳超时和尝试启动备 DN 失败的记录。

**观察到的现象**: OB-040, OB-041

**执行的命令**:

```sql
cm_ctl query -Cvid
```

```sql
tail -100 /var/log/gaussdb/omm/cm/cm_agent.log
```

**关键发现**: cm_ctl query 结果显示：`cluster_state : Unavailable`， `db_state` 显示主 DN 节点状态为 `Down`。日志中关键信息：`CMSERVER: switchover failed, check the permission of current user` 以及 `CMSERVER: detected DN 6001 down, start to switchover`。

**考虑的假设**: A1-RC-03, A3-RC-01, E3-RC-05
**排除的假设**: A1-RC-03 (存储硬件故障)：检查主备DN节点的磁盘SMART状态和dmesg日志，未发现硬件错误。, A3-RC-01 (网络抖动致选主超时)：检查网络监控和节点间ping记录，在告警时间点前后网络延迟稳定，无丢包。

### 根因确认 [T+15m]

进一步排查在告警发生前执行的运维操作。查看运维操作记录和CM的详细事务日志（/var/log/gaussdb/omm/cm/cm_server.log），发现在集群不可用告警前2分钟，有运维人员尝试执行主备切换。

**确认根因**: E3-RC-05
**证据**: 1. 在 cm_server.log 中找到明确记录：`[ERROR] execute switchover command failed, current user[test_user] has no sufficient privilege to operate cluster resource.`。
2. 核查执行命令的历史记录：`sudo -u test_user cm_ctl switchover -n 2`，确认使用的是普通业务账号 `test_user`，而非数据库安装用户 `omm` 或 root。
3. 该权限不足的 switchover 命令触发了CM的切换流程，但因权限问题未能完整执行，反而扰乱了DN状态，导致CM误判主DN下线，最终引发集群不可用。

### 修复措施

使用具有足够权限的账号（omm用户）执行集群恢复操作，并规范运维流程。

**修复操作**:

- 1. 以数据库安装用户 `omm` 身份登录管理节点。
- 2. 执行 `cm_ctl set --param --server -k cluster_restart_timeout=300` 临时增加重启超时时间。
- 3. 执行 `cm_ctl restart -n all` 重启整个集群，让CM和DN进程从干净的状态启动。
- 4. 集群恢复后，执行 `cm_ctl query -Cvid` 确认集群状态为 `Normal`，主备关系正常。
- 5. 修订运维手册，明确规定所有涉及集群状态变更的 cm_ctl 命令必须由 `omm` 用户或经 sudo 授权的特定运维账号执行，并增加操作前权限检查步骤。
