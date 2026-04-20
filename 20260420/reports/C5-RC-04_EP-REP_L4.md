# 网络端口半双工与超大查询共致主备复制延迟持续恶化

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `C5-RC-04_EP-REP_L4` |
| 生成模式 | direct |
| 根因 | C5-RC-04 — 网络设备配置不当（限速/双工） |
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
  - `max_connections` = `500`
  - `replication_type` = `1`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| C5-RC-04 | RC | 网络设备配置不当（限速/双工） | root_cause |
| C5-RC-03 | RC | 业务查询返回超大结果集 | root_cause |
| OB-032 | OB | 网络带宽使用率接近上限 | intermediate |
| OB-033 | OB | 网络设备丢包率上升 | intermediate |
| OB-035 | OB | WAL sender进程断开 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | intermediate |
| OB-005 | OB | 语句长时间running无进展 | intermediate |
| OB-038 | OB | 逻辑复制槽积压 | intermediate |
| OB-034 | OB | 主备复制延迟持续升高 | surface |

### 因果边

- **C5-RC-04** → **OB-032**: 主备节点间的网络交换机端口被错误配置为100Mbps半双工模式，导致实际可用带宽远低于物理链路（1Gbps）能力，网络吞吐量受限，带宽使用率在正常业务流量下就接近配置上限。
- **C5-RC-04** → **OB-033**: 半双工模式下的冲突和碰撞，以及错误的限速配置导致数据包在交换机端口缓冲区堆积，最终因缓冲区溢出或超时而被丢弃，表现为网络丢包率上升。
- **OB-032** → **OB-035**: 网络带宽瓶颈导致WAL sender进程无法及时将WAL日志发送给备库，发送缓冲区持续积压，最终可能因网络超时或连接中断导致WAL sender进程与备库的连接断开。
- **OB-033** → **OB-035**: 网络丢包导致TCP重传，WAL sender进程发送数据包后迟迟收不到确认，最终触发TCP超时机制，导致连接异常断开。
- **C5-RC-03** → **OB-004**: 应用层一个报表查询被修改，未加LIMIT子句，导致返回数百万行结果集，大量数据通过网络传输给客户端，消耗大量网络I/O和时间。
- **OB-004** → **OB-005**: 该超大结果集查询长时间占用数据库连接和网络带宽，导致其他并发查询（包括系统内部查询）因等待网络资源或数据库连接而长时间处于running状态，无法完成。
- **OB-035** → **OB-038**: WAL sender进程频繁断开重连，期间产生的WAL日志无法发送，导致逻辑复制槽的LSN位置（confirmed_flush）停滞不前，而主库的WAL写入位置（pg_current_wal_insert_lsn）持续前进，造成复制槽积压。
- **OB-038** → **OB-034**: 逻辑复制槽积压意味着备库需要应用的WAL日志量（pg_wal_lsn_diff）持续增大，即使物理复制恢复，备库也需要长时间来回放积压的WAL，表现为复制延迟（replay_lag）持续升高且难以回落。
- **OB-005** → **OB-034**: 长时间running的查询（包括可能的系统监控查询）可能持有资源或产生WAL，间接影响主库处理WAL发送和备库回放的效率，加剧了复制延迟的恶化趋势。

## 误导假设

### 假设 1: C5-RC-01 — 大量数据复制/迁移占用带宽

- 支持该假设的 OB: OB-032
- 排除证据: 使用 `gsql -d postgres -c "SELECT pid, application_name, state, sent_lsn, write_lsn, flush_lsn, replay_lsn FROM pg_stat_replication;"` 确认只有常规的主备WAL发送进程，没有额外的复制连接。同时检查操作系统进程和计划任务，未发现运行 `gs_basebackup`、`gs_dump` 或大量 `scp`/`rsync` 等数据迁移进程。网络流量监控也显示流量特征为持续的中等流量，而非突发的大流量传输。

### 假设 2: C5-RC-02 — 主备同步数据量突增

- 支持该假设的 OB: OB-034, OB-038
- 排除证据: 通过 `gsql -d postgres -c "SELECT pg_current_wal_insert_lsn(), pg_wal_lsn_diff(pg_current_wal_insert_lsn(), confirmed_flush_lsn) AS slot_lag_bytes FROM pg_replication_slots;"` 检查WAL生成速率和复制槽积压量。同时查询 `dbe_perf.stat_database` 对比历史事务提交速率，发现WAL生成速率（约10MB/min）与业务高峰期持平，并未出现数量级上的突增。排除因批量数据导入、大事务等导致WAL日志量暴涨的可能。

## 诊断过程

### 告警触发 [T+0m]

监控平台触发告警：主备复制延迟（replay_lag）持续超过5分钟，且仍在缓慢增长。同时收到少量应用超时投诉。

**观察到的现象**: OB-034

### 排查过程 [T+10m]

登录主库，首先检查复制状态和数据库负载。

**观察到的现象**: OB-034, OB-005, OB-038

**执行的命令**:

```sql
gsql -d postgres -c "SELECT pid, application_name, client_addr, state, sync_state, sent_lsn, write_lsn, flush_lsn, replay_lsn, pg_wal_lsn_diff(sent_lsn, replay_lsn) AS diff_bytes FROM pg_stat_replication;"
```

```sql
gsql -d postgres -c "SELECT datname, pid, usename, application_name, client_addr, state, query_start, query FROM pg_stat_activity WHERE state != 'idle' ORDER BY query_start;"
```

```sql
gsql -d postgres -c "SELECT slot_name, plugin, slot_type, database, active, pg_wal_lsn_diff(pg_current_wal_insert_lsn(), confirmed_flush_lsn) AS lag_bytes FROM pg_replication_slots;"
```

**关键发现**: 1. 主备复制连接状态为 `streaming`，但 `replay_lsn` 严重落后于 `sent_lsn`，延迟约800MB。2. 发现一个来自应用服务器的查询已运行超过15分钟，状态为 `active`，查询内容是一个多表JOIN的报表查询，没有LIMIT。3. 逻辑复制槽积压约1GB。

**考虑的假设**: C5-RC-02, B1-RC-01
**排除的假设**: C5-RC-02 (通过检查WAL生成速率排除，见上方refutation_evidence), B1-RC-01 (该慢查询有合适索引，执行计划并非全表扫描，问题在于返回数据量过大)

### 排查过程 [T+25m]

怀疑网络是瓶颈。检查主备节点间的网络状况和数据库网络相关进程。

**观察到的现象**: OB-032, OB-033, OB-035

**执行的命令**:

```sql
ssh primary_node "sar -n DEV 1 5"
```

```sql
ssh standby_node "sar -n DEV 1 5"
```

```sql
gsql -d postgres -c "SELECT * FROM dbe_perf.session_stat WHERE pid IN (SELECT pid FROM pg_stat_replication);"
```

```sql
ssh primary_node "netstat -anp | grep :5432 | grep ESTABLISHED | grep <standby_ip>"
```

```sql
grep -E '(FATAL|ERROR|disconnected).*sender' /var/log/gaussdb/pg_log/postgresql-*.log
```

**关键发现**: 1. `sar` 显示主备间网卡（eth1）接收/发送带宽利用率均接近95Mbps，但丢包率（`rxdrop/s`/`txdrop/s`）较高。2. 日志中发现近一小时内有数次 `WAL sender process (PID: XXXX) was terminated by replication timeout` 错误。3. `netstat` 显示与备库的TCP连接Send-Q队列偶尔有积压。

**考虑的假设**: C5-RC-01, C5-RC-04
**排除的假设**: C5-RC-01 (通过排查无数据迁移任务排除，见上方refutation_evidence)

### 根因确认 [T+40m]

深入排查网络设备配置。联系系统管理员检查连接主备数据库服务器的交换机端口配置。

**确认根因**: C5-RC-04, C5-RC-03
**证据**: 1. 系统管理员反馈，前一天晚间进行网络维护后，连接数据库主备节点的两个交换机端口被错误地配置为 `speed 100` 和 `duplex half`。而服务器网卡均为1Gbps全双工自协商。这种不匹配导致实际链路降级为100Mbps半双工，极易冲突和丢包，成为带宽瓶颈。2. 同时，确认应用发布的版本中，那个长时间运行的查询确实被修改，移除了结果集限制，一次返回约500万行数据。这两个因素共同作用：错误网络配置限制了基础带宽并引入丢包，导致WAL发送不稳定；超大查询进一步挤占了本就紧张的网络资源，并可能因网络问题导致查询更慢，形成恶性循环，最终表现为复制延迟持续升高。

### 修复措施

分步实施修复措施，先恢复网络，再处理异常查询。

**修复操作**:

- 协调系统管理员将交换机端口配置恢复为 `speed 1000` 和 `duplex full`（或设置为自协商 `auto`）。
- 在主库使用 `SELECT pg_terminate_backend(pid);` 终止那个长时间运行的超大结果集查询。
- 通知应用团队修复查询语句，添加合理的LIMIT或分页逻辑。
- 观察 `pg_stat_replication` 视图，确认复制延迟开始下降，WAL发送进程连接稳定。
- 后续将网络设备配置变更纳入严格评审流程，并加强数据库慢查询和返回行数的监控。
