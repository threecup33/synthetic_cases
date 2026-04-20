# 网络抖动导致DN选主超时，引发集群无主及查询响应异常

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `A3-RC-01_EP-QRY_L3` |
| 生成模式 | direct |
| 根因 | A3-RC-01 — 网络抖动致选主超时 |
| 表象入口 | OB-004 — 查询响应时间异常升高 |
| 入口组 | EP-QRY |
| 复杂度等级 | L3 (score=7) |
| 链路深度 | 4 |
| 涉及 OB 数 | 5 |
| 误导假设数 | 1 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 分布式
- 节点数: 3
- 数据库版本: GaussDB 6.0
- 关键配置:
  - `cmserver_heartbeat_timeout` = `6s`
  - `replication_type` = `1`
  - `sync_config_strategy` = `all`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| A3-RC-01 | RC | 网络抖动致选主超时 | root_cause |
| OB-039 | OB | 多个DN心跳连续超时 | intermediate |
| OB-040 | OB | CM检测到DN下线 | intermediate |
| OB-044 | OB | 选主流程启动未完成 | intermediate |
| OB-045 | OB | 集群进入无主状态 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | surface |

### 因果边

- **A3-RC-01** → **OB-039**: 网络间歇性丢包和延迟，导致集群管理器（CM）Agent之间无法在规定的心跳超时时间内（如默认3秒）完成通信，多个DN节点的心跳包连续丢失。
- **OB-039** → **OB-040**: CM主节点在连续多个心跳周期内未收到其他DN节点的Agent心跳响应，根据集群仲裁规则，CM判定这些DN节点已下线，并更新集群状态。
- **OB-040** → **OB-044**: CM检测到多数派DN下线（例如3节点集群中2个DN失联），触发选主流程以尝试重新选举主DN。但由于网络抖动持续，节点间通信不稳定，选票无法在超时时间内（如`cmserver_heartbeat_timeout`）有效达成多数派共识，导致选主流程反复启动但无法完成。
- **OB-044** → **OB-045**: 选主流程长时间无法完成，导致集群内没有DN能成功晋升为主节点，整个数据节点（DN）层进入无主状态，无法提供读写服务。
- **OB-045** → **OB-004**: CN（协调节点）接收到的所有需要访问DN的SQL查询，均因DN层无主而无法执行或长时间等待，最终表现为应用端查询超时或响应时间急剧升高。

## 误导假设

### 假设 1: A3-RC-02 — 备DN同步落后超阈值致接管被拒

- 支持该假设的 OB: OB-034, OB-055
- 排除证据: DBA通过gsql连接尚可访问的备DN，查询`pg_stat_get_wal_senders()`和`pg_stat_get_wal_receiver()`视图，发现备库的`replay_lag`在故障发生前一直处于毫秒级，远低于`recovery_min_apply_delay`或CM的同步落后阈值。同时，检查CM日志(`/var/log/gaussdb/om/gs_local-*.log`)和DN日志，未发现‘standby is too far behind’或‘candidate refused promotion due to lag’等拒绝接管的记录，排除了同步落后导致的问题。

## 诊断过程

### 告警触发 [T+0m]

上午10:05，监控平台触发大量应用告警，显示核心业务接口响应时间（P99）从正常的50ms飙升至5秒以上，部分查询完全超时。DBA收到应用团队投诉。

**观察到的现象**: OB-004

### 排查过程 [T+5m]

DBA首先尝试通过gsql连接数据库执行简单查询`SELECT 1;`，发现连接建立缓慢，查询执行超时。随即登录其中一台CN节点，检查集群状态。

**观察到的现象**: OB-041, OB-018, OB-044

**执行的命令**:

```sql
cm_ctl query -Cvid
```

```sql
gsql -d postgres -c "SELECT * FROM pg_stat_activity WHERE state='active';"
```

```sql
tail -100 /var/log/gaussdb/omm/gs_log/*/dn_*/postgresql-*.log
```

**关键发现**: 1. `cm_ctl query`显示集群状态为`Unavailable`，DN实例状态异常。2. CN的`pg_stat_activity`中堆积了大量状态为‘active’但等待事件为‘cluster’的查询。3. DN日志中出现大量‘CMServer could not receive heartbeat from node X’和‘start leader election’的警告信息，但紧接着是‘election timeout’错误。

**考虑的假设**: A3-RC-01, A3-RC-02
**排除的假设**: A3-RC-02 (排除原因见上方refutation_evidence)

### 根因确认 [T+25m]

排除了备库同步问题后，DBA将焦点转向网络和CM选举过程。检查CM日志和操作系统网络指标。

**确认根因**: A3-RC-01
**证据**: 1. 在三个物理节点上分别执行`ping -c 100 -i 0.1 <其他节点IP>`，发现节点间存在间歇性高达20%的丢包和数百毫秒的延迟尖峰。2. 检查CM详细日志(`/var/log/gaussdb/omm/gs_local-*.log`)，发现故障时间点附近，CM Agent上报的心跳包`send`和`recv`时间戳差值波动极大，频繁超过`cmserver_heartbeat_timeout`(6秒)的一半，触发了连续心跳超时(`OB-039`)。3. 网络设备（交换机）的SNMP监控也显示在故障时段对应端口存在CRC错误和碰撞计数上升。综合判断，底层网络抖动是导致心跳超时、进而引发选主流程无法完成的根本原因。

### 修复措施

与网络团队协同处理。临时重启了可疑的网络交换机端口，清除了错误计数。待网络恢复稳定后，手动干预集群恢复。

**修复操作**:

- 1. 网络团队修复交换机端口配置，消除物理层干扰。
- 2. 确认网络质量恢复（持续ping测试无丢包）。
- 3. 使用`cm_ctl switchover -v`尝试触发一次干净的切换，因网络已恢复，此次切换成功。
- 4. 集群状态恢复为`Normal`，应用查询响应时间恢复正常。
- 5. 建议后续增强集群跨机架部署，并配置操作系统层面的网络链路聚合与多路径。
