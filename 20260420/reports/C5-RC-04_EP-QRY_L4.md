# 交换机端口双工模式配置错误与连接池激增共同导致业务查询超时

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `C5-RC-04_EP-QRY_L4` |
| 生成模式 | direct |
| 根因 | C5-RC-04 — 网络设备配置不当（限速/双工） |
| 表象入口 | OB-004 — 查询响应时间异常升高 |
| 入口组 | EP-QRY |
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
  - `max_connections` = `500`
  - `thread_pool_attr` = `'16,2,(cpubind:0-15)'`
  - `wal_sender_timeout` = `60s`
  - `replconninfo1` = `'localhost=192.168.1.10 localport=5432 remotehost=192.168.1.11 remoteport=5432'`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| C5-RC-04 | RC | 网络设备配置不当（限速/双工） | root_cause |
| B1-RC-10 | RC | 连接数过高致资源争抢 | root_cause |
| OB-032 | OB | 网络带宽使用率接近上限 | intermediate |
| OB-033 | OB | 网络设备丢包率上升 | intermediate |
| OB-034 | OB | 主备复制延迟持续升高 | intermediate |
| OB-035 | OB | WAL sender进程断开 | intermediate |
| OB-018 | OB | pg_stat_activity显示大量active查询 | intermediate |
| OB-014 | OB | 线程池队列积压 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | surface |

### 因果边

- **C5-RC-04** → **OB-032**: 交换机端口被错误配置为100M半双工，导致有效带宽远低于物理链路能力，网络吞吐量达到配置上限。
- **OB-032** → **OB-033**: 网络带宽饱和导致数据包在交换机端口缓冲区积压，缓冲区溢出后引发丢包。
- **OB-033** → **OB-034**: 主备同步的WAL数据包因丢包而重传，导致备库接收WAL的速率下降，回放位置持续落后于主库发送位置。
- **OB-034** → **OB-035**: 备库长时间无法确认接收到的WAL，主库的WAL sender进程因TCP发送缓冲区满而阻塞，最终被操作系统或数据库超时机制断开。
- **B1-RC-10** → **OB-018**: 应用端连接池配置过大，突发大量并发连接，导致数据库活跃会话数激增。
- **OB-018** → **OB-014**: 活跃会话数超过线程池工作线程数，新到达的查询请求无法立即获得处理线程，在队列中等待。
- **OB-035** → **OB-004**: WAL sender断开触发主库流复制状态异常告警，CM（Cluster Manager）和监控系统频繁探测和重试，这些管理面流量进一步挤占本已紧张的业务网络带宽，加剧业务查询的网络延迟。
- **OB-014** → **OB-004**: 查询请求在队列中等待线程分配，增加了查询的排队延迟，导致端到端响应时间升高。

## 误导假设

### 假设 1: C5-RC-01 — 大量数据复制/迁移占用带宽

- 支持该假设的 OB: OB-032
- 排除证据: 通过 gsql 连接数据库，查询 `dbe_perf.session_stat_activity` 视图，未发现长时间运行的 `COPY`、`INSERT ... SELECT` 或使用 `gs_dump/gs_restore` 工具的会话。同时检查系统计划任务（crontab）和作业记录，确认故障时间段内没有安排批量数据迁移任务。网络流量监控显示，高流量并非来自某个特定的数据库客户端IP，而是广泛分布在所有应用服务器IP上，符合业务流量特征，而非点对点复制流量。

### 假设 2: C5-RC-02 — 主备同步数据量突增

- 支持该假设的 OB: OB-032, OB-034
- 排除证据: 检查主库 WAL 生成速率：`SELECT pg_current_xlog_location(), pg_xlog_location_diff(pg_current_xlog_location(), '0/0')/1024/1024 as wal_generated_mb;` 并对比历史基线，发现WAL生成速率（约10MB/min）保持正常，未出现数量级增长。检查 `pg_stat_replication`，确认 `sent_lsn` 和 `write_lsn` 的差距（即未发送的WAL量）并不大，说明并非主库突然产生了海量WAL导致网络拥堵。流量突增与业务高峰时间点吻合，而非某个大事务提交时间点。

## 诊断过程

### 告警触发 [T+0m]

上午10:05业务高峰时段，监控平台触发大量应用SQL超时告警，用户投诉页面加载缓慢。DBA登录数据库后，随机执行几个简单查询，发现响应时间从平时的毫秒级变为数秒。

**观察到的现象**: OB-004

### 排查过程 [T+5m]

首先检查数据库内部状态，排除SQL本身和资源竞争问题。

**观察到的现象**: OB-018, OB-014, OB-034

**执行的命令**:

```sql
gsql -d postgres -c "SELECT count(*), state FROM dbe_perf.session_stat_activity WHERE application_name NOT LIKE '%gs_clean%' GROUP BY state;"
```

```sql
gsql -d postgres -c "SELECT * FROM dbe_perf.thread_wait_status WHERE wait_status NOT LIKE '%Idle%';"
```

```sql
gsql -d postgres -c "SELECT * FROM pg_stat_replication;"
```

**关键发现**: 发现活跃会话数（active状态）高达180个，远超平时（约50个）。线程池监控显示有大量查询在队列中等待。同时，`pg_stat_replication` 显示备库的 `replay_lsn` 严重落后于主库的 `sent_lsn`，且 `sync_state` 从 `sync` 变成了 `async`，`sync_priority` 为0。

**考虑的假设**: B1-RC-10, C5-RC-02
**排除的假设**: 初步怀疑连接数过高（B1-RC-10）是主要原因，但仅此无法解释备库同步延迟。同时考虑了主备同步数据量突增（C5-RC-02），但需要进一步验证。

### 排查过程 [T+15m]

深入排查网络和复制问题。检查主库日志发现WAL sender断开连接的错误。同时，从操作系统层面检查网络状况。

**观察到的现象**: OB-035, OB-032, OB-033

**执行的命令**:

```sql
tail -100 /var/log/gaussdb/pg_log/postgresql-2024-10-01_100000.log | grep -E '(sender|disconnect|timeout)'
```

```sql
ssh 192.168.1.10 "sar -n DEV 1 5"
```

```sql
ssh 192.168.1.10 "ethtool eth0"
```

```sql
ping -c 100 -s 1472 192.168.1.11
```

**关键发现**: 数据库日志出现 `FATAL: terminating wal sender process due to replication timeout`。`sar` 显示 eth0 网卡接收/发送带宽均接近 100Mbps，但丢包率（`rxdrop/s` 和 `txdrop/s`）显著。`ethtool` 输出显示 `Speed: 100Mb/s`， `Duplex: Half`。大包ping测试出现约5%的丢包。检查应用服务器连接池配置，发现因配置错误，在高峰时段创建了过多连接。

**考虑的假设**: C5-RC-01, C5-RC-04
**排除的假设**: 排除了C5-RC-01（大量数据复制），因为未发现相关作业。网络带宽饱和且丢包的根因指向了硬件或配置问题（C5-RC-04）。

### 根因确认 [T+30m]

联合网络管理员检查交换机配置。

**确认根因**: C5-RC-04, B1-RC-10
**证据**: 1. 网络管理员确认，前一日夜间进行网络变更时，误将连接数据库主备节点的交换机端口配置为 `speed 100` 和 `duplex half`，而服务器网卡为自适应模式（最终协商到100M半双工）。这是导致有效带宽极低和丢包的根本原因（C5-RC-04）。2. 应用日志和配置审计确认，新版本应用错误地将连接池最大大小设置为500，导致在业务高峰时瞬间建立大量数据库连接（B1-RC-10）。两个根因共同作用：网络瓶颈导致处理变慢，高并发又加剧了网络和线程池的竞争，最终表现为查询超时。

### 修复措施

分步实施修复，先缓解症状，再根除问题。

**修复操作**:

- 1. 紧急联系网络管理员，将交换机端口配置修正为 `speed 1000` 和 `duplex full`（并禁用自动协商，强制千兆全双工）。
- 2. 重启应用服务器，使用修正后的连接池配置（最大连接数设置为100）。
- 3. 在数据库层面，临时调高 `wal_sender_timeout` 以避免在网络恢复期间频繁断开，待网络稳定后恢复。
- 4. 监控网络带宽使用率和丢包率，确认恢复正常。监控 `pg_stat_replication` 显示同步延迟快速消除，状态恢复为 `sync`。
- 5. 建立变更联动机制，要求网络变更前通知DBA团队进行业务影响评估。
