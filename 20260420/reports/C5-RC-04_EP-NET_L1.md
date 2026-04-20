# 主备同步网络带宽告警，根因是交换机端口双工模式配置错误

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `C5-RC-04_EP-NET_L1` |
| 生成模式 | direct |
| 根因 | C5-RC-04 — 网络设备配置不当（限速/双工） |
| 表象入口 | OB-032 — 网络带宽使用率接近上限 |
| 入口组 | EP-NET |
| 复杂度等级 | L2 (score=3) |
| 链路深度 | 2 |
| 涉及 OB 数 | 2 |
| 误导假设数 | 0 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 主备
- 节点数: 2
- 数据库版本: openGauss 5.0.0
- 关键配置:
  - `synchronous_commit` = `on`
  - `wal_sender_timeout` = `60s`
  - `max_wal_senders` = `10`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| C5-RC-04 | RC | 网络设备配置不当（限速/双工） | root_cause |
| OB-033 | OB | 网络设备丢包率上升 | intermediate |
| OB-032 | OB | 网络带宽使用率接近上限 | surface |

### 因果边

- **C5-RC-04** → **OB-033**: 交换机端口被错误地配置为半双工模式，导致主备节点间在同步WAL数据时发生数据包碰撞和重传，引发丢包率显著上升。
- **OB-033** → **OB-032**: 由于丢包导致TCP重传，有效数据传输速率下降。为了维持主备同步所需的吞吐量，系统不得不以更高的发包速率来补偿丢失的数据包，从而使得网络接口的带宽使用率（发送+接收）持续接近物理上限。

## 诊断过程

### 告警触发 [T+0m]

DBA收到网络监控告警，显示数据库主节点（Primary）的eth0网卡发送带宽使用率持续超过95%，接近1Gbps上限，告警持续15分钟未恢复。

**观察到的现象**: OB-032

### 排查过程 [T+10m]

DBA首先登录主节点，检查数据库内部状态，确认高带宽是否由业务或复制流量引起。

**观察到的现象**: OB-034

**执行的命令**:

```sql
gsql -d postgres -c "SELECT pid, application_name, client_addr, sent_lsn, write_lsn, flush_lsn, replay_lsn, sync_state FROM pg_stat_replication;"
```

```sql
gsql -d postgres -c "SELECT * FROM dbe_perf.session_stat WHERE node_name = 'dn_6001' ORDER BY sent_queue_size DESC LIMIT 10;"
```

```sql
ifconfig eth0
```

```sql
sar -n DEV 1 5
```

**关键发现**: 1. `pg_stat_replication`显示备库（Standby）状态正常，但`sent_lsn`与`flush_lsn`差距在缓慢增大，存在轻微延迟。2. `dbe_perf.session_stat`未发现异常大结果集查询。3. `sar`命令确认eth0发送流量（txkB/s）极高，同时接收流量（rxkB/s）也较高，且`txerr/s`和`rxerr/s`有非零值。

**考虑的假设**: C5-RC-02, C5-RC-03
**排除的假设**: C5-RC-02：检查WAL生成速率（`SELECT pg_current_wal_lsn(), pg_wal_lsn_diff(pg_current_wal_lsn(), '0/0')/1024/1024 as wal_size_mb;`）和历史趋势对比，未发现突增。C5-RC-03：检查活跃会话和慢查询日志，未发现返回超大结果集的查询。

### 根因确认 [T+25m]

DBA怀疑是网络层问题。检查主备节点间的网络质量，并联系网络管理员检查交换机配置。

**确认根因**: C5-RC-04
**证据**: 1. 在主节点执行`ping -f -s 1472 <standby_ip>`（强制不分片）测试，观察到间歇性丢包和响应时间剧烈抖动。2. 网络管理员检查连接主备数据库服务器的接入交换机端口配置，发现该端口被错误地配置为`半双工（half-duplex）`模式，而服务器网卡为`自协商（auto-negotiation）`。双工模式不匹配导致数据包冲突和大量错误帧。`ifconfig eth0`输出中显示的`errors`和`dropped`包计数持续增长，与`OB-033`现象吻合。错误的半双工配置将有效带宽限制在远低于1Gbps的水平，而TCP重传机制试图填满管道，导致名义带宽使用率接近上限。

### 修复措施

修复网络设备配置，并验证数据库同步状态恢复正常。

**修复操作**:

- 1. 网络管理员将交换机端口配置修改为`全双工（full-duplex）`，与服务器网卡自协商结果强制匹配。
- 2. 重启主备节点的网络服务或重启服务器网卡（`ifdown eth0 && ifup eth0`）。
- 3. 监控网络带宽使用率和丢包率，确认`OB-032`和`OB-033`告警消除。
- 4. 观察`pg_stat_replication`中`sent_lsn`与`flush_lsn`的差距迅速缩小并保持稳定。
