# 网络端口半双工配置引发主备延迟及查询RT飙升

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `C5-RC-04_EP-QRY_L3` |
| 生成模式 | direct |
| 根因 | C5-RC-04 — 网络设备配置不当（限速/双工） |
| 表象入口 | OB-004 — 查询响应时间异常升高 |
| 入口组 | EP-QRY |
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
  - `synchronous_commit` = `on`
  - `max_connections` = `1000`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| C5-RC-04 | RC | 网络设备配置不当（限速/双工） | root_cause |
| OB-032 | OB | 网络带宽使用率接近上限 | intermediate |
| OB-033 | OB | 网络设备丢包率上升 | intermediate |
| OB-034 | OB | 主备复制延迟持续升高 | intermediate |
| OB-005 | OB | 语句长时间running无进展 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | surface |

### 因果边

- **C5-RC-04** → **OB-032**: 网络交换机端口被错误地配置为100Mbps半双工模式，远低于物理链路1Gbps能力，导致有效带宽上限被限制，网络流量极易达到瓶颈。
- **OB-032** → **OB-033**: 网络端口带宽受限后，数据包在交换机端口缓冲区积压，缓冲区溢出导致丢包率显著上升。
- **OB-033** → **OB-034**: 主备库间的WAL流复制数据包因丢包需要重传，TCP重传机制导致WAL传输效率急剧下降，备库replay_lsn持续落后于主库sent_lsn，复制延迟不断升高。
- **OB-034** → **OB-005**: 主库上涉及同步提交（synchronous_commit=on）的事务，需要等待备库确认WAL落盘。由于复制延迟，这些事务在pg_stat_activity中长时间处于‘active’状态，表现为语句长时间running无进展。
- **OB-005** → **OB-004**: 大量同步提交的事务被阻塞，导致应用端感知的查询响应时间（RT）整体异常升高，触发应用超时告警。

## 误导假设

### 假设 1: C5-RC-01 — 大量数据复制/迁移占用带宽

- 支持该假设的 OB: OB-032, OB-034
- 排除证据: 通过gsql连接主库，查询dbe_perf.session_stat视图和pg_stat_replication，未发现任何大规模数据复制（如gs_basebackup, COPY TO）或ETL作业。同时，检查pg_stat_activity中长时间运行的会话，其SQL均为常规业务查询，排除了内部数据迁移任务占用带宽的可能性。

## 诊断过程

### 告警触发 [T+0m]

DBA收到应用监控告警，显示核心交易业务的平均查询响应时间（RT）从平时的50ms飙升至5秒以上，大量请求超时。登录数据库后，通过gsql执行简单查询也感觉明显卡顿。

**观察到的现象**: OB-004

### 排查过程 [T+10m]

首先检查数据库内部状态，排除SQL和资源问题。

**观察到的现象**: OB-005, OB-034

**执行的命令**:

```sql
gsql -d postgres -c "SELECT pid, query, state, wait_event_type, wait_event FROM dbe_perf.session_stat WHERE state='active' AND query NOT LIKE '%dbe_perf%' ORDER BY query_start LIMIT 20;"
```

```sql
gsql -d postgres -c "SELECT * FROM pg_stat_replication;"
```

```sql
gsql -d postgres -c "SELECT schemaname, relname, n_live_tup, n_dead_tup, last_autovacuum FROM pg_stat_user_tables ORDER BY n_dead_tup DESC LIMIT 5;"
```

```sql
gsql -d postgres -c "SELECT datname, usename, client_addr, state, count(*) FROM pg_stat_activity GROUP BY 1,2,3,4;"
```

**关键发现**: 1. 发现大量活跃查询的wait_event_type为‘IPC’，wait_event为‘SyncRep’，表明它们在等待备库同步确认。2. pg_stat_replication显示备库的replay_lsn与主库sent_lsn差距持续扩大，replay_lag超过10分钟。3. 死元组比例正常，无autovacuum堆积。4. 活跃连接数约300，未达上限。

**考虑的假设**: C5-RC-01, C5-RC-04, E1-RC-01
**排除的假设**: C5-RC-01 — 排查未发现内部数据复制任务；E1-RC-01 — 网络监控显示链路带宽未饱和，但需进一步检查网络设备配置。

### 根因确认 [T+45m]

深入排查网络层。怀疑是网络设备问题导致复制延迟，进而阻塞同步事务。

**确认根因**: C5-RC-04
**证据**: 1. 在主库服务器执行 `ethtool eth0` 检查网卡，显示Speed: 1000Mb/s, Duplex: Full。2. 联系网络团队检查连接主备库的交换机端口。交换机日志显示，该端口在凌晨一次维护后，配置被错误地从‘auto negotiation’更改为强制‘100Mbps, Half-Duplex’。3. 在主库使用 `ping -s 1472 -M do <standby_ip>` 测试大包，并配合 `tcpdump -i eth0 -nn` 抓包分析，观察到明显的重传和乱序现象，与半双工模式下的冲突和丢包特征相符。网络设备配置错误是根本原因。

### 修复措施

修复网络配置并观察恢复情况。

**修复操作**:

- 协调网络团队，将交换机连接数据库主备节点的端口配置恢复为‘auto negotiation’模式。
- 配置生效后，观察 `pg_stat_replication` 视图，确认replay_lag开始快速下降。
- 监控 `dbe_perf.session_stat`，等待‘SyncRep’的会话数量逐渐减少至零。
- 应用监控显示查询RT在15分钟内恢复至正常水平。
