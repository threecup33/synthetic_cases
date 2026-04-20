# 容灾倒换脚本配置错误与备库拒接导致集群不可用及数据损坏

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `A5-RC-02_EP-DAT_L4` |
| 生成模式 | direct |
| 根因 | A5-RC-02 — 倒换脚本配置错误 |
| 表象入口 | OB-048 — 数据页checksum校验失败 |
| 入口组 | EP-DAT |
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
  - `synchronous_standby_names` = `ANY 1(dn_standby1)`
  - `most_available_sync` = `on`
  - `data_replicate_buffer_size` = `16MB`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| A5-RC-02 | RC | 倒换脚本配置错误 | root_cause |
| A3-RC-02 | RC | 备DN同步落后超阈值致接管被拒 | root_cause |
| OB-034 | OB | 主备复制延迟持续升高 | intermediate |
| OB-035 | OB | WAL sender进程断开 | intermediate |
| OB-055 | OB | 备DN拒绝接管 | intermediate |
| OB-041 | OB | 集群进入不可用状态 | intermediate |
| OB-042 | OB | 客户端连接全部被拒绝 | intermediate |
| OB-044 | OB | 选主流程启动未完成 | intermediate |
| OB-048 | OB | 数据页checksum校验失败 | surface |

### 因果边

- **A5-RC-02** → **OB-034**: 容灾倒换脚本中错误地将主集群的同步模式从`SYNC`改为了`ASYNC`，导致主库提交事务后无需等待备库确认，主备复制延迟开始累积。
- **OB-034** → **OB-035**: 由于复制延迟持续升高，备库的replay_lsn严重落后于主库的sent_lsn。当主库发生短暂网络抖动时，WAL sender进程因长时间无法收到备库的ACK确认而超时断开。
- **OB-035** → **OB-055**: WAL sender断开后，主备复制链路中断。此时主库因硬件故障宕机，CM触发故障切换。备库在启动接管流程前检查自身数据同步状态，发现与旧主的同步差距（replay lag）远超`synchronous_standby_names`中配置的`most_available_sync`阈值，因此拒绝提升为主库。
- **OB-055** → **OB-041**: 由于唯一的备DN拒绝接管，整个数据分片（Shard）没有可用的主节点，导致该分片无法提供读写服务，集群进入不可用状态。
- **A3-RC-02** → **OB-055**: 备DN因同步落后超过配置的阈值，在CM发起选主时，其内部状态机判定自身数据不够新，不符合成为新主库的条件，因此主动拒绝接管请求。
- **OB-041** → **OB-042**: 集群进入不可用状态后，CN节点无法连接到可用的DN主节点来处理查询，因此CN开始拒绝新的客户端连接请求，返回连接错误。
- **OB-042** → **OB-044**: 客户端连接被拒绝的告警触发运维人员手动介入，尝试使用`cm_ctl switchover`命令强制切换。但由于备库拒绝接管，CM无法完成选主流程，选主状态一直停留在`starting`阶段。
- **OB-044** → **OB-048**: 在选主流程卡住期间，运维人员为尽快恢复服务，尝试使用`gs_ctl build`命令从旧主的数据目录重建备库。然而，旧主服务器因硬件故障已发生静默数据损坏（Silent Corruption），导致从该数据目录备份中恢复出的数据页存在checksum校验失败。

## 误导假设

### 假设 1: A5-RC-01 — 容灾网络中断致数据未同步

- 支持该假设的 OB: OB-034, OB-035
- 排除证据: DBA检查了主备节点间的网络监控（如ping、traceroute）和交换机日志，未发现网络中断或丢包率异常。同时，查询`pg_stat_replication`历史记录显示，在延迟升高期间`sent_lsn`和`write_lsn`仍在缓慢增长，说明网络链路并未完全中断，只是同步模式被更改。

### 假设 2: A5-RC-03 — 备集群数据未追齐主集群

- 支持该假设的 OB: OB-034, OB-055
- 排除证据: DBA检查了容灾演练日志和监控，发现备集群在倒换前最后一次健康检查显示`replay_lsn`与主集群的`flush_lsn`差距在MB级别（通过`select pg_current_wal_flush_lsn(), replay_lsn from pg_stat_get_wal_receiver();`在备库查询），属于可接受范围，并非长期未同步。问题根源是倒换时触发的同步模式变更，而非长期的数据差距。

## 诊断过程

### 告警触发 [T+0m]

在尝试从故障主DN重建备DN时，`gs_ctl build`进程报错退出，日志显示'page verification failed, calculated checksum XXXX but expected YYYY'，提示数据页checksum校验失败。

**观察到的现象**: OB-048

### 排查过程 [T+15m]

DBA首先回顾故障时间线。在checksum错误前，监控系统显示集群曾进入不可用状态，客户端连接全部失败。DBA登录CM服务器查看集群状态。

**观察到的现象**: OB-041, OB-042, OB-044, OB-055

**执行的命令**:

```sql
cm_ctl query -Cv
```

```sql
cm_ctl check
```

```sql
tail -100 /var/log/gaussdb/cm/cm_agent.log
```

**关键发现**: `cm_ctl query`显示其中一个DN分片状态为`Unavailable`，其备DN状态为`Standby`但拒绝提升。CM日志显示多次选主尝试均因备库拒绝而失败。

**考虑的假设**: A5-RC-01, A5-RC-03, A3-RC-02
**排除的假设**: A5-RC-01 (通过检查网络监控排除), A5-RC-03 (通过检查容灾同步日志排除)

### 根因确认 [T+60m]

DBA深入分析备库拒绝接管的原因。检查备库的`pg_log`，发现大量'WARNING: remote query failed: ERROR: could not connect to the primary server: FATAL: the standby's replication lag exceeds the maximum allowable lag'。这指向同步延迟超阈值。DBA进而审查在集群不可用前执行的容灾倒换演练脚本。

**确认根因**: A5-RC-02, A3-RC-02
**证据**: 1. 在倒换脚本中发现一行命令：`gs_guc reload -Z datanode -N all -I all -c "synchronous_standby_names='ANY 1(*)'"`。该命令意图设置通配符，但在GaussDB 6.0中，此语法实际将同步模式降级为了异步(`ASYNC`)，导致主备延迟失去控制。
2. 查询故障时间点前的`dbe_perf.replication_stat`视图历史快照，确认`sync_state`从`sync`变为了`async`，且`replay_lag`急剧上升至超过`most_available_sync`隐含的阈值（默认约16MB * 缓冲倍数）。
3. 旧主服务器的硬件诊断日志确认，在宕机前磁盘控制器报告了ECC纠错计数激增，表明存在静默数据损坏，这解释了从旧主备份恢复时出现checksum错误的原因。

### 修复措施

修复措施

**修复操作**:

- 1. 从健康的归档日志和基线备份中，使用正确的`gs_basebackup`和`gs_ctl build -b archive_xlog`命令重建受损的DN备库。
- 2. 修正容灾倒换脚本，将设置同步模式的命令改为正确的格式：`gs_guc reload -Z datanode -N all -I all -c \"synchronous_standby_names='ANY 1(dn_standby1)'\"`，并增加配置变更前的检查与回滚步骤。
- 3. 更换故障主DN服务器的磁盘硬件。
- 4. 在CM配置中明确设置`candidate_standby = on`的DN列表，并优化`synchronous_standby_names`和`most_available_sync`的阈值配置，使其更适应生产环境。
- 5. 建立容灾脚本变更的评审与预执行验证流程。
