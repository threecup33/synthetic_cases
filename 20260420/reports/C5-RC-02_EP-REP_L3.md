# 主库批量更新致网络带宽饱和引发主备复制延迟

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `C5-RC-02_EP-REP_L3` |
| 生成模式 | direct |
| 根因 | C5-RC-02 — 主备同步数据量突增 |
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
  - `max_wal_senders` = `8`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| C5-RC-02 | RC | 主备同步数据量突增 | root_cause |
| OB-032 | OB | 网络带宽使用率接近上限 | intermediate |
| OB-033 | OB | 网络设备丢包率上升 | intermediate |
| OB-035 | OB | WAL sender进程断开 | intermediate |
| OB-036 | OB | 备库replay_lsn落后于sent_lsn | intermediate |
| OB-034 | OB | 主备复制延迟持续升高 | surface |

### 因果边

- **C5-RC-02** → **OB-032**: 主库执行大批量数据更新（如历史数据清理、批量导入），产生大量WAL日志，通过网络传输至备库，导致主备间网络带宽使用率急剧上升。
- **OB-032** → **OB-033**: 网络带宽持续饱和，导致网络设备（如交换机）的缓冲区溢出，进而引发数据包丢失，表现为丢包率上升。
- **OB-033** → **OB-035**: 网络丢包导致主库的WAL sender进程与备库的WAL receiver进程之间的TCP连接不稳定，重传超时，最终导致WAL sender进程连接断开。
- **OB-035** → **OB-036**: WAL sender进程断开后，主备复制链路中断，备库无法接收新的WAL日志，导致备库的replay_lsn（已回放位置）停滞，而主库的sent_lsn（已发送位置）持续增长，两者差距拉大。
- **OB-036** → **OB-034**: replay_lsn与sent_lsn的差距持续拉大，直接表现为监控系统采集到的复制延迟（replay_lag）指标持续升高。

## 误导假设

### 假设 1: C5-RC-01 — 大量数据复制/迁移占用带宽

- 支持该假设的 OB: OB-032
- 排除证据: 通过检查主库 `pg_stat_activity` 和 `dbe_perf.statement` 视图，未发现 `gs_dump`、`gs_basebackup` 或跨库数据迁移等工具发起的长时间运行的会话。同时，检查操作系统进程（`ps aux | grep -E '(gs_dump|gs_basebackup|gs_restore)'`）也未发现相关活动。网络带宽占用与业务数据更新操作的时间点完全吻合，而非独立的备份/迁移任务。

## 诊断过程

### 告警触发 [T+0m]

监控平台触发告警，显示主备集群间的复制延迟（replay_lag）持续升高，已超过5分钟阈值。告警级别为严重。

**观察到的现象**: OB-034

### 排查过程 [T+5m]

DBA登录主库，首先检查复制状态。使用gsql连接主库，查询复制槽和发送进程状态。发现WAL sender进程状态异常。同时，检查备库回放状态，确认延迟在持续增长。初步怀疑网络或备库回放能力问题。

**观察到的现象**: OB-035, OB-036

**执行的命令**:

```sql
gsql -d postgres -c "SELECT pid, state, sent_location, write_location, flush_location, replay_location FROM pg_stat_get_wal_senders();"
```

```sql
gsql -h 192.168.1.11 -d postgres -c "SELECT pg_last_xlog_replay_location();"
```

```sql
gsql -d postgres -c "SELECT slot_name, active, restart_lsn FROM pg_replication_slots;"
```

**关键发现**: 主库查询显示，WAL sender进程的state为`startup`或短暂出现后消失，sent_location远大于备库的replay_location。备库查询显示回放位置长时间未变化。pg_replication_slots显示物理复制槽active为f。

**考虑的假设**: C5-RC-01, E1-RC-02, C5-RC-02
**排除的假设**: C5-RC-01 — 排查未发现任何备份或数据迁移任务在运行。

### 根因确认 [T+15m]

进一步排查网络和主库负载。在数据库服务器上使用系统命令检查网络状况和数据库产生WAL的速率。发现主库网络出口带宽持续接近1Gbps上限，且丢包率显著上升。同时，检查主库WAL生成速率异常高，与一个正在运行的大批量UPDATE操作吻合。

**确认根因**: C5-RC-02
**证据**: 1. 主库执行 `gsql -d postgres -c \"SELECT pg_current_xlog_location(), pg_xlogfile_name(pg_current_xlog_location());\"` 间隔1分钟，计算WAL生成速率超过200MB/s。2. 操作系统执行 `sar -n DEV 1` 和 `netstat -s | grep -i 'retrans'`，显示主备网卡（eth0）发送带宽持续>900Mbps，TCP重传报文段数急剧增加。3. 查询 `dbe_perf.statement` 发现一个长时间运行的UPDATE语句正在更新上千万行历史数据：`UPDATE large_table SET status='archived' WHERE create_time < '2023-01-01';`。此操作产生了海量WAL日志。

### 修复措施

临时暂停产生大量WAL的业务操作，优化该操作以减少单次事务影响，并评估网络升级需求。

**修复操作**:

- 与应用团队协调，在业务低峰期终止了该批量UPDATE操作（通过 `pg_terminate_backend(pid)`）。
- 建议业务将大批量更新拆分为小批量（如每次更新10万行），并增加间隔，以控制WAL生成速率。
- 监控网络带宽使用恢复正常，WAL sender进程自动重连，复制延迟逐渐收敛。
- 制定计划，将主备间网络链路从1Gbps升级至10Gbps，以应对未来可能的数据同步峰值。
