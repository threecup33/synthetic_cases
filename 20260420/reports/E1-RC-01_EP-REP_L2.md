# 主备网络带宽饱和导致复制延迟持续升高

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `E1-RC-01_EP-REP_L2` |
| 生成模式 | direct |
| 根因 | E1-RC-01 — 网络带宽不足致同步延迟 |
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
  - `wal_sender_timeout` = `60s`
  - `replconninfo1` = `localhost=192.168.1.10 localport=5432 remotehost=192.168.1.11 remoteport=5432`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| E1-RC-01 | RC | 网络带宽不足致同步延迟 | root_cause |
| OB-032 | OB | 网络带宽使用率接近上限 | intermediate |
| OB-035 | OB | WAL sender进程断开 | intermediate |
| OB-034 | OB | 主备复制延迟持续升高 | surface |

### 因果边

- **E1-RC-01** → **OB-032**: 主库与备库之间的网络链路带宽有限，当主库产生WAL日志的速率超过网络链路的传输能力时，网络接口的带宽使用率会持续接近或达到上限。
- **OB-032** → **OB-035**: 网络带宽饱和导致WAL发送进程（WAL sender）向备库发送数据包时出现拥塞、丢包或超时。当TCP重传或连接超时达到阈值后，主库的WAL sender进程会因网络问题而断开与备库的连接。
- **OB-035** → **OB-034**: WAL sender进程断开后，主备复制链路中断。虽然进程会自动重连，但在断开期间，主库产生的WAL日志无法发送到备库，导致备库的replay_lsn与主库的sent_lsn之间的差距（复制延迟）持续增大。即使重连成功，也需要追赶积压的WAL，延迟在短时间内无法消除。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发告警，显示主备复制延迟（replay lag）持续升高，已超过10分钟，且延迟值仍在增长。告警信息显示备库的replay_lsn落后主库sent_lsn超过1GB。

**观察到的现象**: OB-034

### 排查过程 [T+5m]

DBA登录主库，检查复制状态和WAL发送进程。首先通过gsql连接到主库，查询pg_stat_replication视图，发现state字段间歇性在'startup'和'catchup'之间切换，且sent_lsn与flush_lsn差值巨大。同时，在pg_log中发现有WAL sender进程断开并重连的日志。

**观察到的现象**: OB-034, OB-035

**执行的命令**:

```sql
gsql -d postgres -p 5432 -c "SELECT pid, application_name, client_addr, state, sent_lsn, write_lsn, flush_lsn, replay_lsn, write_lag, flush_lag, replay_lag FROM pg_stat_replication;"
```

```sql
tail -100 /gaussdb/data/db1/pg_log/postgresql-2024-*.log | grep -E '(sender|disconnected|timeout)'
```

**关键发现**: pg_stat_replication显示复制状态不稳定，replay_lag持续增长。日志中频繁出现 'FATAL: terminating wal sender process due to replication timeout' 和 'LOG: started streaming WAL from primary' 的交替记录，表明WAL sender进程（OB-035）在频繁断开重连。

**考虑的假设**: E1-RC-02, E1-RC-03, E1-RC-01
**排除的假设**: E1-RC-02（备库I/O能力不足）：检查备库的磁盘I/O使用率（iostat）和WAL回放进程状态（gsql查询pg_stat_wal_receiver），发现备库I/O空闲，回放进程等待接收数据，排除备库自身性能问题。, E1-RC-03（大事务致WAL日志量突增）：检查主库当前活动事务（SELECT * FROM pg_stat_activity WHERE state='active'）和WAL生成速率（SELECT pg_current_wal_lsn(), pg_wal_lsn_diff(pg_current_wal_lsn(), '0/0')/1024/1024 as total_mb; 间隔采样），未发现异常大的事务，WAL生成速率平稳，排除此原因。

### 根因确认 [T+15m]

怀疑网络问题。在主库服务器上，使用系统工具检查主备节点间网络链路的带宽使用情况。发现主库网卡（eth0，IP 192.168.1.10）的出口带宽持续在950Mbps左右，接近1Gbps的物理上限。同时，使用ping和traceroute测试到备库IP（192.168.1.11）的延迟和丢包，发现延迟有抖动。结合之前观察到的WAL sender频繁超时断开，确认网络带宽是瓶颈。

**确认根因**: E1-RC-01
**证据**: 1. 主库服务器执行 `sar -n DEV 1 10` 和 `ifstat -i eth0 1`，显示网卡eth0的txkB/s持续高位，换算后带宽使用率>95%。2. 网络监控平台历史图表显示，在复制延迟开始增长的时间点，主备间链路的带宽利用率从平时的30%陡增至95%以上并维持。3. WAL sender超时日志的时间点与网络带宽峰值时间点吻合。这证实了网络带宽不足（OB-032）是导致WAL发送进程断开（OB-035）进而引发复制延迟（OB-034）的根本原因。

### 修复措施

临时增加网络带宽并优化WAL传输。长期规划网络扩容。

**修复操作**:

- 【临时】与网络团队协调，临时将主备数据库服务器的网络链路从1Gbps升级到10Gbps（或启用链路聚合）。
- 【配置】在确认网络升级后，观察复制延迟是否开始下降并恢复正常。
- 【优化】评估并调整 `wal_sender_timeout` 和 `replconninfo` 中的 `synchronous_standby_names` 相关参数，在带宽受限场景下提供更宽松的超时容限（此操作需谨慎，避免掩盖问题）。
- 【监控】加强主备网络链路带宽的监控告警，设定阈值（如80%）。
