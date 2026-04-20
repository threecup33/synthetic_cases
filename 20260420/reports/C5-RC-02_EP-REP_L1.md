# 批量数据归档致网络带宽饱和引发主备复制延迟

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `C5-RC-02_EP-REP_L1` |
| 生成模式 | direct |
| 根因 | C5-RC-02 — 主备同步数据量突增 |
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
  - `max_wal_senders` = `8`
  - `wal_sender_timeout` = `60s`
  - `replication_type` = `1`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| C5-RC-02 | RC | 主备同步数据量突增 | root_cause |
| OB-032 | OB | 网络带宽使用率接近上限 | intermediate |
| OB-034 | OB | 主备复制延迟持续升高 | surface |

### 因果边

- **C5-RC-02** → **OB-032**: 业务执行大批量数据更新操作（如历史数据归档、批量ETL），产生大量WAL日志。主库WAL sender进程需要将这些WAL数据通过网络发送给备库，导致主备同步网络流量激增，迅速接近物理网络带宽上限。
- **OB-032** → **OB-034**: 网络带宽被主备同步流量占满，导致WAL数据包在发送队列中积压，无法及时传输到备库。备库的WAL receiver进程接收数据速率下降，replay_lsn与主库sent_lsn之间的差距持续拉大，表现为复制延迟持续升高。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发告警，显示主备复制延迟（replay_lag）持续升高，已超过5分钟，且延迟曲线呈线性增长趋势。

**观察到的现象**: OB-034

### 排查过程 [T+5m]

DBA登录主库，首先检查复制状态和备库健康状况，排除备库自身I/O或CPU瓶颈。

**观察到的现象**: OB-034

**执行的命令**:

```sql
gsql -d postgres -c "SELECT pid, application_name, client_addr, state, sent_lsn, write_lsn, flush_lsn, replay_lsn, sync_state FROM pg_stat_replication;"
```

```sql
gsql -d postgres -c "SELECT pg_current_wal_lsn();"
```

```sql
ssh standby_node "sar -n DEV 1 5"
```

**关键发现**: pg_stat_replication显示备库状态为'streaming'，但sent_lsn与replay_lsn差距持续扩大。备库节点网络接口（eth0）的rxkB/s（接收速率）接近1Gbps链路极限，而txkB/s（发送速率）很低，表明备库正在全力接收数据。备库CPU和磁盘I/O使用率正常。

**考虑的假设**: E1-RC-02, E1-RC-03
**排除的假设**: E1-RC-02：备库I/O能力不足（apply lag）被排除，因为备库磁盘await和%util指标正常，且replay进程CPU占用不高。, E1-RC-03：大事务致WAL日志量突增被部分考虑，但需要进一步确认流量来源。

### 根因确认 [T+15m]

进一步排查主库网络流量和产生WAL的源头，定位到具体的业务操作。

**确认根因**: C5-RC-02
**证据**: 在主库执行 `sar -n DEV 1 5` 发现eth0的txkB/s（发送速率）同样接近1Gbps上限。查询 `dbe_perf.session_stat` 和 `pg_stat_activity`，发现存在一个长时间运行的会话，正在执行 `UPDATE large_table SET status='archived' WHERE create_time < '2023-01-01'`，该表有数亿行数据。同时，查询 `SELECT pg_stat_get_wal_senders() ` 显示WAL sender进程的发送速率极高。结合主备库网络出口带宽均饱和的现象，确认根因为该批量更新操作产生海量WAL，主备同步数据量突增，耗尽了主备间1Gbps的网络带宽，导致复制数据包传输排队，延迟持续增长。

### 修复措施

临时限制业务流量并优化同步操作，长期规划网络扩容或调整业务模式。

**修复操作**:

- 1. 与应用方协调，暂停或拆分该批量更新任务，改为分批次小批量执行。
- 2. 在业务低峰期执行此类大批量数据操作。
- 3. 建议运维团队评估并升级主备间网络链路至更高带宽（如10Gbps）。
- 4. 监控告警规则中增加对主备网络接口带宽使用率的监控。
