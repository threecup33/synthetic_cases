# 网络抖动与带宽占满叠加导致集群无主及监控误报

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `A3-RC-01_EP-REP_L4` |
| 生成模式 | direct |
| 根因 | A3-RC-01 — 网络抖动致选主超时 |
| 表象入口 | OB-034 — 主备复制延迟持续升高 |
| 入口组 | EP-REP |
| 复杂度等级 | L3 (score=11) |
| 链路深度 | 5 |
| 涉及 OB 数 | 7 |
| 误导假设数 | 2 |
| 根因汇聚数 | 2 |

## 环境信息

- 集群类型: 分布式
- 节点数: 3
- 数据库版本: GaussDB 6.0
- 关键配置:
  - `max_connections` = `5000`
  - `wal_sender_timeout` = `60s`
  - `replconninfo1` = `localhost=192.168.1.11 localport=5432 remotehost=192.168.1.12 remoteport=5432`
  - `cma_heartbeat_timeout` = `10s`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| A3-RC-01 | RC | 网络抖动致选主超时 | root_cause |
| C5-RC-02 | RC | 主备同步数据量突增 | root_cause |
| OB-039 | OB | 多个DN心跳连续超时 | intermediate |
| OB-040 | OB | CM检测到DN下线 | intermediate |
| OB-044 | OB | 选主流程启动未完成 | intermediate |
| OB-045 | OB | 集群进入无主状态 | intermediate |
| OB-041 | OB | 集群进入不可用状态 | intermediate |
| OB-042 | OB | 客户端连接全部被拒绝 | intermediate |
| OB-034 | OB | 主备复制延迟持续升高 | surface |

### 因果边

- **A3-RC-01** → **OB-039**: 网络交换机端口间歇性丢包，导致DN节点间心跳包无法在规定时间内送达，触发连续超时。
- **C5-RC-02** → **OB-034**: 业务执行大批量数据迁移，产生大量WAL日志，主备同步网络带宽被占满，导致WAL传输延迟持续累积。
- **OB-039** → **OB-040**: CM（Cluster Manager）监控到DN节点心跳连续失败超过阈值，判定该节点异常，触发下线流程。
- **OB-040** → **OB-044**: CM检测到主DN下线后，立即启动选主流程，但由于网络抖动导致备DN之间通信不稳定，选票无法达成多数派，流程卡住。
- **OB-044** → **OB-045**: 选主流程因超时而失败，集群中没有任何一个DN被成功选举为主节点，集群进入无主状态。
- **OB-045** → **OB-041**: 在无主状态下，所有DN均处于只读或等待状态，无法处理写请求，集群整体服务不可用。
- **OB-041** → **OB-042**: 集群不可用状态被CN感知，CN的gsql连接管理器拒绝所有新的客户端连接请求，并断开现有连接。
- **OB-042** → **OB-034**: 客户端连接被拒绝，应用监控系统无法连接到数据库执行常规的复制延迟监控查询，导致监控系统误判为复制延迟持续升高（实际是连接失败）。

## 误导假设

### 假设 1: A3-RC-02 — 备DN同步落后超阈值致接管被拒

- 支持该假设的 OB: OB-034, OB-055
- 排除证据: 通过 gsql 连接尚可访问的备DN，查询 `pg_stat_get_wal_senders()` 视图，发现备DN的 `replay_lsn` 与故障前主DN的 `flush_lsn` 差距很小，远低于 `recovery_min_apply_delay` 等阈值。同时，检查 CM 日志 `/var/log/cm/cm_agent/` 未发现 `"reject takeover due to lag"` 相关日志。

### 假设 2: A3-RC-03 — CM配置错误致选主失败

- 支持该假设的 OB: OB-044, OB-045
- 排除证据: 使用 `cm_ctl query -Cvid` 和 `cm_ctl view` 检查 CM 配置，对比各节点 `/etc/cm/cm_config.ini` 文件，确认 `vote_count`, `heartbeat_timeout`, `arbitration_mode` 等关键参数完全一致且符合部署规范。故障前集群长期稳定运行，也排除了配置错误的可能。

## 诊断过程

### 告警触发 [T+0m]

监控平台触发告警：主备复制延迟持续升高，超过10分钟未恢复。同时，业务应用开始报告数据库连接失败。

**观察到的现象**: OB-034, OB-042

### 排查过程 [T+5m]

DBA尝试通过gsql连接数据库，发现连接被拒绝。立即登录服务器，检查集群状态。首先检查CM状态。

**观察到的现象**: OB-040, OB-041, OB-044

**执行的命令**:

```sql
cm_ctl query
```

```sql
cm_ctl view
```

```sql
tail -100 /var/log/cm/cm_server/cm_server.log
```

**关键发现**: `cm_ctl query` 显示集群状态为 `Unavailable`。CM日志显示 DN1 心跳超时，触发下线，随后启动选主，但日志停留在 `"begin elect new primary"`，后续无成功日志。同时，发现业务团队在告警前启动了一个跨分片的大数据迁移任务。

**考虑的假设**: A3-RC-02, A3-RC-03
**排除的假设**: A3-RC-02, A3-RC-03

### 根因确认 [T+25m]

深入分析网络和资源情况。首先检查各DN节点间的网络质量，并分析故障时间点的系统负载。

**执行的命令**:

```sql
ping -c 100 192.168.1.12
```

```sql
sar -n DEV 1 10
```

```sql
iftop -i eth0 -n
```

```sql
grep 'send/recv timeout' /var/log/gaussdb/dn1/pg_log/postgresql-*.log
```

**确认根因**: A3-RC-01, C5-RC-02
**证据**: 1. 节点间ping测试显示间歇性丢包率高达15%，且RTT抖动剧烈（1ms~2000ms），符合网络抖动特征。DN日志中存在大量 `"could not receive data from client: Connection timed out"` 和 WAL sender timeout 错误。2. `iftop` 历史记录显示，在故障开始前，DN1与DN2/3之间的网络带宽利用率持续接近100%，对应业务大数据迁移任务的时间点。网络抖动与带宽饱和叠加，导致心跳和选主通信完全不可靠，选主超时。而监控系统的延迟告警实则是因集群无主导致连接失败产生的误报。

### 修复措施

采取紧急恢复和长期优化措施。

**修复操作**:

- 1. 紧急联系网络团队，检查并修复交换机故障端口，网络恢复稳定。
- 2. 暂停引发高带宽占用的数据迁移任务。
- 3. 待网络稳定后，通过 `cm_ctl switchover -v` 手动指定一个DN为主节点，恢复集群服务。
- 4. 长期优化：a) 在CM配置中适当调大 `cma_heartbeat_timeout` 和选举超时参数，增强对短暂抖动的容忍度。b) 为数据迁移等后台任务配置独立的网络QoS策略，限制其对复制流量的影响。c) 优化监控脚本，将集群状态（`cm_ctl query`）作为判断复制延迟的前提条件。
