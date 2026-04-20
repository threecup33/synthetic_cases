# 主备复制延迟持续升高，根因为网络带宽不足

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `E1-RC-01_EP-REP_L3` |
| 生成模式 | direct |
| 根因 | E1-RC-01 — 网络带宽不足致同步延迟 |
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
  - `wal_sender_timeout` = `60s`
  - `replconninfo1` = `localhost=192.168.1.10 localport=5432 remotehost=192.168.1.11 remoteport=5432`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| E1-RC-01 | RC | 网络带宽不足致同步延迟 | root_cause |
| OB-032 | OB | 网络带宽使用率接近上限 | intermediate |
| OB-033 | OB | 网络设备丢包率上升 | intermediate |
| OB-035 | OB | WAL sender进程断开 | intermediate |
| OB-025 | OB | WAL目录大小异常增长 | intermediate |
| OB-034 | OB | 主备复制延迟持续升高 | surface |

### 因果边

- **E1-RC-01** → **OB-032**: 主备节点间网络带宽不足，导致WAL数据传输速率受限，网络接口带宽使用率持续饱和。
- **OB-032** → **OB-033**: 网络带宽饱和导致数据包在交换机/网卡缓冲区排队，队列满后引发丢包，网络设备丢包率上升。
- **OB-033** → **OB-035**: 网络丢包导致TCP重传超时，主库的WAL sender进程与备库的WAL receiver进程之间的TCP连接不稳定，频繁断开重连。
- **OB-035** → **OB-025**: WAL sender进程频繁断开重连期间，已生成的WAL日志无法持续发送给备库，在主库的pg_xlog/pg_wal目录下持续堆积，导致目录大小异常增长。
- **OB-025** → **OB-034**: 主库WAL日志堆积，备库接收和回放的LSN位置（replay_lsn）与主库当前LSN位置（sent_lsn）之间的差距持续拉大，表现为复制延迟持续升高。

## 误导假设

### 假设 1: E1-RC-02 — 备库I/O能力不足（apply lag）

- 支持该假设的 OB: OB-034
- 排除证据: 通过gsql连接备库，查询dbe_perf.replay_stat视图，发现replay_lag_time（回放延迟时间）远小于receive_lag_time（接收延迟时间）。同时，使用iostat检查备库磁盘I/O，发现磁盘utilization和await值均处于正常水平，排除了备库I/O瓶颈导致apply lag的可能性。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发告警，显示主备复制延迟（replication lag）持续升高，已超过10分钟，且延迟曲线呈线性增长趋势。

**观察到的现象**: OB-034

### 排查过程 [T+5m]

DBA首先登录主库，检查复制状态和WAL发送情况。

**观察到的现象**: OB-035, OB-025

**执行的命令**:

```sql
gsql -p 5432 -d postgres -c "SELECT pid, state, sent_location, write_location, flush_location, replay_location FROM pg_stat_get_wal_senders();"
```

```sql
gsql -p 5432 -d postgres -c "SELECT * FROM dbe_perf.replication_slots;"
```

```sql
du -sh /gaussdb/data/db1/pg_xlog/
```

**关键发现**: 发现主库WAL sender进程状态在‘startup’和‘streaming’间频繁切换，sent_location增长缓慢。pg_xlog目录大小已达50GB，远超正常水平。

**考虑的假设**: E1-RC-02, E1-RC-01
**排除的假设**: E1-RC-02 (通过检查备库I/O和回放状态排除)

### 根因确认 [T+20m]

排除备库I/O问题后，怀疑网络问题。检查主备节点间的网络状况。

**确认根因**: E1-RC-01
**证据**: 在主库节点执行 `sar -n DEV 1 10`，发现主备互联网卡（eth1）的rxkB/s和txkB/s持续接近1Gbps（网卡上限），且`rxdrop/s`和`txdrop/s`有计数。在备库节点执行 `ping -f -c 1000 192.168.1.10`，发现有约2%的丢包率。结合网络监控历史数据，发现告警前业务进行了大规模数据迁移，占用了大量跨节点带宽，导致主备同步带宽不足。

### 修复措施

临时限制数据迁移任务的带宽，并规划扩容主备间网络带宽。

**修复操作**:

- 与业务方协调，将正在进行的大数据迁移任务限速至500Mbps。
- 监控复制延迟，确认延迟开始下降并恢复稳定。
- 提交网络扩容工单，将主备间链路从1Gbps升级至10Gbps。
