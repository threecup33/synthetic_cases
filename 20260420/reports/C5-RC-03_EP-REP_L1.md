# 业务查询突发大流量导致主备复制延迟告警

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `C5-RC-03_EP-REP_L1` |
| 生成模式 | direct |
| 根因 | C5-RC-03 — 业务查询返回超大结果集 |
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
  - `max_connections` = `1000`
  - `wal_sender_timeout` = `60s`
  - `replication_type` = `1`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| C5-RC-03 | RC | 业务查询返回超大结果集 | root_cause |
| OB-032 | OB | 网络带宽使用率接近上限 | intermediate |
| OB-034 | OB | 主备复制延迟持续升高 | surface |

### 因果边

- **C5-RC-03** → **OB-032**: 业务应用执行了一个未加过滤条件的查询，从主库返回数百万行数据，导致数据库服务器与客户端之间的网络流量激增，占用了主备复制链路所在的物理网络带宽。
- **OB-032** → **OB-034**: 主备复制（WAL流复制）与业务查询结果传输共享同一物理网络。当网络带宽被业务查询结果大量占用时，WAL日志的传输速率下降，备库接收WAL的速度变慢，导致备库回放点（replay_lsn）持续落后于主库发送点（sent_lsn），复制延迟不断升高。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发告警，显示备库的复制延迟（replay_lag）持续增长，已超过5分钟阈值。告警信息显示备库的 replay_lsn 与 sent_lsn 差距不断扩大。

**观察到的现象**: OB-034

### 排查过程 [T+5m]

登录主库和备库，检查复制状态和系统资源。首先确认复制连接正常，但传输速率异常。

**观察到的现象**: OB-032, OB-034

**执行的命令**:

```sql
gsql -d postgres -c "SELECT pid, application_name, client_addr, state, sent_lsn, write_lsn, flush_lsn, replay_lsn, sync_state FROM pg_stat_replication;"
```

```sql
gsql -d postgres -c "SELECT * FROM dbe_perf.session_stat WHERE query LIKE '%SELECT%large_table%';"
```

```sql
ssh db_primary "sar -n DEV 1 5"
```

```sql
ssh db_standby "sar -n DEV 1 5"
```

**关键发现**: 1. pg_stat_replication 显示 WAL sender 进程状态为 'streaming'，但 sent_lsn 与 replay_lsn 的差值持续增加。2. dbe_perf.session_stat 中发现一个来自特定应用IP的会话，其 query 为 'SELECT * FROM large_table;'，状态为 'active' 且已运行较长时间。3. sar 命令显示主库所在服务器的 eth0 网卡出向带宽（txkB/s）持续接近千兆网卡上限（约 117 MB/s），而备库入向带宽（rxkB/s）同样饱和。

**考虑的假设**: E1-RC-01, E1-RC-02, C5-RC-02
**排除的假设**: E1-RC-01 (网络带宽不足致同步延迟)：网络带宽确实不足，但需要定位占用源。E1-RC-02 (备库I/O能力不足)：检查备库磁盘I/O使用率（iostat）和CPU，发现均处于正常水平，排除备库自身性能瓶颈。C5-RC-02 (主备同步数据量突增)：检查主库WAL生成速率（pg_current_wal_lsn()差值），发现并未异常增高，排除主库写入激增导致WAL量大的可能。

### 根因确认 [T+15m]

进一步分析占用网络带宽的源头。通过 netstat 和数据库活跃会话关联，确认大流量来自特定的业务查询。

**确认根因**: C5-RC-03
**证据**: 1. 在主库执行 `netstat -anp | grep :5432 | grep ESTABLISHED`，找到与 dbe_perf.session_stat 中可疑会话PID对应的网络连接，其发送队列（Send-Q）积压了大量数据。2. 估算 `SELECT * FROM large_table;` 的结果集大小：该表约5000万行，每行约2KB，总数据量约100GB。业务应用一次性拉取，导致网络出口带宽被长时间完全占用。3. 在业务应用服务器上通过 tcpdump 抓包分析，确认流量模式为从数据库主库持续流向应用服务器，与复制延迟增长的时间点完全吻合。

### 修复措施

终止问题查询并优化应用逻辑，临时增加网络带宽监控告警。

**修复操作**:

- 使用 `SELECT pg_terminate_backend(pid);` 终止执行 `SELECT * FROM large_table;` 的会话。
- 观察网络带宽使用率和复制延迟，两者均在查询终止后迅速恢复正常。
- 与开发团队沟通，要求为该查询增加必要的 WHERE 过滤条件、分页（LIMIT/OFFSET）或改为游标分批读取。
- 在监控平台中为数据库服务器的网络出口带宽增加实时告警规则。
