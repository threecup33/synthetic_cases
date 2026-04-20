# 在线扩容因网络检查未通过导致集群部分DN失联及查询性能劣化

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `E3-RC-01_EP-QRY_L1` |
| 生成模式 | direct |
| 根因 | E3-RC-01 — 前置环境条件检查未通过 |
| 表象入口 | OB-004 — 查询响应时间异常升高 |
| 入口组 | EP-QRY |
| 复杂度等级 | L2 (score=3) |
| 链路深度 | 2 |
| 涉及 OB 数 | 2 |
| 误导假设数 | 0 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 分布式
- 节点数: 8
- 数据库版本: GaussDB 6.0
- 关键配置:
  - `enable_thread_pool` = `on`
  - `max_connections` = `5000`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| E3-RC-01 | RC | 前置环境条件检查未通过 | root_cause |
| OB-039 | OB | 多个DN心跳连续超时 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | surface |

### 因果边

- **E3-RC-01** → **OB-039**: 运维人员执行在线扩容操作（gs_expansion），但未检查目标新节点与集群现有节点间的网络连通性。扩容脚本在添加新DN节点前，其前置环境检查（如网络ping、端口可达性）因网络防火墙规则未开放而失败，但脚本未正确中断，导致新DN节点进程启动后无法与集群内其他DN建立稳定心跳连接。
- **OB-039** → **OB-004**: 由于新加入的DN节点心跳连续超时，集群协调管理器（CM）判定该节点状态异常。在分布式查询中，涉及该异常DN分片的查询请求会因等待节点响应或触发重试机制而长时间阻塞，导致整体查询响应时间从正常的毫秒级飙升至数秒甚至超时。

## 诊断过程

### 告警触发 [T+0m]

业务监控系统触发告警，多个核心应用的数据库查询响应时间（P99）从平均50ms突增至5s以上，大量请求超时，用户投诉激增。通过gsql连接CN节点，执行简单查询也感觉明显卡顿。

**观察到的现象**: OB-004

### 排查过程 [T+5m]

首先检查集群状态和资源使用情况。

**观察到的现象**: OB-039

**执行的命令**:

```sql
cm_ctl query -Cvid
```

```sql
gsql -d postgres -c "SELECT nodename, node_type, node_state FROM pgxc_node;"
```

```sql
gsql -d postgres -c "SELECT * FROM dbe_perf.global_threadpool_status;"
```

```sql
top -n 1 -b | head -20
```

```sql
df -h /data
```

**关键发现**: cm_ctl显示集群状态为Normal，但有一个DN（dn_8）的状态为Unknown。pgxc_node视图显示该节点类型为'd'（DN），但状态异常。线程池队列无积压，CPU和磁盘使用率正常，磁盘空间充足。

**考虑的假设**: C1-RC-01, C4-RC-01, A4-RC-03
**排除的假设**: C1-RC-01（CPU使用率高）：top命令显示CPU使用率在60%左右，未达到瓶颈。, C4-RC-01（磁盘I/O时延高）：iostat显示磁盘await值正常。, A4-RC-03（CN与DN连接中断）：查询其他DN分片的数据正常，问题仅局限于涉及dn_8的查询。

### 根因确认 [T+20m]

聚焦于状态为Unknown的dn_8。检查该节点的日志和扩容操作记录。

**确认根因**: E3-RC-01
**证据**: 1. 查看dn_8的pg_log，发现大量'could not connect to server: Connection timed out'日志，指向集群内其他DN的IP和端口。
2. 检查运维操作日志（/var/log/gaussdb/），发现约在告警前15分钟执行了gs_expansion操作，旨在添加两个新DN节点（dn_7, dn_8）。
3. 查看gs_expansion的详细执行日志，发现脚本在'Preparing and checking environment'阶段，对dn_8节点的检查日志中有'WARNING: Cannot ping target node X.X.X.X from Y.Y.Y.Y'，但后续步骤依然继续。
4. 手动从现有节点ping和telnet dn_8的数据库端口，均失败。进一步检查发现，新节点所在的宿主机防火墙规则未开放GaussDB集群内部通信所需的端口范围（例如，内部心跳端口），导致网络隔离。这正是前置环境检查本应捕获并终止操作的问题。

### 修复措施

修复网络配置，并清理异常节点。

**修复操作**:

- 1. 协调基础设施团队，在集群所有节点（包括新节点）的防火墙规则中，双向开放GaussDB内部通信所需的IP和端口。
- 2. 由于扩容未成功，使用gs_dropnode工具将状态异常的dn_8节点从集群中移除：`gs_dropnode -U omm -G dbgrp -h dn_8_host`。
- 3. 移除后，观察cm_ctl状态和pgxc_node视图，确认dn_8已被删除，集群状态恢复完全Normal。
- 4. 业务查询响应时间立即恢复正常。
- 5. 修订运维SOP，强制要求在执行gs_expansion等变更前，必须通过独立脚本或工具完成包括网络连通性在内的全套前置检查，并且任何检查失败必须立即中止操作。
