# 网络抖动导致DN选主超时，引发集群查询响应异常

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `A3-RC-01_EP-QRY_L1` |
| 生成模式 | direct |
| 根因 | A3-RC-01 — 网络抖动致选主超时 |
| 表象入口 | OB-004 — 查询响应时间异常升高 |
| 入口组 | EP-QRY |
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
  - `cmserver_heartbeat_timeout` = `10s`
  - `cmserver_connect_timeout` = `15s`
  - `cmserver_ha_connect_timeout` = `20s`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| A3-RC-01 | RC | 网络抖动致选主超时 | root_cause |
| OB-044 | OB | 选主流程启动未完成 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | surface |

### 因果边

- **A3-RC-01** → **OB-044**: 集群管理组件（CM）在检测到主DN异常后，启动选主流程。由于网络间歇性丢包和延迟，导致各节点间的心跳和投票报文传输超时或丢失，选主流程无法在规定时间内达成多数派共识，流程持续重试或挂起，无法选出新的主DN。
- **OB-044** → **OB-004**: 选主流程未完成，导致数据节点（DN）处于无主状态。客户端发来的读写请求无法被任何DN处理，连接在协调节点（CN）处排队等待，最终表现为查询响应时间异常升高，直至连接超时。

## 诊断过程

### 告警触发 [T+0m]

业务应用监控告警，多个关键业务查询响应时间从平均100ms飙升至30秒以上，大量请求超时失败。用户投诉应用卡顿。通过gsql连接CN节点执行简单查询也出现明显延迟。

**观察到的现象**: OB-004

### 排查过程 [T+5m]

登录CN节点，检查当前活动会话和集群状态。发现大量会话状态为‘active’，但查询语句长时间无进展。尝试连接具体DN节点失败。

**观察到的现象**: OB-005, OB-041

**执行的命令**:

```sql
gsql -d postgres -p 25308 -c "SELECT datname, pid, usename, application_name, state, query, now()-query_start as duration FROM dbe_perf.session WHERE state='active' ORDER BY duration DESC LIMIT 10;"
```

```sql
gsql -d postgres -p 25308 -c "SELECT node_name, node_type, node_host, node_port, status FROM pgxc_node;"
```

```sql
gs_ctl query -D /gaussdb/data/dn1
```

**关键发现**: 1. CN上存在大量长时间运行的active会话，查询语句为简单的业务SQL。2. pgxc_node视图中，三个DN节点的状态均为‘unknown’。3. 直接连接DN1端口失败，提示‘Connection refused’。

**考虑的假设**: A4-RC-03, A1-RC-02
**排除的假设**: A4-RC-03 (CN与DN连接中断)：虽然现象符合，但所有DN同时失联，且CN本身网络正常，指向DN侧或网络底层问题。A1-RC-02 (网络分区致多数派DN失联)：可能性较高，需要进一步检查CM和网络。

### 根因确认 [T+15m]

检查集群管理组件CM日志和操作系统网络状况。发现CM日志中频繁出现选主超时和心跳丢失的记录。同时，操作系统层面发现网卡有大量丢包和重传。

**确认根因**: A3-RC-01
**证据**: 1. 查看CM Server日志（/var/log/cm/cm_server/）：发现大量 `[FATAL] cms send heartbeat to dn_6001 timeout` 和 `[WARNING] cms start leader election timeout` 记录，时间点与故障开始时间吻合。选举流程反复启动但未成功。2. 在CM Server节点执行 `netstat -s | grep -E 'segments retransmited|packet receive errors'`，发现重传报文和接收错误计数在故障期间急剧上升。3. 与基础设施团队确认，故障时段该机柜的TOR交换机存在短暂但频繁的端口闪断和广播风暴抑制动作。网络抖动导致CM节点间及CM与DN间的心跳和选举通信超时，选主流程（OB-044）无法完成，集群无主，进而导致所有查询超时（OB-004）。

### 修复措施

协调网络团队修复底层交换机故障，消除网络抖动源。待网络稳定后，手动通过CM工具重启集群选主流程。

**修复操作**:

- 1. 联系网络运维团队，定位并修复引发广播风暴的异常服务器网卡及交换机配置。
- 2. 网络恢复后，登录CM主节点，使用命令 `cm_ctl restart -n all` 重启所有CM实例，触发新的健康检查和选主流程。
- 3. 监控 `cm_ctl query -Cv` 输出，确认三个DN节点状态陆续恢复为‘Normal’，且主DN选举成功。
- 4. 应用侧验证业务查询响应时间恢复正常。
