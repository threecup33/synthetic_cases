# 跨数据中心数据迁移叠加网络双工模式不匹配导致带宽饱和与业务延迟

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `C5-RC-01_EP-NET_L4` |
| 生成模式 | direct |
| 根因 | C5-RC-01 — 大量数据复制/迁移占用带宽 |
| 表象入口 | OB-032 — 网络带宽使用率接近上限 |
| 入口组 | EP-NET |
| 复杂度等级 | L3 (score=11) |
| 链路深度 | 5 |
| 涉及 OB 数 | 7 |
| 误导假设数 | 2 |
| 根因汇聚数 | 2 |

## 环境信息

- 集群类型: 分布式
- 节点数: 6
- 数据库版本: GaussDB 6.0
- 关键配置:
  - `max_connections` = `1000`
  - `wal_sender_timeout` = `60s`
  - `replconninfo1` = `localhost=192.168.1.10 localport=5432 remotehost=192.168.2.10 remoteport=5432`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| C5-RC-01 | RC | 大量数据复制/迁移占用带宽 | root_cause |
| C5-RC-04 | RC | 网络设备配置不当（限速/双工） | root_cause |
| OB-004 | OB | 查询响应时间异常升高 | intermediate |
| OB-005 | OB | 语句长时间running无进展 | intermediate |
| OB-033 | OB | 网络设备丢包率上升 | intermediate |
| OB-034 | OB | 主备复制延迟持续升高 | intermediate |
| OB-035 | OB | WAL sender进程断开 | intermediate |
| OB-038 | OB | 逻辑复制槽积压 | intermediate |
| OB-032 | OB | 网络带宽使用率接近上限 | surface |

### 因果边

- **C5-RC-01** → **OB-034**: 跨数据中心的数据迁移任务持续产生大量WAL日志，主备同步需要通过网络传输这些WAL，占用了大量带宽，导致备库回放速度跟不上主库的WAL发送速度，复制延迟持续升高。
- **C5-RC-04** → **OB-033**: 网络交换机端口配置为半双工模式，与数据库服务器网卡的全双工模式不匹配，导致网络冲突和丢包率上升。
- **OB-033** → **OB-034**: 网络丢包导致WAL日志传输需要重传，进一步降低了有效数据传输速率，加剧了主备复制延迟。
- **OB-034** → **OB-035**: 备库回放严重落后，主库WAL sender进程的发送缓冲区持续积压，当网络拥塞或备库响应超时时，可能导致WAL sender进程连接断开。
- **OB-035** → **OB-038**: WAL sender进程断开后，逻辑复制槽对应的WAL日志无法继续发送给订阅者，导致逻辑复制槽的LSN位置停滞，积压的WAL日志持续增长。
- **OB-038** → **OB-004**: 逻辑复制槽积压导致主库必须保留大量旧的WAL段文件，影响了存储I/O性能。同时，网络拥塞使得CN与DN之间的查询结果传输变慢，整体查询响应时间升高。
- **OB-004** → **OB-005**: 查询响应时间变长，使得部分复杂查询或需要跨DN传输大量中间结果的查询长时间处于运行状态，看起来无进展。
- **OB-005** → **OB-032**: 大量长时间运行的查询（包括数据迁移任务本身）持续占用网络连接传输数据，叠加网络丢包重传的额外开销，最终导致网络带宽使用率持续接近物理上限。

## 误导假设

### 假设 1: C5-RC-02 — 主备同步数据量突增

- 支持该假设的 OB: OB-034, OB-035
- 排除证据: 通过 gsql 连接主库，查询 `pg_stat_replication` 视图，发现 `sent_lsn` 和 `write_lsn` 的增长速率在告警前后是平稳的，并未出现突发性跳跃。同时检查 `pg_current_xlog_location()` 函数输出，确认WAL生成速率稳定，排除了业务高峰导致同步数据量突增的可能。

### 假设 2: C5-RC-03 — 业务查询返回超大结果集

- 支持该假设的 OB: OB-004, OB-005
- 排除证据: 使用 `dbe_perf.session_history` 或 `pg_stat_activity` 视图分析活跃会话，发现长时间运行的会话执行的SQL并非业务报表类查询，而是 `INSERT INTO ... SELECT * FROM` 这类数据迁移语句。通过 `EXPLAIN (ANALYZE, BUFFERS)` 分析这些语句，确认其网络发送数据量（`temp_blk_written` 和 `sent rows`）巨大，而非普通业务查询。

## 诊断过程

### 告警触发 [T+0m]

监控平台触发告警，显示数据库集群所在机房的出口网络带宽使用率持续超过95%，告警级别为严重。同时，业务侧开始反馈部分查询响应变慢。

**观察到的现象**: OB-032

### 排查过程 [T+10m]

DBA首先登录运维平台，查看网络监控详情，确认是数据库服务器网卡流量异常。随后登录其中一个CN节点，检查数据库整体状态和活跃会话。

**观察到的现象**: OB-004, OB-005

**执行的命令**:

```sql
gsql -d postgres -c "SELECT pid, query, state, wait_event_type, wait_event FROM pg_stat_activity WHERE state='active' AND pid <> pg_backend_pid() ORDER BY query_start;"
```

```sql
cm_ctl query -Cvid
```

**关键发现**: 集群状态正常，但 `pg_stat_activity` 中显示有多个长时间运行的 `INSERT INTO ... SELECT` 会话，状态为 `active`。同时，业务应用的部分简单查询也显示响应时间变长。

**考虑的假设**: C5-RC-03
**排除的假设**: C5-RC-03 (通过分析活跃会话SQL，确认为数据迁移任务，而非返回超大结果集的业务查询)

### 排查过程 [T+25m]

怀疑是主备同步流量或数据迁移导致。检查主备复制状态和逻辑复制槽。

**观察到的现象**: OB-033, OB-034, OB-038

**执行的命令**:

```sql
gsql -d postgres -c "SELECT application_name, client_addr, state, sent_lsn, write_lsn, flush_lsn, replay_lsn, write_lag, flush_lag, replay_lag FROM pg_stat_replication;"
```

```sql
gsql -d postgres -c "SELECT slot_name, plugin, slot_type, active, restart_lsn, confirmed_flush_lsn FROM pg_replication_slots;"
```

**关键发现**: 发现到远程灾备中心的WAL sender状态为 `streaming`，但 `replay_lag` 非常高且持续增长（OB-034）。同时，一个逻辑复制槽的 `confirmed_flush_lsn` 远落后于当前WAL位置，存在积压（OB-038）。网络监控显示丢包率也有轻微上升（OB-033）。

**考虑的假设**: C5-RC-02, C5-RC-01
**排除的假设**: C5-RC-02 (通过检查WAL生成速率和sent_lsn增长，确认同步数据量是持续高位，而非突增)

### 根因确认 [T+40m]

深入分析网络层面。与网络团队协作，检查交换机配置和服务器网卡状态。同时，确认数据迁移任务详情。

**确认根因**: C5-RC-01, C5-RC-04
**证据**: 1. 与业务团队确认，当天凌晨开始了一个从生产库到数据分析库的跨数据中心大规模数据迁移任务（C5-RC-01）。2. 网络团队检查发现，数据库服务器连接的交换机端口被错误地配置为半双工模式，而服务器网卡为自适应全双工，但在高负载下协商失败，导致双工模式不匹配（C5-RC-04）。`ethtool` 命令显示网卡存在大量的 `collisions` 和 `rx/tx_errors`。这两个原因共同导致有效带宽严重下降，网络利用率显示饱和。

### 修复措施

采取临时限流和永久修复结合的措施。

**修复操作**:

- 1. 与业务方协调，立即暂停跨数据中心的数据迁移任务。
- 2. 联系网络团队，将交换机端口强制配置为全双工模式，与服务器匹配。
- 3. 重启数据库服务器网络服务，确认 `ethtool` 显示双工模式为 Full，丢包和错包计数停止增长。
- 4. 监控网络带宽使用率和复制延迟，观察其逐步恢复正常。
- 5. 制定规范，要求未来大数据量迁移任务必须安排在业务低峰期，并评估网络带宽影响。
