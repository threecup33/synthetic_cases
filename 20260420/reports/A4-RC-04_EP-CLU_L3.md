# CN节点错误内存配置引发集群级联故障

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `A4-RC-04_EP-CLU_L3` |
| 生成模式 | direct |
| 根因 | A4-RC-04 — CN配置参数错误 |
| 表象入口 | OB-041 — 集群进入不可用状态 |
| 入口组 | EP-CLU |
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
  - `max_connections` = `5000`
  - `shared_buffers` = `32GB`
  - `work_mem` = `64MB`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| A4-RC-04 | RC | CN配置参数错误 | root_cause |
| OB-004 | OB | 查询响应时间异常升高 | intermediate |
| OB-039 | OB | 多个DN心跳连续超时 | intermediate |
| OB-040 | OB | CM检测到DN下线 | intermediate |
| OB-043 | OB | 集群进入降级运行状态 | intermediate |
| OB-041 | OB | 集群进入不可用状态 | surface |

### 因果边

- **A4-RC-04** → **OB-004**: CN节点上错误的 `max_connections` 和 `shared_buffers` 配置导致其内存严重不足，处理查询时频繁触发swap，使得所有查询的响应时间都异常升高。
- **OB-004** → **OB-039**: CN节点因自身性能严重下降，无法在规定的心跳超时时间（`heartbeat_timeout`）内完成与多个DN的心跳检测和数据交互，导致多个DN的心跳连续超时。
- **OB-039** → **OB-040**: 集群管理器（CM）连续检测到多个DN的心跳超时，根据集群仲裁规则，判定这些DN已下线，并更新集群状态。
- **OB-040** → **OB-043**: 由于多个DN被CM判定下线，集群可用数据副本数低于高可用要求，集群自动进入降级运行状态，仅提供有限服务。
- **OB-043** → **OB-041**: 在降级状态下，剩余的在线DN无法满足业务对数据一致性和完整性的要求，CM最终判定集群整体不可用，拒绝所有新的读写请求，集群进入不可用状态。

## 误导假设

### 假设 1: A4-RC-01 — CN进程OOM崩溃

- 支持该假设的 OB: OB-004, OB-019, OB-020
- 排除证据: 通过 `top` 命令和 `gs_ctl query -D $GAUSSDATA` 检查，CN进程（gaussdb）的PID仍然存在，且内存使用率（RSS）虽高但稳定，并未被OOM Killer杀死。`/var/log/messages` 中也未找到OOM Killer相关的日志。系统swap使用率虽高，但进程状态为 `S`（睡眠）而非终止，排除了OOM崩溃的假设。

## 诊断过程

### 告警触发 [T+0m]

监控平台触发“集群状态异常”告警。DBA通过CM管理界面查看，发现集群状态显示为“不可用（Unavailable）”，所有业务连接均失败。

**观察到的现象**: OB-041

### 排查过程 [T+5m]

DBA首先登录CM主节点，使用 `cm_ctl query -Cv` 查看集群详细状态。发现集群处于“Degraded”降级状态，且进一步检查显示状态已演变为“Unavailable”。查询显示有2个DN被标记为“Down”。同时，尝试通过gsql连接CN节点，连接极其缓慢，简单查询超时。

**观察到的现象**: OB-043, OB-040, OB-004

**执行的命令**:

```sql
cm_ctl query -Cv
```

```sql
gsql -h cn1 -p 5432 -d postgres -c 'select 1;'
```

**关键发现**: 集群状态为Degraded/Unavailable。DN_6002和DN_6003状态为Down。CN节点响应极慢。

**考虑的假设**: A4-RC-01, A2-RC-02
**排除的假设**: A2-RC-02 (通过SSH登录两个Down的DN节点，发现磁盘空间和I/O正常，gaussdb进程在运行，初步排除本地磁盘故障)

### 排查过程 [T+15m]

聚焦于CN节点为何响应慢。登录问题CN节点，检查系统资源。发现CPU idle很高，但load average超过CPU核数，swap使用率持续在80%以上。怀疑CN进程OOM。检查进程和日志。

**观察到的现象**: OB-017, OB-020

**执行的命令**:

```sql
top -b -n 1
```

```sql
free -h
```

```sql
grep -i 'killed process' /var/log/messages
```

```sql
gs_ctl query -D /gaussdb/data/dn1
```

**关键发现**: CN节点load average为12（8核CPU）。Swap使用率85%。GaussDB进程PID存在，状态为S。系统日志无OOM记录。进程RSS内存约28GB。

**考虑的假设**: A4-RC-01
**排除的假设**: A4-RC-01 (进程未崩溃，无OOM日志，排除OOM Killer触发)

### 排查过程 [T+25m]

既然CN进程存活但性能极差，且swap高，怀疑是内存配置问题。检查CN节点的GaussDB配置参数。同时，查看CM日志，分析DN被判定Down的直接原因。

**观察到的现象**: OB-039

**执行的命令**:

```sql
gsql -p 5432 -d postgres -c 'show max_connections; show shared_buffers; show work_mem;'
```

```sql
cat /gaussdb/app/log/cm/cm_agent/run.log | grep -A 5 -B 5 'DN_6002' | tail -50
```

**关键发现**: CN节点 `max_connections=5000`, `shared_buffers=32GB`。该CN物理内存总容量为64GB。CM日志显示，DN_6002和DN_6003连续10次心跳超时（`heartbeat_timeout=15s`），由CN节点发起的心跳检测失败。

**考虑的假设**: A4-RC-04, C2-RC-01

### 根因确认 [T+35m]

将线索串联。CN节点配置了过高的 `shared_buffers` (32GB) 和 `max_connections` (5000)，在64GB总内存的机器上，仅 `shared_buffers` 就占用了过半物理内存，严重挤占了操作系统缓存和进程工作内存。当并发连接增多时，可用内存迅速耗尽，触发大量swap。这导致CN节点自身处理任何操作（包括心跳检测）都极其缓慢，无法在15秒内完成与DN的心跳交互，从而被CM判定为多个DN失联。DN下线触发了集群降级，并最终因副本不足导致集群不可用。

**确认根因**: A4-RC-04
**证据**: 1. CN节点配置参数 `shared_buffers=32GB` 与 `max_connections=5000` 在64GB内存的机器上极不合理。2. 系统监控显示高swap使用率与高load average，符合内存不足特征。3. CM日志明确显示心跳超时源于CN侧响应缓慢，而非DN侧故障。4. 排除DN本地故障和CN进程OOM。

### 修复措施

1. 紧急操作：通过CM手动将集群状态强制设为“可用”，并重启CN节点（使用 `cm_ctl restart -n cn1`）。在CN节点单用户模式（`gsql -p 5432 -d postgres --single`）下，将 `shared_buffers` 调整为8GB，`max_connections` 调整为1000。2. 重启后，CN节点swap使用率降至正常，load average下降。CM自动重新恢复之前下线的DN，集群状态恢复正常。3. 后续优化：制定配置规范，`shared_buffers` 通常不超过物理内存的1/4，并综合考虑 `work_mem` 和连接数对总内存的消耗。

**修复操作**:

- cm_ctl set --param --agent --node=cn1 --key=cluster_status --value=available
- cm_ctl restart -n cn1
- 在单用户模式下修改 postgresql.conf: shared_buffers='8GB', max_connections=1000
- 重启CN节点使配置生效
