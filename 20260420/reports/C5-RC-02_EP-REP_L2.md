# 主备网络带宽饱和导致复制延迟持续升高

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `C5-RC-02_EP-REP_L2` |
| 生成模式 | direct |
| 根因 | C5-RC-02 — 主备同步数据量突增 |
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
  - `max_wal_senders` = `8`
  - `synchronous_commit` = `on`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| C5-RC-02 | RC | 主备同步数据量突增 | root_cause |
| OB-032 | OB | 网络带宽使用率接近上限 | intermediate |
| OB-033 | OB | 网络设备丢包率上升 | intermediate |
| OB-034 | OB | 主备复制延迟持续升高 | surface |

### 因果边

- **C5-RC-02** → **OB-032**: 主库执行大批量数据导入或更新，产生海量WAL日志，导致WAL sender进程向备库发送WAL数据所需的网络流量激增，迅速占满主备间网络链路带宽。
- **OB-032** → **OB-033**: 网络带宽持续饱和导致网络设备（如交换机）的缓冲区溢出，进而引发数据包丢失。丢包触发TCP重传，进一步加剧网络拥塞和延迟。
- **OB-033** → **OB-034**: 网络丢包和重传导致WAL数据从主库到备库的传输效率急剧下降。备库的WAL receiver进程接收WAL日志的速度远低于主库产生的速度，导致备库的replay_lsn与主库的sent_lsn之间的差距（复制延迟）持续扩大。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发告警，显示主备复制延迟（replication lag）持续升高，已超过10分钟，且延迟值仍在不断增长。告警级别从Warning升级为Critical。

**观察到的现象**: OB-034

### 排查过程 [T+5m]

DBA登录主库，首先检查复制状态和WAL发送进程。

**观察到的现象**: OB-034

**执行的命令**:

```sql
gsql -d postgres -c "SELECT pid, application_name, client_addr, state, sent_lsn, write_lsn, flush_lsn, replay_lsn, sync_state, sync_priority FROM pg_stat_replication;"
```

```sql
gsql -d postgres -c "SELECT pg_current_wal_lsn();"
```

```sql
gsql -d postgres -c "SELECT pg_wal_lsn_diff(pg_current_wal_lsn(), replay_lsn) AS replication_lag_bytes FROM pg_stat_replication;"
```

**关键发现**: pg_stat_replication显示备库的replay_lsn严重落后于主库的sent_lsn，延迟字节数已达数十GB且仍在快速增加。WAL sender进程状态为‘streaming’，未断开。

**考虑的假设**: E1-RC-02, E1-RC-03, C5-RC-02
**排除的假设**: E1-RC-02：备库I/O能力不足。检查备库节点系统监控，发现磁盘I/O利用率、iowait和磁盘队列长度均正常，排除备库本地I/O瓶颈。, E1-RC-03：大事务致WAL日志量突增。检查主库当前活动事务（`SELECT * FROM pg_stat_activity WHERE state != 'idle'`）和WAL生成速率（`SELECT pg_walfile_name(pg_current_wal_lsn()), pg_size_pretty(pg_wal_lsn_diff(pg_current_wal_lsn(), '0/0'));` 结合历史监控），确认近期有大规模数据迁移任务，WAL生成速率异常高，此假设待进一步验证。

### 根因确认 [T+15m]

怀疑网络带宽成为瓶颈。DBA协调系统管理员检查主备节点间的网络状态。

**确认根因**: C5-RC-02
**证据**: 1. 系统管理员反馈，在主备节点间的网络链路上观测到持续超过95%的带宽利用率（OB-032）。2. 网络设备监控同时显示该链路的丢包率显著上升（OB-033）。3. 结合主库侧查到的WAL生成速率激增（由大规模`INSERT INTO ... SELECT * FROM`迁移任务导致），确认根因为‘主备同步数据量突增’（C5-RC-02），超出了网络链路的承载能力，引发拥塞丢包，最终导致复制延迟。

### 修复措施

临时限制数据迁移任务的并发度或分批执行，降低单位时间内的WAL生成量。长期规划升级主备间网络带宽或调整业务节奏。

**修复操作**:

- 1. 与业务方沟通，立即暂停正在进行的大规模数据迁移任务。
- 2. 调整迁移脚本，改为分批次、低并发执行，控制WAL日志产生速率。
- 3. 观察网络带宽利用率和复制延迟，确认延迟开始下降并逐渐恢复正常。
- 4. 制定网络扩容方案，并评估将大流量数据操作安排在业务低峰期的可行性。
