# 交换机双工模式配置错误导致主备复制延迟与网络带宽告警

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `C5-RC-04_EP-NET_L2` |
| 生成模式 | direct |
| 根因 | C5-RC-04 — 网络设备配置不当（限速/双工） |
| 表象入口 | OB-032 — 网络带宽使用率接近上限 |
| 入口组 | EP-NET |
| 复杂度等级 | L2 (score=4) |
| 链路深度 | 3 |
| 涉及 OB 数 | 3 |
| 误导假设数 | 0 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 主备
- 节点数: 2
- 数据库版本: openGauss 5.0.0
- 关键配置:
  - `wal_sender_timeout` = `60s`
  - `replication_type` = `sync`
  - `max_wal_senders` = `8`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| C5-RC-04 | RC | 网络设备配置不当（限速/双工） | root_cause |
| OB-033 | OB | 网络设备丢包率上升 | intermediate |
| OB-034 | OB | 主备复制延迟持续升高 | intermediate |
| OB-032 | OB | 网络带宽使用率接近上限 | surface |

### 因果边

- **C5-RC-04** → **OB-033**: 交换机端口被错误配置为半双工模式，导致主备节点间在同步WAL数据时发生数据包碰撞和重传，丢包率显著上升。
- **OB-033** → **OB-034**: 网络丢包导致备库WAL接收不完整，需要等待重传，WAL sender进程发送速率下降，备库replay_lsn与主库sent_lsn的差距持续拉大，复制延迟升高。
- **OB-034** → **OB-032**: 主库为了追赶复制延迟，WAL sender进程持续尝试重传丢失的WAL数据包，导致网络流量持续处于高位，网络带宽使用率接近物理上限。

## 诊断过程

### 告警触发 [T+0m]

DBA收到网络监控告警，显示数据库主备节点间网络链路带宽使用率持续超过95%，接近1Gbps物理上限。同时，数据库监控显示主备复制延迟开始出现并持续增长。

**观察到的现象**: OB-032, OB-034

### 排查过程 [T+10m]

首先检查数据库内部状态，确认复制延迟的具体数值和增长趋势。然后检查操作系统网络统计，发现异常丢包。初步怀疑是业务流量突增或网络硬件问题。

**观察到的现象**: OB-033, OB-034

**执行的命令**:

```sql
gsql -d postgres -c "SELECT pid, application_name, client_addr, state, sent_lsn, write_lsn, flush_lsn, replay_lsn, sync_state FROM pg_stat_replication;"
```

```sql
gsql -d postgres -c "SELECT * FROM dbe_perf.session_stat WHERE query LIKE '%replication%';"
```

```sql
ssh primary_node "sar -n DEV 1 5"
```

```sql
ssh standby_node "sar -n DEV 1 5"
```

```sql
ssh primary_node "ethtool eth0 | grep -E 'Speed|Duplex'"
```

**关键发现**: 1. pg_stat_replication显示备库replay_lsn落后sent_lsn约500MB，且差距在缓慢扩大。2. sar命令显示主备节点间网卡(eth0)的`rxdrop`和`txdrop`计数持续增加，丢包率约2%。3. ethtool检查发现主库所在服务器的eth0端口被配置为`Half-duplex`，而备库端为`Full-duplex`。

**考虑的假设**: C5-RC-01, C5-RC-02, C5-RC-04
**排除的假设**: C5-RC-01：检查后台任务和业务日志，未发现大规模数据复制或迁移任务。, C5-RC-02：检查WAL生成速率（pg_current_wal_lsn）和业务负载，未发现明显突增，与持续高带宽占用不匹配。

### 根因确认 [T+25m]

结合网络丢包和双工模式不匹配的发现，确认根因。半双工模式导致数据包碰撞，引发丢包和重传。重传流量叠加正常同步流量，使有效带宽利用率降低，为达到同步目标，WAL sender持续发送数据，最终导致观测到的带宽饱和现象。

**确认根因**: C5-RC-04
**证据**: 1. ethtool确认主库服务器网卡为半双工(Half-duplex)，备库为全双工(Full-duplex)，这是典型的配置错误。2. 网络统计(sar)中的丢包(rxdrop/txdrop)与双工不匹配导致的碰撞现象吻合。3. 排除业务流量突增因素后，高带宽使用率与由丢包重传驱动的WAL持续发送行为在时间线上完全相关。

### 修复措施

修正网络设备配置，将主库服务器网卡模式改为全双工，并与网络团队确认交换机端口配置。观察复制延迟和网络带宽恢复正常。

**修复操作**:

- 在主库服务器执行：`sudo ethtool -s eth0 duplex full autoneg on`
- 协调网络管理员，确认连接数据库主备节点的交换机端口均配置为全双工、自协商模式。
- 重启主库网卡或服务器使配置生效：`sudo ifdown eth0 && sudo ifup eth0`
- 监控pg_stat_replication，确认复制延迟逐渐减少并最终消失。监控网络带宽使用率回落至正常基线。
