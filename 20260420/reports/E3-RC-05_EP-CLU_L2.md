# 运维账号权限不足导致主备切换失败引发集群不可用

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `E3-RC-05_EP-CLU_L2` |
| 生成模式 | direct |
| 根因 | E3-RC-05 — 运维账号权限不足 |
| 表象入口 | OB-041 — 集群进入不可用状态 |
| 入口组 | EP-CLU |
| 复杂度等级 | L1 (score=4) |
| 链路深度 | 3 |
| 涉及 OB 数 | 3 |
| 误导假设数 | 0 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 主备
- 节点数: 2
- 数据库版本: openGauss 5.0.0
- 关键配置:
  - `synchronous_standby_names` = `*`
  - `password_encryption_type` = `1`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| E3-RC-05 | RC | 运维账号权限不足 | root_cause |
| OB-055 | OB | 备DN拒绝接管 | intermediate |
| OB-044 | OB | 选主流程启动未完成 | intermediate |
| OB-041 | OB | 集群进入不可用状态 | surface |

### 因果边

- **E3-RC-05** → **OB-055**: 运维人员使用权限不足的账号执行主备切换命令（gs_ctl switchover），该账号在备DN上缺少执行pg_promote()函数或修改关键控制文件（如recovery.conf/promote_signal）的权限，导致备DN无法成功提升为主库，表现为拒绝接管。
- **OB-055** → **OB-044**: 备DN拒绝接管后，集群管理器（CM）检测到原主DN已停止，但备DN无法成为新的主DN，导致集群无法选出有效的主节点。CM的选主流程因无法完成主DN的指定而持续等待或重试，选主流程无法完成。
- **OB-044** → **OB-041**: 由于选主流程无法完成，集群长时间处于无主状态。CN节点无法连接到有效的主DN进行数据读写，客户端连接请求全部失败或超时，整个集群对外表现为不可用状态。

## 诊断过程

### 告警触发 [T+0m]

监控系统发出集群状态告警，显示集群状态为“不可用”。业务应用反馈所有数据库连接均失败。

**观察到的现象**: OB-041

### 排查过程 [T+5m]

DBA登录到集群管理节点，使用cm_ctl工具检查集群状态。发现主DN进程已停止，备DN处于Standby状态但未接管。尝试手动启动原主DN失败。检查CM日志发现选主流程卡住。

**观察到的现象**: OB-055, OB-044

**执行的命令**:

```sql
cm_ctl query -Cvid
```

```sql
gs_ctl query -D /gaussdb/data/dn1
```

```sql
gs_ctl query -D /gaussdb/data/dn2
```

```sql
tail -100 /gaussdb/log/cm/cm_agent.log
```

```sql
tail -100 /gaussdb/log/cm/cm_server.log
```

**关键发现**: 集群状态显示为“Unavailable”。DN1（原主）状态为“Down”，DN2（备）状态为“Standby”。CM日志显示正在尝试选主，但备DN提升失败。

**考虑的假设**: A3-RC-02, A3-RC-03
**排除的假设**: A3-RC-02：检查备DN的pg_log，未发现同步严重落后（replay_lsn接近sent_lsn）的日志，且备库回放进程正常，排除同步落后超阈值。, A3-RC-03：检查cm_agent和cm_server配置文件，参数配置与健康检查阈值均正常，未发现明显配置错误。

### 根因确认 [T+25m]

进一步排查备DN的日志，发现在执行切换命令的时间点，日志中存在权限错误。回顾操作记录，发现此次切换是由一名新入职的运维工程师使用其个人数据库账号（非omm管理用户）执行的。

**确认根因**: E3-RC-05
**证据**: 在备DN的pg_log中，发现如下关键错误日志：`ERROR: permission denied for function pg_promote` 和 `FATAL: could not promote standby: promotion signal file "/gaussdb/data/dn2/promote_signal" could not be created: Permission denied`。确认执行切换命令的数据库账号（如`op_user`）仅具有普通用户权限，不具备执行系统函数和写入数据目录的超级用户权限。

### 修复措施

使用正确的集群管理omm用户执行主备切换命令，并修复集群状态。

**修复操作**:

- 以omm用户身份登录主管理节点。
- 执行 `gs_ctl switchover -D /gaussdb/data/dn2 -m fast` 命令，指定备DN数据目录，强制将其提升为主。
- 使用 `cm_ctl query -Cvid` 确认集群状态恢复为“Normal”，DN2状态变为“Primary”。
- 启动原主DN（DN1）作为新的备库：`gs_ctl start -D /gaussdb/data/dn1 -M standby`。
- 更新运维规范，明确要求涉及集群状态变更的操作必须使用omm管理账号。
