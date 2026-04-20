# 主DN异常宕机后集群无主，因备库同步落后拒绝接管

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `A3-RC-02_EP-REP_L1` |
| 生成模式 | direct |
| 根因 | A3-RC-02 — 备DN同步落后超阈值致接管被拒 |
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
- 数据库版本: GaussDB 6.0
- 关键配置:
  - `synchronous_commit` = `on`
  - `synchronous_standby_names` = `*`
  - `recovery_min_apply_delay` = `0`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| A3-RC-02 | RC | 备DN同步落后超阈值致接管被拒 | root_cause |
| OB-055 | OB | 备DN拒绝接管 | intermediate |
| OB-034 | OB | 主备复制延迟持续升高 | surface |

### 因果边

- **A3-RC-02** → **OB-055**: 当主DN因硬件故障宕机后，CM（Cluster Manager）触发自动选主流程。备DN在启动前会检查自身与旧主DN的同步状态（replay_lsn与sent_lsn的差距），若落后超过配置的阈值（如`synchronous_standby_names`或`recovery_min_apply_delay`相关的内部阈值），备DN会认为自身数据不完整，拒绝提升为主DN，以防止数据丢失。
- **OB-055** → **OB-034**: 备DN拒绝接管后，集群进入无主状态，CM会持续尝试选主但失败。在此期间，原主备复制链路中断，WAL发送进程停止，但告警系统仍会基于历史监控数据或持续探测发现备库的replay_lsn不再增长，与最后已知的主库sent_lsn差距持续存在且无法缩小，从而触发‘主备复制延迟持续升高’的告警。

## 诊断过程

### 告警触发 [T+0m]

监控平台连续触发告警：1. 主备复制延迟持续升高（OB-034）。2. 随后收到集群状态异常告警，提示集群服务不可用。

**观察到的现象**: OB-034

### 排查过程 [T+5m]

DBA登录CM管理节点，使用cm_ctl查询集群状态，发现主DN状态为Down，备DN状态为Standby但未提升为Primary，集群处于‘Degraded’状态。尝试手动执行switchover失败。

**观察到的现象**: OB-043, OB-055

**执行的命令**:

```sql
cm_ctl query -Cvid
```

```sql
cm_ctl switchover -n <备节点名> -D <备DN数据目录>
```

**关键发现**: 命令`cm_ctl query -Cvid`输出显示集群状态为‘Degraded’，原主DN状态为‘Unknown’，备DN状态为‘Standby’。手动switchover命令返回错误信息："Candidate standby is not the most synchronized."

**考虑的假设**: A3-RC-01, A3-RC-02, A1-RC-03
**排除的假设**: A3-RC-01 (网络抖动致选主超时)：检查CM及DN节点间网络连通性（ping, ssh）均正常，且CM日志未显示选主过程因网络超时中断。, A1-RC-03 (存储介质硬件故障)：检查原主DN服务器日志，发现是突然掉电重启，非存储坏块导致，且故障前复制正常。

### 根因确认 [T+20m]

进一步分析备DN日志，并查询故障时刻的同步位点信息，确认备库因同步落后过多而拒绝接管。

**确认根因**: A3-RC-02
**证据**: 1. 查看备DN的pg_log日志，发现包含关键条目："LOG:  rejecting promotion request because standby's latest replayed LSN %X/%X is behind the required LSN %X/%X."。2. 通过gsql连接备库（此时只读可能仍可用），查询`select pg_last_xlog_replay_location()`并与故障时刻从监控历史数据中提取的主库最后发送位点对比，差距超过1GB。3. 调查发现，故障前约30分钟，主库有一个批量数据导入作业，产生了大量WAL日志，导致备库回放暂时落后。主库恰在此时意外宕机，备库未能追平延迟。

### 修复措施

由于备库数据落后且旧主无法恢复，选择从备份恢复并重建备库。同时优化大事务监控。

**修复操作**:

- 1. 使用最近的物理备份（gs_basebackup生成）和归档WAL日志，在新主机上恢复出一个新的主DN。
- 2. 修改CM配置，将新节点加入集群并设置为主DN。
- 3. 基于新的主DN，使用gs_basebackup搭建新的备DN。
- 4. 在业务侧制定规范，将大批量操作拆分为小批次，并加强复制延迟的实时监控与告警。
