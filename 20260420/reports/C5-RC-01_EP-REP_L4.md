# 数据迁移与大事务叠加导致主备复制延迟告警

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `C5-RC-01_EP-REP_L4` |
| 生成模式 | direct |
| 根因 | C5-RC-01 — 大量数据复制/迁移占用带宽 |
| 表象入口 | OB-034 — 主备复制延迟持续升高 |
| 入口组 | EP-REP |
| 复杂度等级 | L3 (score=11) |
| 链路深度 | 5 |
| 涉及 OB 数 | 7 |
| 误导假设数 | 2 |
| 根因汇聚数 | 2 |

## 环境信息

- 集群类型: 主备
- 节点数: 2
- 数据库版本: openGauss 5.0.0
- 关键配置:
  - `wal_sender_timeout` = `60s`
  - `replication_type` = `同步`
  - `max_connections` = `500`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| C5-RC-01 | RC | 大量数据复制/迁移占用带宽 | root_cause |
| E1-RC-03 | RC | 大事务致WAL日志量突增 | root_cause |
| OB-032 | OB | 网络带宽使用率接近上限 | intermediate |
| OB-033 | OB | 网络设备丢包率上升 | intermediate |
| OB-035 | OB | WAL sender进程断开 | intermediate |
| OB-038 | OB | 逻辑复制槽积压 | intermediate |
| OB-025 | OB | WAL目录大小异常增长 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | intermediate |
| OB-034 | OB | 主备复制延迟持续升高 | surface |

### 因果边

- **C5-RC-01** → **OB-032**: 跨数据中心的数据迁移任务启动，持续从主库拉取大量数据，占用了主备同步链路的物理带宽，导致网络带宽使用率持续接近接口上限。
- **E1-RC-03** → **OB-025**: 应用执行了一个未分批次的大批量UPDATE事务，产生了海量的WAL日志，导致pg_xlog目录大小在短时间内急剧增长。
- **OB-032** → **OB-033**: 网络链路带宽被数据迁移流量占满，导致主备同步的WAL传输数据包在队列中积压、延迟，部分数据包因超时或缓冲区满被网络设备丢弃，丢包率上升。
- **OB-033** → **OB-035**: 网络丢包导致TCP重传，WAL sender进程发送WAL数据时频繁超时，最终触发了复制连接的超时机制（wal_sender_timeout），导致WAL sender进程与备库的连接断开。
- **OB-025** → **OB-038**: 大事务产生的WAL日志量巨大，超过了逻辑复制槽的消费速度，导致逻辑复制槽的restart_lsn与当前flush_lsn差距持续拉大，复制槽积压。
- **OB-035** → **OB-034**: WAL sender进程断开后，主备复制链路中断，备库无法接收新的WAL日志，导致备库的replay_lsn与主库的sent_lsn差距（即复制延迟）开始持续增大。
- **OB-038** → **OB-004**: 逻辑复制槽积压，导致依赖于该复制槽的下游消费进程（如ETL）查询`pg_replication_slots`视图时，计算延迟的SQL因需要扫描大量WAL位置信息而变慢，表现为查询响应时间升高。
- **OB-004** → **OB-034**: 监控系统定期执行查询复制延迟的SQL（如`select pg_last_wal_replay_lsn(), pg_current_wal_flush_lsn()`），该查询因系统负载和网络问题响应变慢，加剧了从监控视角观察到的“复制延迟持续升高”的现象，形成了负面循环感知。

## 误导假设

### 假设 1: C5-RC-02 — 主备同步数据量突增

- 支持该假设的 OB: OB-034, OB-025
- 排除证据: 通过查询`pg_stat_replication`和`pg_current_wal_lsn()`，计算单位时间内主库产生的WAL量与通过网络发送的WAL量，发现发送速率稳定且未超过历史基线。同时，检查`pg_stat_database`发现`xact_commit`速率正常，排除了业务事务激增导致同步数据量突增的可能。

### 假设 2: C5-RC-03 — 业务查询返回超大结果集

- 支持该假设的 OB: OB-032, OB-004
- 排除证据: 使用`gsql`连接数据库，查询`dbe_perf.session_history`或`pg_stat_activity`，过滤`state='active'`的会话，检查其当前执行语句。未发现执行`SELECT * FROM huge_table`这类可能返回超大结果集的查询。同时，在备库网络出口抓包分析，大流量均为TCP重传和迁移工具的数据包，并非简单的SQL结果集传输。

## 诊断过程

### 告警触发 [T+0m]

监控平台触发“主备复制延迟持续超过300秒”的告警。DBA登录运维平台，确认告警对象为主库`primary-node1`与备库`standby-node1`之间的物理复制延迟。

**观察到的现象**: OB-034

### 排查过程 [T+5m]

DBA首先登录主库，检查复制状态和系统负载。

**观察到的现象**: OB-035, OB-025

**执行的命令**:

```sql
gsql -d postgres -c "SELECT pid, application_name, client_addr, state, sync_state, write_lag, flush_lag, replay_lag FROM pg_stat_replication;"
```

```sql
gsql -d postgres -c "SELECT pg_current_wal_lsn(), pg_wal_lsn_diff(pg_current_wal_lsn(), replay_lsn) AS delay_bytes FROM pg_stat_replication;"
```

**关键发现**: `pg_stat_replication`中备库的连接状态`state`从`streaming`变为`startup`，随后消失又重现，`replay_lag`显示为NULL或异常值。同时发现`pg_xlog`目录使用率在快速上涨。

**考虑的假设**: C5-RC-02, E1-RC-03
**排除的假设**: C5-RC-02 (通过计算WAL生成与发送速率排除)

### 排查过程 [T+20m]

怀疑网络或备库问题。检查备库`pg_log`日志，并排查主备节点网络状况。同时，检查是否有异常数据操作。

**观察到的现象**: OB-033, OB-038, OB-032

**执行的命令**:

```sql
ssh standby-node1 "tail -f /var/log/gaussdb/pg_log/postgresql-$(date +%Y-%m-%d).log"
```

```sql
ping -c 100 primary-node1 | grep loss
```

```sql
gsql -d postgres -c "SELECT slot_name, active, restart_lsn, confirmed_flush_lsn, pg_wal_lsn_diff(confirmed_flush_lsn, restart_lsn) AS lag_size FROM pg_replication_slots;"
```

**关键发现**: 备库日志显示频繁出现“FATAL: could not receive data from WAL stream: Connection timed out”。主备间ping测试有5%的丢包率。同时发现一个逻辑复制槽`slot_etl`的`lag_size`巨大且不断增长。主库上通过`iftop`或`nethogs`发现，存在一个非数据库端口的持续高带宽连接，流向另一个数据中心。

**考虑的假设**: C5-RC-01, C5-RC-03, A2-RC-03
**排除的假设**: C5-RC-03 (通过检查活跃会话和抓包分析排除), A2-RC-03 (网络是拥塞而非中断，CM未报DN下线)

### 根因确认 [T+40m]

综合各项证据，定位根因。

**确认根因**: C5-RC-01, E1-RC-03
**证据**: 1. 网络工具确认存在持续的、高带宽的数据迁移流（C5-RC-01），与主备复制共用物理网卡，导致带宽争抢和丢包。2. 查询`pg_stat_activity`历史视图，发现一个已结束的长事务，其`query`为大批量UPDATE。结合`pg_xlog`目录增长的时间点与WAL LSN跳跃，确认该大事务产生了海量WAL（E1-RC-03）。两个因素叠加：大事务产生大量WAL需同步，而迁移任务占满带宽导致同步效率极低，最终引发复制中断和延迟。

### 修复措施

采取临时限流和优化业务操作。

**修复操作**:

- 1. 与业务方协调，临时暂停跨数据中心的数据迁移任务。
- 2. 在数据库层面，使用`gsql`指导应用将大批量UPDATE修改为分批次提交（例如使用LIMIT和循环）。
- 3. 为避免未来冲突，规划将数据迁移任务调度至业务低峰期，并与网络团队协商为数据库复制流量配置独立的VLAN或QoS策略保证带宽。
- 4. 重启备库的WAL receiver进程（`gs_ctl restart -D /path/to/data -m fast`）以恢复复制流。
