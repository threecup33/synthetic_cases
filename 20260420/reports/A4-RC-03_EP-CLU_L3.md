# 分布式GaussDB集群因CN网络隔离导致服务不可用

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `A4-RC-03_EP-CLU_L3` |
| 生成模式 | direct |
| 根因 | A4-RC-03 — CN与DN连接中断 |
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
  - `cmserver_heartbeat_timeout` = `10s`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| A4-RC-03 | RC | CN与DN连接中断 | root_cause |
| OB-039 | OB | 多个DN心跳连续超时 | intermediate |
| OB-040 | OB | CM检测到DN下线 | intermediate |
| OB-043 | OB | 集群进入降级运行状态 | intermediate |
| OB-042 | OB | 客户端连接全部被拒绝 | intermediate |
| OB-041 | OB | 集群进入不可用状态 | surface |

### 因果边

- **A4-RC-03** → **OB-039**: CN节点与所有DN节点的网络连接中断，导致CN无法通过心跳机制探测到DN的存活状态，连续多次心跳探测均失败。
- **OB-039** → **OB-040**: 集群管理器（CM）监控到来自CN的多个DN心跳连续超时，根据集群仲裁规则，判定这些DN节点已失联，并触发DN下线流程。
- **OB-040** → **OB-043**: 由于CM判定多个DN下线，导致集群中可用DN数量低于维持正常服务所需的最小副本数，集群自动进入降级运行状态，仅允许只读查询。
- **OB-043** → **OB-042**: 集群降级后，CN节点上的连接管理器（如gsql连接池）检测到后端DN不可用，因此拒绝所有新的客户端连接请求，包括读写和只读连接。
- **OB-042** → **OB-041**: 客户端连接被全部拒绝，导致所有业务应用无法访问数据库，从外部视角看，集群完全丧失了服务能力，进入不可用状态。

## 误导假设

### 假设 1: A4-RC-01 — CN进程OOM崩溃

- 支持该假设的 OB: OB-041, OB-042
- 排除证据: 通过 `ps aux | grep gaussdb` 和 `top` 命令检查，CN进程（gaussdb）仍然在运行，且其PID与CM记录一致。检查操作系统日志（`/var/log/messages`）未发现OOM Killer杀死gaussdb进程的记录。`gs_ctl query -D $GAUSSDATA` 也显示CN进程状态为‘running’，但提示无法连接到DN。内存使用率监控显示CN节点内存使用平稳，未出现突增或耗尽的情况。

## 诊断过程

### 告警触发 [T+0m]

监控平台触发集群状态告警，显示数据库集群状态为‘不可用’。业务应用大量报错，提示数据库连接失败。

**观察到的现象**: OB-041

### 排查过程 [T+5m]

DBA首先尝试通过gsql连接CN，但连接被立即拒绝。使用cm_ctl工具检查集群整体状态。

**观察到的现象**: OB-043, OB-042

**执行的命令**:

```sql
cm_ctl query -Cv
```

```sql
gsql -h localhost -p 25308 -d postgres -U omm -W '******' -c '\l'
```

**关键发现**: `cm_ctl query -Cv` 输出显示集群状态为‘Degraded’。CN节点状态为‘Normal’，但多个DN节点状态显示为‘Down’。gsql连接失败，报错‘FATAL: The connection to the server has been abnormally terminated’。

**考虑的假设**: A4-RC-01, A4-RC-03
**排除的假设**: A4-RC-01 (通过进程状态和系统日志排除OOM)

### 根因确认 [T+15m]

深入检查CN节点与DN节点的网络连通性以及CM日志，定位问题根源。

**确认根因**: A4-RC-03
**证据**: 1. 在CN节点上执行 `ping` 和 `telnet` 命令测试到所有DN节点IP和数据端口的连通性，全部超时失败。
2. 检查CN节点网络配置，发现其所属的网卡（eth1）的IP地址因误操作被删除，导致CN与DN处于不同网络平面。
3. 查询CM日志（`$GAUSSLOG/cm/cm_agent/run.log`），发现大量类似 ‘[FATAL] heartbeat to DN(xxx.xxx.xxx.xxx:xxxx) timeout’ 的条目，时间戳与故障发生时间吻合，对应 OB-039。
4. 进一步查看CM仲裁日志，确认因连续心跳超时（OB-039），CM触发了DN下线流程（OB-040），最终导致集群降级（OB-043）。

### 修复措施

恢复CN节点的网络配置，并重启CM服务以恢复集群状态。

**修复操作**:

- 在CN节点上使用 `ip addr add` 命令恢复误删的网卡IP地址。
- 使用 `cm_ctl restart` 命令重启集群管理服务。
- 观察 `cm_ctl query -Cv` 输出，确认所有DN节点状态恢复为‘Normal’，集群状态恢复为‘Normal’。
- 通知业务方验证应用连接和查询功能。
