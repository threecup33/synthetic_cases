# 网络交换机端口双工模式配置错误导致查询响应缓慢

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `C5-RC-04_EP-QRY_L2` |
| 生成模式 | direct |
| 根因 | C5-RC-04 — 网络设备配置不当（限速/双工） |
| 表象入口 | OB-004 — 查询响应时间异常升高 |
| 入口组 | EP-QRY |
| 复杂度等级 | L1 (score=4) |
| 链路深度 | 3 |
| 涉及 OB 数 | 3 |
| 误导假设数 | 0 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 分布式
- 节点数: 5
- 数据库版本: GaussDB 6.0
- 关键配置:
  - `max_connections` = `1000`
  - `shared_buffers` = `32GB`
  - `work_mem` = `64MB`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| C5-RC-04 | RC | 网络设备配置不当（限速/双工） | root_cause |
| OB-032 | OB | 网络带宽使用率接近上限 | intermediate |
| OB-033 | OB | 网络设备丢包率上升 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | surface |

### 因果边

- **C5-RC-04** → **OB-032**: 网络交换机端口被错误地配置为100Mbps半双工模式，远低于物理链路1Gbps的能力，导致有效可用带宽被限制在远低于物理上限的水平，即使业务流量不大，带宽使用率也迅速接近配置上限。
- **OB-032** → **OB-033**: 由于端口被强制为半双工模式，当CN与DN之间数据包收发冲突时，会触发大量碰撞和重传，导致网络设备（交换机）端口统计的丢包率显著上升。
- **OB-033** → **OB-004**: CN节点向DN节点发送查询请求及接收结果集时，因网络丢包和重传，导致TCP传输时延大幅增加，最终表现为应用端感知的查询响应时间异常升高。

## 诊断过程

### 告警触发 [T+0m]

业务应用监控告警，多个关键业务查询的P99响应时间从平时的200ms左右飙升至5秒以上，用户投诉页面加载超时。告警集中在连接至CN-01节点的应用实例。

**观察到的现象**: OB-004

### 排查过程 [T+10m]

首先登录告警的CN-01节点，检查数据库内部状态，排除SQL执行计划、锁、资源争抢等问题。

**观察到的现象**: OB-004, OB-018

**执行的命令**:

```sql
gsql -d postgres -p 25308 -c "SELECT datname, pid, usename, application_name, client_addr, state, query_start, query FROM pg_stat_activity WHERE state='active' ORDER BY query_start;"
```

```sql
gsql -d postgres -p 25308 -c "SELECT wait_event_type, wait_event, count(*) FROM dbe_perf.wait_events WHERE wait_event is not null GROUP BY 1,2 ORDER BY 3 DESC;"
```

```sql
gsql -d postgres -p 25308 -c "SELECT * FROM dbe_perf.session_stat WHERE sessid IN (SELECT pid FROM pg_stat_activity WHERE state='active');"
```

**关键发现**: 发现大量活跃查询状态为‘active’，但等待事件并非I/O或锁，而是‘ClientRead’或‘ClientWrite’。查询本身执行计划正常，在CN节点上CPU和内存使用率不高。怀疑网络问题。

**考虑的假设**: B1-RC-01, B1-RC-02, B2-RC-01
**排除的假设**: B1-RC-01 (缺少索引): 检查慢查询执行计划，确认使用了正确的索引。, B1-RC-02 (统计信息滞后): 确认相关表统计信息最近已更新。, B2-RC-01 (锁等待): pg_locks视图未发现相关阻塞链。

### 根因确认 [T+30m]

聚焦网络层面排查。首先检查CN-01与所有DN节点间的网络质量。

**确认根因**: C5-RC-04
**证据**: 1. 在CN-01节点上使用`ping -f -c 1000 DN_IP`测试，发现到部分DN丢包率高达15%。2. 使用`ethtool`检查CN-01节点的网卡，显示为‘Speed: 1000Mb/s, Duplex: Full’。3. 联系网络团队检查连接CN-01的交换机端口配置，发现该端口被误配置为‘Speed: 100Mbps, Duplex: Half’。这种不匹配（CN端千兆全双工，交换机端百兆半双工）导致链路自动协商失败后降级运行在效率极低的半双工模式，引发严重冲突和丢包，有效带宽严重不足。

### 修复措施

修正网络设备配置，恢复链路正常性能。

**修复操作**:

- 协调网络管理员，将连接CN-01的交换机端口配置修改为‘Speed: 1000Mbps, Duplex: Full’，并设置为‘auto-negotiation’（自动协商）。
- 在CN-01节点上重启网络服务或重启网卡，使配置生效。
- 修改后，使用`ethtool`确认两端速率和双工模式匹配，并使用`ping`和`iperf`测试验证带宽恢复且无丢包。
- 观察业务监控，查询响应时间在5分钟内恢复正常水平。
