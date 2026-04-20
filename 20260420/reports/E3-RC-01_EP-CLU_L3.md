# 主备切换前置检查缺失致集群无主不可用

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `E3-RC-01_EP-CLU_L3` |
| 生成模式 | direct |
| 根因 | E3-RC-01 — 前置环境条件检查未通过 |
| 表象入口 | OB-041 — 集群进入不可用状态 |
| 入口组 | EP-CLU |
| 复杂度等级 | L2 (score=7) |
| 链路深度 | 4 |
| 涉及 OB 数 | 5 |
| 误导假设数 | 1 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 主备
- 节点数: 3
- 数据库版本: openGauss 5.0.0
- 关键配置:
  - `synchronous_standby_names` = `'ANY 1(node1,node2)'`
  - `recovery_min_apply_delay` = `0`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| E3-RC-01 | RC | 前置环境条件检查未通过 | root_cause |
| OB-056 | OB | 单DN进程异常退出 | intermediate |
| OB-040 | OB | CM检测到DN下线 | intermediate |
| OB-044 | OB | 选主流程启动未完成 | intermediate |
| OB-045 | OB | 集群进入无主状态 | intermediate |
| OB-041 | OB | 集群进入不可用状态 | surface |

### 因果边

- **E3-RC-01** → **OB-056**: 运维人员执行主备切换操作（gs_ctl switchover），但操作脚本未检查目标备库的WAL回放位置是否已追平主库。由于备库回放延迟，不满足切换条件，但脚本强制执行，导致备库在尝试提升为主库时，因数据不一致而进程崩溃。
- **OB-056** → **OB-040**: 备DN进程异常退出后，集群管理器（CM）通过心跳检测发现该DN节点无响应，连续超时后将其标记为下线状态。
- **OB-040** → **OB-044**: CM检测到原主DN和备DN均下线（原主在切换过程中被停止），集群可用节点数不足，触发选主流程。但由于剩余节点均不满足成为主节点的条件（如数据最新），选主流程反复尝试但无法达成共识，导致流程启动后无法完成。
- **OB-044** → **OB-045**: 选主流程长时间无法完成，导致集群在超过配置的超时时间后，进入无主状态，没有任何一个DN节点可以提供读写服务。
- **OB-045** → **OB-041**: 集群处于无主状态，所有数据节点（DN）均无法对外提供服务，客户端连接全部失败，集群整体进入不可用状态。

## 误导假设

### 假设 1: E3-RC-02 — 网络中断致运维操作中断

- 支持该假设的 OB: OB-039, OB-040
- 排除证据: DBA检查了CM日志（`cm_ctl query -Cv`）和操作系统网络状态（`ping`、`netstat`），发现CM节点与DN节点之间的网络连接稳定，无丢包或延迟突增。同时，在DN进程退出前，CM与DN的最后几次心跳交互记录正常，排除了因网络中断导致DN失联进而触发切换失败的可能性。问题发生在切换命令执行之后，与网络中断的时间点不符。

## 诊断过程

### 告警触发 [T+0m]

监控平台触发“集群状态异常”告警。DBA尝试通过gsql连接数据库，返回错误“FATAL: No DN Primary node is available.”。通过cm_ctl工具查询集群状态，显示集群状态为“Unavailable”。

**观察到的现象**: OB-041

### 排查过程 [T+5m]

DBA登录CM主节点，使用cm_ctl详细查询集群状态。发现两个DN节点状态均为“Down”，集群正在尝试选主但未成功。检查DN节点的操作系统进程和日志。

**观察到的现象**: OB-040, OB-044, OB-045, OB-056

**执行的命令**:

```sql
cm_ctl query -Cv
```

```sql
cm_ctl query
```

```sql
ssh db_node_1 'ps aux | grep gaussdb'
```

```sql
ssh db_node_2 'ps aux | grep gaussdb'
```

```sql
tail -100 /gaussdb/data/db_node_2/pg_log/postgresql-*.log
```

**关键发现**: CM显示集群处于“Degraded”且正在“Pending arbitration”。DN节点2的gaussdb进程不存在，其日志最后显示在尝试启动为Primary时出现“PANIC: could not locate a valid checkpoint record”错误后退出。DN节点1的进程已被正常停止。

**考虑的假设**: E3-RC-02, A3-RC-02, E3-RC-01
**排除的假设**: E3-RC-02：通过检查网络连通性和CM日志中的心跳记录，排除网络问题。, A3-RC-02：备库同步落后是结果，需要排查导致落后或检查缺失的原因。

### 根因确认 [T+25m]

DBA回顾故障时间线，发现告警前有运维窗口，曾计划执行主备切换。检查运维操作记录和脚本。发现切换脚本直接调用了`gs_ctl switchover`命令，但脚本中缺少关键的前置检查步骤：未查询备库的回放延迟（`select pg_last_wal_replay_lsn(), pg_current_wal_flush_lsn();`），也未确保`synchronous_standby_names`参数配置正确以保证切换时数据不丢失。在备库回放尚未追平主库时强制切换，导致备库提升失败。

**确认根因**: E3-RC-01
**证据**: 1. 运维操作日志显示执行了`gs_ctl switchover -D /gaussdb/data/db_node_2 -m fast`。2. 备库（db_node_2）的pg_log显示在切换前，其回放的LSN明显落后于主库最后刷盘的LSN。3. 切换脚本源码中，没有包含检查`pg_get_wal_replay_pause_state()`或对比LSN的代码块。

### 修复措施

1. 紧急恢复：由于原主库数据目录完整，在原主节点（db_node_1）上使用`gs_ctl start -D /gaussdb/data/db_node_1 -M primary`强制启动为主库。2. 启动备库进程：在节点2上以备库模式重新启动（`gs_ctl start -D /gaussdb/data/db_node_2 -M standby`）。3. 修改运维脚本：在切换逻辑中增加前置检查，包括验证备库回放状态、同步模式，并添加回放延迟阈值判断。4. 规范流程：要求所有高可用操作必须通过CM工具（`cm_ctl switchover`）执行，该工具内置了更完整的状态检查。

**修复操作**:

- 强制启动原主DN
- 重新启动备DN
- 修订并测试切换脚本，增加LSN比对和状态检查
- 将运维流程改为使用cm_ctl switchover
