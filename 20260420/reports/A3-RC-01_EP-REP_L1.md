# 网络抖动导致DN选主超时，引发主备复制延迟告警

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `A3-RC-01_EP-REP_L1` |
| 生成模式 | direct |
| 根因 | A3-RC-01 — 网络抖动致选主超时 |
| 表象入口 | OB-034 — 主备复制延迟持续升高 |
| 入口组 | EP-REP |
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
  - `cmserver_demote_delay_timeout` = `30s`
  - `replconninfo1` = `localhost='192.168.1.11' localport=26001 remotehost='192.168.1.12' remoteport=26001`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| A3-RC-01 | RC | 网络抖动致选主超时 | root_cause |
| OB-044 | OB | 选主流程启动未完成 | intermediate |
| OB-034 | OB | 主备复制延迟持续升高 | surface |

### 因果边

- **A3-RC-01** → **OB-044**: 集群管理组件（CM）在检测到主DN异常后，启动选主流程。但由于网络间歇性丢包和延迟，各DN节点间的选主投票报文（如心跳、仲裁信息）无法在规定时间内可靠送达，导致选主流程反复超时，无法选出新的主DN。
- **OB-044** → **OB-034**: 选主流程长时间无法完成，导致整个DN组（主备）处于无主状态。备DN因没有有效的主DN可连接，WAL接收进程（walreceiver）无法建立连接或持续断开，导致备库无法接收和应用新的WAL日志，复制延迟（sent_lsn与replay_lsn的差值）持续线性增长。

## 诊断过程

### 告警触发 [T+0m]

监控平台触发告警，显示某业务库的DN组（dn_6001_6002）主备复制延迟持续升高，已超过10分钟，且延迟量（sent_lsn - replay_lsn）仍在不断增长。

**观察到的现象**: OB-034

### 排查过程 [T+5m]

DBA登录OM管理节点，首先检查复制状态和集群状态。

**观察到的现象**: OB-034, OB-041

**执行的命令**:

```sql
gsql -p 25308 -d postgres -c "SELECT * FROM dbe_perf.gs_stat_replication WHERE application_name LIKE '%6001%';"
```

```sql
cm_ctl query -Cvid all
```

```sql
cm_ctl query -Cvs
```

**关键发现**: 1. gs_stat_replication查询显示，备DN（6002）的state为'catchup'，但sent_lsn与replay_lsn差值巨大且sent_lsn长时间未更新。2. cm_ctl查询显示，DN实例6001和6002的状态均为'Unknown'，且集群状态为'Unavailable'。这超出了仅复制延迟问题的范畴。

**考虑的假设**: E1-RC-01, E1-RC-02, A3-RC-02
**排除的假设**: E1-RC-01（网络带宽不足）：检查网络监控，该时段内DN间网络带宽利用率低于30%。, E1-RC-02（备库I/O能力不足）：检查备DN（6002）的磁盘I/O监控，await和utilization指标正常。, A3-RC-02（备DN同步落后超阈值致接管被拒）：当前问题是整个DN组无主，并非备DN拒绝接管。

### 根因确认 [T+15m]

深入检查CM日志和网络状况，定位根本原因。

**确认根因**: A3-RC-01
**证据**: 1. 查看CM日志（/var/log/cm/cm_agent-*.log），发现大量关于与DN实例6001、6002心跳超时的记录，且触发了多次'Demoting the primary DN'的日志，但紧接着是'Wait for promote timeout'。这表明CM尝试降级原主并启动选主，但选主未成功。2. 同时在CM Server日志中发现选主投票报文丢失的警告。3. 联系网络团队核查，确认在告警时段，承载DN节点间流量的物理交换机存在短暂的端口闪断和报文重传率飙升，与CM日志中的超时时间点完全吻合。网络抖动导致选主必需的共识通信无法完成。

### 修复措施

修复网络问题，并手动干预恢复集群。

**修复操作**:

- 网络团队修复交换机故障端口。
- 确认网络稳定后，通过cm_ctl手动指定一个DN为主节点：`cm_ctl switchover -D /gaussdb/data/dn6001 -v`。
- 切换成功后，验证集群状态恢复为Normal，主备复制延迟迅速追平。
