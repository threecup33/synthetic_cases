# 主备复制延迟因网络交换机端口双工模式配置错误导致

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `C5-RC-04_EP-REP_L3` |
| 生成模式 | direct |
| 根因 | C5-RC-04 — 网络设备配置不当（限速/双工） |
| 表象入口 | OB-034 — 主备复制延迟持续升高 |
| 入口组 | EP-REP |
| 复杂度等级 | L2 (score=7) |
| 链路深度 | 4 |
| 涉及 OB 数 | 5 |
| 误导假设数 | 1 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 主备
- 节点数: 2
- 数据库版本: openGauss 5.0.0
- 关键配置:
  - `synchronous_commit` = `on`
  - `wal_sender_timeout` = `60s`
  - `max_connections` = `1000`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| C5-RC-04 | RC | 网络设备配置不当（限速/双工） | root_cause |
| OB-032 | OB | 网络带宽使用率接近上限 | intermediate |
| OB-033 | OB | 网络设备丢包率上升 | intermediate |
| OB-035 | OB | WAL sender进程断开 | intermediate |
| OB-036 | OB | 备库replay_lsn落后于sent_lsn | intermediate |
| OB-034 | OB | 主备复制延迟持续升高 | surface |

### 因果边

- **C5-RC-04** → **OB-032**: 网络交换机端口被错误地配置为100Mbps半双工模式，而服务器网卡为1Gbps全双工。这种不匹配导致端口频繁进行冲突检测和重传，有效吞吐量远低于物理链路能力，使得网络带宽使用率在传输WAL数据时迅速达到配置上限。
- **OB-032** → **OB-033**: 由于端口模式不匹配导致的冲突和重传，在操作系统层面表现为网络丢包率上升。`ethtool`统计信息中的`collisions`和`rx_crc_errors`等计数器会显著增加。
- **OB-033** → **OB-035**: 持续的网络丢包导致主库的WAL sender进程与备库的WAL receiver进程之间的TCP连接不稳定。当丢包严重或重传超时时，TCP连接会中断，导致WAL sender进程报告连接断开并尝试重连，在`pg_log`中留下相关错误日志。
- **OB-035** → **OB-036**: WAL sender进程的频繁断开和重连，使得WAL日志流传输出现中断。备库在连接断开期间无法接收新的WAL数据，导致其回放位置（replay_lsn）持续落后于主库最后发送的位置（sent_lsn），差距不断拉大。
- **OB-036** → **OB-034**: 备库回放位置持续落后于主库发送位置，直接转化为可度量的复制延迟。通过`gsql`连接主库查询`pg_stat_replication`视图，可以看到`replay_lag`字段的值持续增长。

## 误导假设

### 假设 1: C5-RC-01 — 大量数据复制/迁移占用带宽

- 支持该假设的 OB: OB-032
- 排除证据: DBA通过在主库执行`SELECT pid, application_name, state, sent_lsn, write_lsn, flush_lsn, replay_lsn FROM pg_stat_replication;`确认只有正常的流复制连接，没有额外的`gs_basebackup`或逻辑复制进程。同时，使用`nethogs`或`iftop`工具实时监控主备间网络流量，发现峰值流量仅约12MB/s（约96Mbps），远未达到千兆物理网卡的瓶颈，但已接近错误配置的100Mbps上限，这排除了其他数据迁移任务占用带宽的可能性。

## 诊断过程

### 告警触发 [T+0m]

监控平台触发告警，显示生产环境GaussDB主备集群的复制延迟（replay_lag）持续升高，已超过5分钟阈值。告警信息显示延迟从几分钟前开始线性增长。

**观察到的现象**: OB-034

### 排查过程 [T+5m]

DBA登录主库节点，首先检查复制状态和数据库负载。

**观察到的现象**: OB-034, OB-035, OB-036

**执行的命令**:

```sql
gsql -d postgres -c "SELECT pid, application_name, client_addr, state, sync_state, sent_lsn, write_lsn, flush_lsn, replay_lsn, replay_lag FROM pg_stat_replication;"
```

```sql
gsql -d postgres -c "SELECT count(*) FROM pg_stat_activity WHERE state='active';"
```

```sql
top -b -n 1 | head -20
```

**关键发现**: 查询显示备库状态为`streaming`，但`replay_lag`字段显示延迟为8分钟且`replay_lsn`与`sent_lsn`差距很大。数据库活跃连接数正常（~50），CPU和内存使用率无异常。主库`pg_log`中发现间歇性出现`"WAL sender to standby timed out"`的警告日志。

**考虑的假设**: C5-RC-01, C5-RC-04, E1-RC-02
**排除的假设**: E1-RC-02：检查备库`iostat`，发现磁盘util和await均很低，I/O能力充足。

### 根因确认 [T+20m]

怀疑网络问题。首先排查是否有其他应用占用带宽（C5-RC-01）。排除该假设后，深入检查网络设备配置。

**确认根因**: C5-RC-04
**证据**: 1. 在主库使用`iftop -i eth0`观察主备IP间的流量，峰值约12MB/s，但流量图形显示不稳定，有频繁的微小中断。2. 在主库执行`ethtool eth0`，显示网卡为`Speed: 1000Mb/s, Duplex: Full`。3. 联系网络团队检查交换机对应端口配置，反馈显示该端口被误配置为`Speed: 100Mbps, Duplex: Half`。这种双工/速率不匹配是导致有效带宽低下、冲突重传（丢包）、进而引起WAL发送进程超时断开和复制延迟的根本原因。

### 修复措施

协调网络团队将交换机端口配置修改为`1000Mbps Full Duplex`（或`auto-negotiation`），与服务器网卡匹配。

**修复操作**:

- 网络团队登录交换机，将连接数据库主备节点的物理端口配置从`speed 100` `duplex half`修改为`speed 1000` `duplex full`。
- 修改后，在主备库分别执行`ethtool eth0`确认速率和双工模式已匹配。
- 观察`pg_stat_replication`，`replay_lag`开始稳步下降，直至恢复正常（毫秒级）。监控告警自动清除。
