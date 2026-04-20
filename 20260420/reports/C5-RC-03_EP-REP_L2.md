# 超大结果集查询挤占带宽导致主备复制延迟告警

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `C5-RC-03_EP-REP_L2` |
| 生成模式 | direct |
| 根因 | C5-RC-03 — 业务查询返回超大结果集 |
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
  - `replication_timeout` = `120s`
  - `max_connections` = `1000`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| C5-RC-03 | RC | 业务查询返回超大结果集 | root_cause |
| OB-032 | OB | 网络带宽使用率接近上限 | intermediate |
| OB-033 | OB | 网络设备丢包率上升 | intermediate |
| OB-034 | OB | 主备复制延迟持续升高 | surface |

### 因果边

- **C5-RC-03** → **OB-032**: 业务应用执行了一个未加任何过滤条件的 SELECT * FROM large_table 查询，该表包含数千万行数据。查询结果集巨大，通过网络从数据库服务器传输到应用服务器的过程，持续占用了主备节点间网络链路的绝大部分带宽。
- **OB-032** → **OB-033**: 由于网络带宽被超大结果集传输持续占满，导致主备节点间用于心跳检测、WAL日志同步等关键控制报文出现排队和延迟。网络交换机或网卡缓冲区溢出，触发了TCP重传，在网管监控上表现为丢包率（Packet Loss）显著上升。
- **OB-033** → **OB-034**: 网络丢包导致主库的 WAL Sender 进程发送的 WAL 日志数据包丢失，需要等待TCP超时重传。备库的 WAL Receiver 进程接收日志不连续，回放进程（Startup）等待数据，使得备库的 replay_lsn 与主库的 sent_lsn 之间的差距（replay lag）持续增大，表现为复制延迟持续升高。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发告警，显示备库的复制延迟（replay lag）持续升高，已超过5分钟阈值。同时收到业务侧反馈，部分查询响应变慢。

**观察到的现象**: OB-034

### 排查过程 [T+5m]

登录备库，检查复制状态。发现 replay_lsn 与 sent_lsn 差距持续扩大。检查主备网络和进程状态，排除备库自身I/O或CPU瓶颈。

**观察到的现象**: OB-032, OB-033, OB-034

**执行的命令**:

```sql
gsql -d postgres -c "SELECT pid, state, sender_sent_location, receiver_replay_location, sync_state FROM pg_stat_get_wal_receiver();"
```

```sql
gsql -d postgres -c "SELECT * FROM pg_stat_replication;"
```

```sql
ssh standby_node "sar -n DEV 1 5"
```

```sql
ssh primary_node "sar -n DEV 1 5"
```

**关键发现**: 1. pg_stat_replication 显示备库的 flush_lsn 和 replay_lsn 增长极其缓慢，与主库的 write_lsn 差距每秒扩大数MB。2. 主备服务器间的网络接口（eth0）的带宽使用率（rxkB/s + txkB/s）持续在95%以上，接近千兆网卡上限。3. 网络监控显示主备链路丢包率从平日的0.01%升至0.5%。

**考虑的假设**: C5-RC-02, C5-RC-03, E1-RC-01
**排除的假设**: C5-RC-02: 主备同步数据量突增。检查主库WAL生成速率（`gsql -c 'SELECT * FROM pg_stat_bgwriter;'` 结合历史趋势）未见异常，非WAL日志量导致。E1-RC-01: 网络带宽不足致同步延迟。这是当前现象，但需要找到带宽被谁占用。

### 根因确认 [T+15m]

聚焦于排查占用主库出向带宽的进程。在主库上检查活动连接和网络状态，定位到占用大量网络发送的会话。

**确认根因**: C5-RC-03
**证据**: 1. 在主库执行 `gsql -c "SELECT pid, application_name, client_addr, query_start, state, query FROM pg_stat_activity WHERE state = 'active' ORDER BY query_start;"`，发现一个来自应用服务器的会话，其执行的SQL为 `SELECT * FROM user_operation_log`，该表有超过8000万行记录，且已执行超过10分钟。2. 结合 `netstat -anp | grep ESTABLISHED | grep :5432` 和 `nethogs` 命令，确认该会话对应的进程（gsql客户端）正在持续向外（应用服务器IP）发送大量数据，速率与观测到的出向带宽峰值吻合。3. 该查询无WHERE条件，无LIMIT，导致全表数据被取出并传输。

### 修复措施

终止问题查询，优化应用逻辑，并考虑增加网络带宽或查询限制。

**修复操作**:

- 使用 `SELECT pg_terminate_backend(pid);` 终止正在执行超大结果集查询的会话。
- 观察网络带宽使用率和复制延迟指标，两者在会话终止后1分钟内迅速恢复正常。
- 联系应用开发团队，要求为该查询增加必要的WHERE条件、分页（LIMIT/OFFSET）或改为游标方式获取数据。
- 建议在数据库层面通过 `statement_timeout` 或设置用户级资源池（resource pool）限制单条查询的执行时间和输出量。
