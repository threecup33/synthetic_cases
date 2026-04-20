# 网络端口半双工配置错误导致主备复制延迟持续升高

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `C5-RC-04_EP-REP_L2` |
| 生成模式 | direct |
| 根因 | C5-RC-04 — 网络设备配置不当（限速/双工） |
| 表象入口 | OB-034 — 主备复制延迟持续升高 |
| 入口组 | EP-REP |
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
  - `wal_sender_timeout` = `6s`
  - `replconninfo1` = `localhost=192.168.1.10 localport=5432 remotehost=192.168.1.11 remoteport=5432`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| C5-RC-04 | RC | 网络设备配置不当（限速/双工） | root_cause |
| OB-032 | OB | 网络带宽使用率接近上限 | intermediate |
| OB-033 | OB | 网络设备丢包率上升 | intermediate |
| OB-034 | OB | 主备复制延迟持续升高 | surface |

### 因果边

- **C5-RC-04** → **OB-032**: 网络交换机端口被错误地配置为100Mbps半双工模式，远低于物理链路1Gbps的承载能力，导致有效可用带宽被限制在远低于物理上限的水平，网络流量极易达到配置上限。
- **OB-032** → **OB-033**: 由于端口被限制在半双工模式，当主备库同时有数据包发送时（如心跳包、WAL数据包、确认包），会发生冲突和碰撞，导致数据包被丢弃，网络设备丢包率显著上升。
- **OB-033** → **OB-034**: WAL sender进程发送的WAL日志数据包因网络丢包而需要重传，同时半双工模式下的冲突也增加了数据传输延迟，导致备库接收和回放WAL的速度远低于主库生成的速度，复制延迟持续累积升高。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发告警，显示备库的复制延迟（replay_lag）持续升高，已超过10分钟，且延迟曲线呈线性增长趋势。告警来源为复制延迟监控项。

**观察到的现象**: OB-034

### 排查过程 [T+5m]

DBA登录主库，检查复制状态和WAL发送情况。首先确认主备复制链路状态，然后检查主库的WAL生成速率和网络发送情况。

**观察到的现象**: OB-034

**执行的命令**:

```sql
gsql -d postgres -c "SELECT pid, application_name, client_addr, state, sync_state, sent_lsn, write_lsn, replay_lsn, sync_priority, sync_state FROM pg_stat_replication;"
```

```sql
gsql -d postgres -c "SELECT pg_current_wal_lsn();"
```

```sql
gsql -d postgres -c "SELECT pg_stat_get_wal_senders();"
```

```sql
gsql -d postgres -c "SELECT * FROM dbe_perf.session_stat WHERE query LIKE '%sender%';"
```

**关键发现**: pg_stat_replication显示备库状态为'streaming'，但sent_lsn与replay_lsn的差距持续拉大。pg_stat_get_wal_senders显示WAL sender进程状态正常，但write_lsn和flush_lsn增长缓慢。未发现明显的锁等待或I/O瓶颈。初步怀疑网络或备库回放能力问题。

**考虑的假设**: E1-RC-02, E1-RC-03, C5-RC-02
**排除的假设**: E1-RC-02：检查备库磁盘I/O使用率（iostat）和CPU使用率，均处于低位，排除备库I/O能力不足。, E1-RC-03：检查主库近期无大事务（SELECT * FROM pg_stat_activity WHERE state='active' AND xact_start IS NOT NULL;），WAL生成速率平稳，排除大事务影响。, C5-RC-02：业务查询量平稳，无数据迁移任务，排除业务数据量突增。

### 根因确认 [T+25m]

将排查重点转向网络。首先在主库服务器上使用网络工具测试到备库的网络质量，发现异常。进而登录网络设备检查端口配置。

**确认根因**: C5-RC-04
**证据**: 1. 在主库执行 `ping -s 1472 -M do 192.168.1.11` 测试大包，偶现丢包和延迟抖动。2. 执行 `iperf3 -c 192.168.1.11` 进行带宽测试，结果显示带宽稳定在约95Mbps，远低于预期的1Gbps。3. 登录连接主备库的交换机，检查物理端口（GigabitEthernet 1/0/10 和 1/0/11）配置，发现端口模式被错误配置为 `speed 100` 和 `duplex half`。这正是导致有效带宽受限、半双工冲突丢包，进而引发WAL传输缓慢和复制延迟的根本原因。

### 修复措施

修正网络交换机端口的错误配置，恢复其应有的性能。

**修复操作**:

- 1. 在交换机配置模式下，将相关端口配置修改为 `speed auto` 和 `duplex auto`（或明确指定 `speed 1000` 和 `duplex full`）。
- 2. 修改后，再次使用 `iperf3` 测试，确认带宽恢复至接近1Gbps。
- 3. 观察 `pg_stat_replication`，确认 sent_lsn 与 replay_lsn 的差距开始缩小，复制延迟逐渐恢复为0。
