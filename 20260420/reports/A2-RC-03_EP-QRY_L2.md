# 分布式集群因少数派DN网络中断导致查询响应异常升高

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `A2-RC-03_EP-QRY_L2` |
| 生成模式 | direct |
| 根因 | A2-RC-03 — 少数派DN网络中断 |
| 表象入口 | OB-004 — 查询响应时间异常升高 |
| 入口组 | EP-QRY |
| 复杂度等级 | L2 (score=4) |
| 链路深度 | 3 |
| 涉及 OB 数 | 3 |
| 误导假设数 | 0 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 分布式
- 节点数: 6
- 数据库版本: GaussDB 6.0
- 关键配置:
  - `enable_thread_pool` = `on`
  - `max_connections` = `5000`
  - `replconninfo1` = `localhost=192.168.1.11 localport=5432 localheartbeatport=5434 remotehost=192.168.1.12 remoteport=5432 remoteheartbeatport=5434`
  - `replconninfo2` = `localhost=192.168.1.11 localport=5432 localheartbeatport=5434 remotehost=192.168.1.13 remoteport=5432 remoteheartbeatport=5434`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| A2-RC-03 | RC | 少数派DN网络中断 | root_cause |
| OB-039 | OB | 多个DN心跳连续超时 | intermediate |
| OB-043 | OB | 集群进入降级运行状态 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | surface |

### 因果边

- **A2-RC-03** → **OB-039**: 少数派DN（例如DN2）与集群管理器（CM）及其他DN之间的网络链路中断，导致CM无法通过心跳检测到该DN的存活状态，连续多次心跳探测失败。
- **OB-039** → **OB-043**: CM根据心跳超时判断少数派DN（DN2）故障，为避免数据不一致，将其从集群中隔离。由于集群仍有多数派DN（DN1, DN3）存活，集群整体未宕机，但进入降级运行状态，部分数据分片（位于DN2上的数据）暂时不可读写。
- **OB-043** → **OB-004**: 集群降级后，所有涉及故障DN（DN2）上分片数据的查询，无论是通过CN路由还是直接连接，都会因无法访问该分片而失败或进入长时间等待重试状态，导致应用端感知到的查询响应时间普遍升高或超时。

## 诊断过程

### 告警触发 [T+0m]

应用监控系统触发大量数据库查询超时告警，用户反馈业务页面加载缓慢。DBA登录监控平台，发现平均查询响应时间（P95）从正常的50ms飙升至5秒以上。

**观察到的现象**: OB-004

### 排查过程 [T+5m]

DBA首先通过gsql连接CN节点，检查当前活动会话和慢查询。发现大量查询状态为‘active’，但执行时间远超正常范围，且这些查询都涉及同一张分布式表。检查集群状态时发现异常。

**观察到的现象**: OB-004, OB-043

**执行的命令**:

```sql
gsql -d postgres -p 25308 -c "SELECT datname, usename, application_name, state, query_start, now()-query_start as duration, query FROM pg_stat_activity WHERE state='active' AND now()-query_start > interval '2 seconds' ORDER BY duration DESC LIMIT 10;"
```

```sql
gs_ssh -c "cm_ctl query -Cvid"
```

```sql
gs_ssh -c "cm_ctl query"
```

**关键发现**: 1. 慢查询均涉及表 `dist_tbl_sales`。2. `cm_ctl query` 命令输出显示，DN节点 `dn_6002` 的状态为 `Down`，集群状态为 `Degraded`。其他DN（`dn_6001`, `dn_6003`）状态为 `Normal`。

**考虑的假设**: A2-RC-02, A2-RC-03, A4-RC-03
**排除的假设**: A2-RC-02 (少数派DN磁盘故障)：通过SSH登录故障DN主机，检查磁盘空间和I/O状态均正常，且数据库日志未报告磁盘错误。, A4-RC-03 (CN与DN连接中断)：检查CN日志，发现连接DN2失败的错误，但这是DN2故障的结果，而非CN自身问题。

### 根因确认 [T+15m]

聚焦于DN2（`dn_6002`）下线原因。登录DN2所在主机，发现数据库进程仍在运行，但尝试从该主机ping其他集群节点（CM、其他DN）均失败。检查CM日志，发现大量关于DN2心跳超时的记录。

**确认根因**: A2-RC-03
**证据**: 1. 在DN2主机执行 `ping 192.168.1.10` (CM VIP) 和 `ping 192.168.1.11` (DN1) 均显示 `Destination Host Unreachable`。2. 查看CM日志 `/var/log/cm/cm_agent.log`，发现连续记录 `[FATAL] connect to server(192.168.1.12:5434) failed: connection timeout`，表明CM到DN2的心跳端口网络不通。3. 检查主机网络配置，发现该主机的一块物理网卡（eth1）的链路状态为 `DOWN`，该网卡正是配置用于集群内部通信的网卡。

### 修复措施

修复网络故障，恢复集群完整状态。

**修复操作**:

- 联系系统管理员，检查并修复DN2主机（192.168.1.12）的eth1网卡物理连接或驱动问题。
- 网络恢复后，在CM主节点执行 `cm_ctl start -n 2` 启动DN2实例。
- 使用 `cm_ctl query -Cvid` 和 `cm_ctl query` 确认所有DN状态恢复为 `Normal`，集群状态恢复为 `Normal`。
- 通知应用团队验证业务查询性能已恢复正常。
