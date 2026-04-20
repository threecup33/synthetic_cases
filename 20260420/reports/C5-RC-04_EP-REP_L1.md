# 交换机端口双工模式不匹配导致主备复制延迟持续增长

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `C5-RC-04_EP-REP_L1` |
| 生成模式 | direct |
| 根因 | C5-RC-04 — 网络设备配置不当（限速/双工） |
| 表象入口 | OB-034 — 主备复制延迟持续升高 |
| 入口组 | EP-REP |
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
  - `max_wal_senders` = `8`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| C5-RC-04 | RC | 网络设备配置不当（限速/双工） | root_cause |
| OB-032 | OB | 网络带宽使用率接近上限 | intermediate |
| OB-034 | OB | 主备复制延迟持续升高 | surface |

### 因果边

- **C5-RC-04** → **OB-032**: 交换机端口被错误地配置为100Mbps半双工模式，而主备节点网卡均为1Gbps全双工。这种不匹配导致端口频繁发生冲突和重传，有效吞吐量远低于物理链路能力，使得网络带宽使用率在较低的实际数据流量下就接近了配置的100Mbps上限。
- **OB-032** → **OB-034**: 主备复制（WAL流复制）依赖网络持续传输WAL日志。由于有效网络带宽被限制在100Mbps且存在冲突，WAL sender进程无法及时将产生的WAL日志发送到备库，导致备库replay_lsn持续落后于主库的sent_lsn，复制延迟（replay_lag）随时间线性增长。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发告警，显示主备数据库间的复制延迟（replay_lag）持续升高，已超过5分钟，且延迟值仍在增长。告警信息显示备库的replay_lsn远落后于主库的flush_lsn。

**观察到的现象**: OB-034

### 排查过程 [T+10m]

DBA首先登录主库，检查WAL发送进程状态和网络连接。使用gsql查看复制状态，确认WAL sender进程存在但发送速率异常。随后检查主备节点操作系统层面的网络流量和错误计数。

**观察到的现象**: OB-034, OB-032

**执行的命令**:

```sql
gsql -d postgres -c "SELECT pid, application_name, client_addr, state, sent_lsn, write_lsn, flush_lsn, replay_lsn, sync_state FROM pg_stat_replication;"
```

```sql
gsql -d postgres -c "SELECT pg_current_wal_lsn();"
```

```sql
ssh primary_node "sar -n DEV 1 5"
```

```sql
ssh standby_node "sar -n DEV 1 5"
```

```sql
ssh primary_node "ethtool eth0"
```

```sql
ssh standby_node "ethtool eth0"
```

**关键发现**: 1. pg_stat_replication显示sent_lsn增长缓慢，replay_lag持续扩大。2. sar命令显示主备间网卡（eth0）的rxkB/s和txkB/s之和峰值仅约10MB/s（约80Mbps），但`%ifutil`（接口利用率）显示接近100%。3. ethtool显示主备节点的网卡均为1000Mb/s，全双工（Full），自协商（Auto-negotiation）开启。初步怀疑网络链路存在瓶颈。

**考虑的假设**: C5-RC-02, C5-RC-01, C5-RC-04
**排除的假设**: C5-RC-02：检查主库WAL生成速率（`pg_stat_wal`）和业务负载，未发现突增。C5-RC-01：确认近期无数据迁移或大量ETL任务占用网络。

### 根因确认 [T+30m]

DBA联系网络管理员，检查连接主备节点的交换机端口配置。发现交换机对应端口被管理员出于“管理目的”手动配置为100Mbps、半双工（Half-duplex）模式，而主备服务器网卡通过自协商期望的是1Gbps全双工。这种不匹配导致双工模式冲突。

**确认根因**: C5-RC-04
**证据**: 1. 交换机CLI显示端口配置：`speed 100`， `duplex half`。2. 在主库服务器上使用`ethtool -S eth0 | grep -E '(collisions|rx_crc_errors|rx_frame_errors)'`，发现collisions（冲突）计数异常高且持续增长，这是半双工模式的典型特征。3. 将交换机端口改为自协商（`speed auto`， `duplex auto`）后，collisions计数停止增长，sar显示的吞吐量立即提升至接近千兆水平，复制延迟开始快速下降。

### 修复措施

将连接数据库主备节点的交换机端口配置从手动100Mbps半双工修改为自动协商（Auto-negotiation）模式，与服务器网卡设置保持一致。

**修复操作**:

- 1. 在网络设备CLI执行：`interface GigabitEthernet 0/24`， `speed auto`， `duplex auto`。
- 2. 观察主备复制延迟，确认延迟开始下降并最终稳定在毫秒级。
- 3. 将网络设备配置规范纳入变更审核流程，禁止手动设置与服务器能力不匹配的端口参数。
