# 主备网络带宽不足导致复制延迟持续升高

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `E1-RC-01_EP-REP_L1` |
| 生成模式 | direct |
| 根因 | E1-RC-01 — 网络带宽不足致同步延迟 |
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
| E1-RC-01 | RC | 网络带宽不足致同步延迟 | root_cause |
| OB-035 | OB | WAL sender进程断开 | intermediate |
| OB-034 | OB | 主备复制延迟持续升高 | surface |

### 因果边

- **E1-RC-01** → **OB-035**: 主备节点间网络带宽不足，导致WAL sender进程无法及时将WAL日志发送到备库，TCP发送缓冲区积压，最终触发网络超时或连接重置，WAL sender进程频繁断开重连。
- **OB-035** → **OB-034**: WAL sender进程频繁断开重连，导致主库产生的WAL日志无法持续、稳定地传输到备库，备库的replay_lsn长时间停滞不前，与主库的sent_lsn差距（复制延迟）持续增大。

## 诊断过程

### 告警触发 [T+0m]

监控平台触发告警，显示主备复制延迟持续升高，已超过5分钟阈值。告警显示备库的replay_lsn与主库的flush_lsn差距从几MB迅速扩大到GB级别，且延迟曲线呈持续上升趋势。

**观察到的现象**: OB-034

### 排查过程 [T+5m]

DBA登录主库，首先检查主备复制状态和WAL发送进程。

**观察到的现象**: OB-035

**执行的命令**:

```sql
gsql -d postgres -c "SELECT pid, state, sent_location, write_location, flush_location, replay_location FROM pg_stat_get_wal_senders();"
```

```sql
gsql -d postgres -c "SELECT pg_current_wal_lsn();"
```

```sql
gsql -d postgres -c "SELECT * FROM dbe_perf.session_stat WHERE pid IN (SELECT pid FROM pg_stat_get_wal_senders());"
```

```sql
gsql -d postgres -c "SELECT * FROM pg_stat_replication;"
```

**关键发现**: 查询pg_stat_replication显示备库状态为‘async’，但sent_lsn与flush_lsn差距巨大。pg_stat_get_wal_senders视图显示WAL sender进程状态频繁在‘startup’和‘catchup’之间切换，且进程PID频繁变化，表明WAL sender进程在频繁重启。dbe_perf.session_stat显示进程断开前有大量网络发送等待。

**考虑的假设**: E1-RC-02, E1-RC-03, E1-RC-01
**排除的假设**: E1-RC-02（备库I/O能力不足）：检查备库节点磁盘I/O使用率（iostat）和WAL replay进程状态（gsql -d postgres -c \"SELECT * FROM pg_stat_wal_receiver;\"），发现磁盘util和await均正常，receiver进程运行正常但接收数据慢，排除备库自身I/O瓶颈。, E1-RC-03（大事务致WAL日志量突增）：检查主库近期WAL生成速率（SELECT * FROM dbe_perf.wal_stat_by_database;）和活跃事务大小（SELECT * FROM dbe_perf.transaction_stat;），未发现异常大的事务或WAL生成速率突增，排除大事务影响。

### 根因确认 [T+15m]

怀疑网络问题，在主备节点间进行网络质量测试，并检查系统网络监控。

**确认根因**: E1-RC-01
**证据**: 1. 使用iperf3测试主备间TCP带宽，发现实际带宽仅为10Mbps左右，远低于预期的千兆（1Gbps）带宽。2. 检查系统网络监控历史，发现在业务高峰时段，主备间网络链路有其他大量数据备份任务启动，占用了绝大部分带宽。3. 结合之前观察到的WAL sender进程频繁断开（OB-035），正是由于网络带宽不足导致TCP缓冲区满、传输超时所致。网络带宽成为WAL传输的瓶颈，直接导致了复制延迟（OB-034）。

### 修复措施

协调网络团队，对主备复制流量进行优先级保障或扩容带宽；临时调整业务备份时间，避开业务高峰。

**修复操作**:

- 联系网络团队，检查并修复导致带宽受限的网络设备策略（如限速策略）。
- 在业务低峰期，使用gs_basebackup重建备库以快速追平数据（需先确保网络畅通）。
- 监控网络带宽使用情况，确认复制延迟（OB-034）开始下降并恢复正常。
