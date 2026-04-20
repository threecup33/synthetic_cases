# 网络带宽争抢导致主备延迟，引发应用查询超时

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `E1-RC-01_EP-QRY_L1` |
| 生成模式 | direct |
| 根因 | E1-RC-01 — 网络带宽不足致同步延迟 |
| 表象入口 | OB-004 — 查询响应时间异常升高 |
| 入口组 | EP-QRY |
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
  - `replconninfo1` = `localhost=192.168.1.10 localport=5432 localheartbeatport=5433 remotehost=192.168.1.11 remoteport=5432 remoteheartbeatport=5433`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| E1-RC-01 | RC | 网络带宽不足致同步延迟 | root_cause |
| OB-034 | OB | 主备复制延迟持续升高 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | surface |

### 因果边

- **E1-RC-01** → **OB-034**: 主备节点间的网络带宽被其他应用大量占用，导致WAL日志传输速率远低于生成速率，备库接收和回放WAL的进度持续落后于主库，复制延迟不断增大。
- **OB-034** → **OB-004**: 由于主备复制延迟过高，应用通过读写分离中间件发起的只读查询被路由到严重滞后的备库，查询需要等待备库回放大量WAL后才能返回最新数据，导致响应时间从毫秒级飙升至数十秒。

## 诊断过程

### 告警触发 [T+0m]

业务应用反馈，通过读写分离中间件发起的只读查询响应时间从平时的10ms左右突然升高至30秒以上，大量查询超时，用户投诉激增。直接连接主库的写操作和查询正常。

**观察到的现象**: OB-004

### 排查过程 [T+5m]

DBA首先检查备库状态，确认其是否处于正常同步模式，并查看复制延迟情况。

**观察到的现象**: OB-034

**执行的命令**:

```sql
gsql -p 5432 -d postgres -c "SELECT pid, application_name, client_addr, state, sync_state, sent_lsn, write_lsn, flush_lsn, replay_lsn, write_lag, flush_lag, replay_lag FROM pg_stat_replication;"
```

```sql
gsql -p 5432 -d postgres -c "SELECT pg_current_wal_lsn();"
```

```sql
gsql -p 5433 -d postgres -c "SELECT pg_last_wal_receive_lsn(), pg_last_wal_replay_lsn(), pg_last_xact_replay_timestamp();"
```

**关键发现**: 主库pg_stat_replication视图显示，备库的replay_lsn严重落后于主库的sent_lsn，replay_lag持续增长，已超过5分钟。备库查询显示其回放位置与主库发送位置差距巨大。

**考虑的假设**: E1-RC-02, E1-RC-03, E1-RC-01
**排除的假设**: E1-RC-02 (备库I/O能力不足)：检查备库磁盘I/O使用率（iostat -x 1）和await指标，发现磁盘空闲且I/O等待很低，排除备库I/O瓶颈。, E1-RC-03 (大事务致WAL日志量突增)：检查主库近期WAL生成速率（SELECT pg_wal_lsn_diff(pg_current_wal_lsn(), '0/0') / (extract(epoch from now() - pg_postmaster_start_time())) as avg_wal_rate;），并与历史基线对比，未发现异常突增。

### 根因确认 [T+15m]

排除备库自身问题后，怀疑是网络传输环节存在瓶颈。进一步检查主备节点间的网络状况。

**确认根因**: E1-RC-01
**证据**: 在主库节点执行网络监控命令（sar -n DEV 1），发现连接备库的网卡（eth0）的rxkB/s和txkB/s均接近千兆网卡上限（约115MB/s）。同时，使用iftop命令发现该网卡存在大量非数据库复制的TCP流量（来自其他应用的数据备份任务），挤占了主备同步所需的带宽。这导致WAL日志传输速率受限，无法及时送达备库，复制延迟持续升高。

### 修复措施

协调网络团队和应用团队，临时暂停或限速占用带宽的非关键数据备份任务，为数据库主备同步释放带宽。同时，制定长期策略，将数据库同步流量规划到独立的物理网络或通过QoS进行带宽保障。

**修复操作**:

- 与运维团队沟通，紧急暂停了在同一网段运行的批量数据备份作业。
- 监控主库pg_stat_replication视图，确认replay_lag开始下降并逐渐恢复正常。
- 验证应用端只读查询的响应时间恢复至正常水平。
- 推动网络架构优化，将数据库集群部署到独立的VLAN中，并配置流量优先级。
