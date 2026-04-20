# 权限不足的运维账号执行主备切换导致集群不可用

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `E3-RC-05_EP-CLU_L3` |
| 生成模式 | direct |
| 根因 | E3-RC-05 — 运维账号权限不足 |
| 表象入口 | OB-041 — 集群进入不可用状态 |
| 入口组 | EP-CLU |
| 复杂度等级 | L2 (score=7) |
| 链路深度 | 4 |
| 涉及 OB 数 | 5 |
| 误导假设数 | 1 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 主备
- 节点数: 2
- 数据库版本: openGauss 5.0.0
- 关键配置:
  - `password_encryption_type` = `sha256`
  - `enable_access_server` = `on`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| E3-RC-05 | RC | 运维账号权限不足 | root_cause |
| OB-055 | OB | 备DN拒绝接管 | intermediate |
| OB-044 | OB | 选主流程启动未完成 | intermediate |
| OB-040 | OB | CM检测到DN下线 | intermediate |
| OB-056 | OB | 单DN进程异常退出 | intermediate |
| OB-041 | OB | 集群进入不可用状态 | surface |

### 因果边

- **E3-RC-05** → **OB-055**: 运维人员使用权限不足的账号执行主备切换命令（gs_ctl switchover），备DN在尝试提升为主DN时，需要以数据库超级用户（omm）身份执行关键的系统调用和文件操作（如写入新的控制文件、修改WAL日志状态）。权限不足导致这些操作失败，备DN无法完成提升流程，从而拒绝接管。
- **OB-055** → **OB-044**: 备DN拒绝接管后，集群管理器（CM）检测到原主DN已停止，但备DN无法成为新的主DN，导致集群没有有效的主节点。CM会尝试重新启动选主流程，但由于权限问题持续存在，任何备DN都无法成功提升，导致选主流程反复启动但始终无法完成。
- **OB-044** → **OB-040**: 选主流程长时间未完成，导致集群状态不稳定。CM持续监控各DN节点的心跳和状态。由于原主DN进程已退出，且没有新的主DN产生，CM会持续检测到原主DN处于下线状态，并记录为DN下线事件。
- **OB-040** → **OB-041**: 在分布式或主备集群中，当CM检测到关键DN（如多数派DN或唯一主DN）下线，且无法在超时时间内恢复或选出新的主DN时，CM会判定集群无法提供正常的读写服务，从而将集群状态标记为不可用。
- **OB-056** → **OB-040**: 原主DN进程因运维操作（如错误的kill命令或资源限制）而异常退出，CM通过心跳机制检测到该DN进程消失，立即触发DN下线检测。

## 误导假设

### 假设 1: E3-RC-01 — 前置环境条件检查未通过

- 支持该假设的 OB: OB-055, OB-044
- 排除证据: DBA检查了switchover的前置条件：使用`gs_ctl query -D /path/to/data`确认备库处于streaming状态，使用`cm_ctl query -Cvd`确认集群状态正常，网络连通性正常，磁盘空间充足。所有环境条件均满足切换要求，排除了前置条件不满足导致切换失败的可能。真正的失败发生在提升阶段，而非检查阶段。

## 诊断过程

### 告警触发 [T+0m]

监控平台触发集群状态告警，显示生产集群状态为“不可用”。业务应用大量报错，提示数据库连接失败。

**观察到的现象**: OB-041

### 排查过程 [T+5m]

DBA登录运维平台，首先使用cm_ctl检查集群整体状态，发现集群处于无主状态。进一步查询具体DN状态，发现主DN进程不存在，备DN处于“需要修复”状态，且CM不断报告DN下线。

**观察到的现象**: OB-041, OB-040, OB-044, OB-056

**执行的命令**:

```sql
cm_ctl query -Cvd
```

```sql
cm_ctl query -Cvs
```

```sql
gs_ctl query -D /gaussdb/data/dn1
```

```sql
gs_ctl query -D /gaussdb/data/dn2
```

```sql
ps aux | grep gaussdb
```

```sql
tail -100 /gaussdb/log/cm/cm_agent.log
```

**关键发现**: 1. `cm_ctl query -Cvd` 显示集群状态为“Unavailable”。2. `cm_ctl query -Cvs` 显示节点1（原主）状态为“Down”，节点2（备）状态为“Need repair”。3. 进程检查发现只有备DN进程在运行。4. CM Agent日志显示频繁出现“DN instance(xxx) is down”和“Switchover failed”信息。

**考虑的假设**: E3-RC-01, E3-RC-05
**排除的假设**: E3-RC-01 (证据见red_herrings部分)

### 根因确认 [T+25m]

聚焦于备DN为何拒绝接管（Need repair）。检查备DN的数据库日志（pg_log），发现关键错误信息，表明提升过程因权限问题失败。同时，与运维人员核实，其执行切换时使用的并非默认的omm用户。

**确认根因**: E3-RC-05
**证据**: 在备DN的postgresql-2024-xx-xx_xxxxxx.log中发现以下错误序列：`LOG:  received promote request` `FATAL:  could not open file "pg_control" for writing: Permission denied` `LOG:  database system is shut down`。这表明备DN在响应提升请求时，因对数据目录下的pg_control文件没有写权限而失败。经确认，运维人员使用了一个具有sudo权限但非omm的账号执行了`gs_ctl switchover -D /gaussdb/data/dn2`命令，该账号对数据库数据目录的文件所有权和权限不足。

### 修复措施

使用正确的超级用户权限恢复集群，并规范运维操作流程。

**修复操作**:

- 1. 以omm用户身份，直接在被标记为Need repair的备DN数据目录上执行强制提升：`gs_ctl build -D /gaussdb/data/dn2 -b full`（注：此操作会基于当前备库数据重建一个新主库，原主库数据可能丢失，因原主已停止且问题由权限导致，无数据分歧风险，故可用）。
- 2. 启动新主DN后，使用cm_ctl手动修改CM中集群节点状态，使其识别新主。
- 3. 验证集群状态恢复为Normal，业务连接恢复。
- 4. 制定运维规范：所有涉及集群状态变更的操作（如switchover、failover）必须使用数据库安装用户（如omm）或在严格控制的sudo环境下执行，并在操作前明确验证执行账号对相关路径的权限。
