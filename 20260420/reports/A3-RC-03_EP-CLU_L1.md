# CM仲裁节点配置错误导致集群选主失败并不可用

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `A3-RC-03_EP-CLU_L1` |
| 生成模式 | direct |
| 根因 | A3-RC-03 — CM配置错误致选主失败 |
| 表象入口 | OB-041 — 集群进入不可用状态 |
| 入口组 | EP-CLU |
| 复杂度等级 | L2 (score=3) |
| 链路深度 | 2 |
| 涉及 OB 数 | 2 |
| 误导假设数 | 0 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 分布式
- 节点数: 3
- 数据库版本: GaussDB 6.0
- 关键配置:
  - `enable_dcf` = `on`
  - `replconninfo1` = `localhost=192.168.1.10 localport=5432 localheartbeatport=5434 remotehost=192.168.1.11 remoteport=5432 remoteheartbeatport=5434`
  - `replconninfo2` = `localhost=192.168.1.10 localport=5432 localheartbeatport=5434 remotehost=192.168.1.12 remoteport=5432 remoteheartbeatport=5434`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| A3-RC-03 | RC | CM配置错误致选主失败 | root_cause |
| OB-044 | OB | 选主流程启动未完成 | intermediate |
| OB-041 | OB | 集群进入不可用状态 | surface |

### 因果边

- **A3-RC-03** → **OB-044**: 集群管理器（CM）的仲裁节点配置（`arbitration_ip`）指向了一个不存在的IP地址，导致CM在启动选主流程时，无法与仲裁节点建立连接，选主投票无法达成多数派共识，流程持续等待，无法选出新的主DN。
- **OB-044** → **OB-041**: 由于选主流程因配置错误而无法完成，集群长时间处于无主状态。客户端发起的连接请求（通过CN或直连DN）因没有可用的主DN提供服务而被拒绝，业务完全中断，集群表现为不可用。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发集群状态告警，显示集群状态为不可用。业务应用反馈所有数据库连接均失败，错误信息为“无法连接到服务器”。通过gsql尝试连接任意CN节点均被拒绝。

**观察到的现象**: OB-041

### 排查过程 [T+5m]

登录到其中一个物理节点，首先检查集群管理器（CM）状态。使用cm_ctl查询集群状态，发现CM进程运行正常，但集群状态显示为“Unavailable”。进一步查询DN实例状态，发现所有DN实例的`db_state`均为“Unknown”，且没有主DN。检查CM日志（`/var/log/gaussdb/cm/cm_agent-xxx.log`），发现大量关于启动选主流程但无法完成的日志条目。

**观察到的现象**: OB-044

**执行的命令**:

```sql
source /home/omm/.bashrc
```

```sql
cm_ctl query -Cvd
```

```sql
cm_ctl query
```

```sql
tail -100 /var/log/gaussdb/cm/cm_agent-2024-05-27_*.log | grep -E "arbitration|vote|election"
```

**关键发现**: CM日志显示：“Start leader election...”，但紧接着出现：“Failed to connect to arbitration node 192.168.1.99:18550, error: Connection timed out”。选举流程反复启动并因连接超时而失败。所有DN实例状态未知，无主节点。

**考虑的假设**: A3-RC-01, A3-RC-02, A3-RC-03
**排除的假设**: A3-RC-01 (网络抖动致选主超时)：检查节点间网络（ping, ssh）均正常，且CM日志报错是持续性的连接拒绝，而非间歇性超时。, A3-RC-02 (备DN同步落后超阈值致接管被拒)：当前状态是选主流程根本未完成，未进入备库接管评估阶段，且通过`gs_ctl querybuild`查看各备库回放位置均正常，无严重延迟。

### 根因确认 [T+15m]

聚焦于CM日志中反复出现的仲裁节点连接失败信息。检查CM的配置文件`/gaussdb/app/bin/cluster_static_config`，发现其中配置的`arbitration_ip = 192.168.1.99`。经与网络团队确认，该IP地址并未分配给集群中的任何节点，是一个无效的配置。CM依赖仲裁节点在偶数节点集群中打破平局，错误的IP导致选主投票永远无法达成共识，流程卡死。

**确认根因**: A3-RC-03
**证据**: 1. CM日志持续报错连接仲裁节点超时。2. CM静态配置文件中`arbitration_ip`指向一个不存在的IP地址（192.168.1.99）。3. 纠正该IP为正确的仲裁节点IP后，选主流程立即成功。

### 修复措施

修复CM配置并重启CM服务，使集群恢复正常。

**修复操作**:

- 备份原CM配置文件：`cp /gaussdb/app/bin/cluster_static_config /gaussdb/app/bin/cluster_static_config.bak`。
- 编辑CM配置文件，将`arbitration_ip`修改为正确的仲裁节点IP（例如192.168.1.13）。
- 以omm用户执行：`cm_ctl set --param --server -k arbitration_ip -v 192.168.1.13` 动态更新参数（如果支持）。
- 重启CM服务以使配置生效：`cm_ctl restart`。
- 观察CM日志和集群状态：`cm_ctl query -Cvd`，确认选主流程完成，主DN被成功选出，集群状态恢复为“Normal”。
