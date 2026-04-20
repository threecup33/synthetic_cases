# 主DN宕机后因备库复制延迟过高导致集群无主故障

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `A3-RC-02_EP-REP_L4` |
| 生成模式 | direct |
| 根因 | A3-RC-02 — 备DN同步落后超阈值致接管被拒 |
| 表象入口 | OB-034 — 主备复制延迟持续升高 |
| 入口组 | EP-REP |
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
  - `autovacuum` = `on`
  - `autovacuum_vacuum_cost_limit` = `200`
  - `synchronous_standby_names` = `ANY 1(*)`
  - `recovery_min_apply_delay` = `0`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| A3-RC-02 | RC | 备DN同步落后超阈值致接管被拒 | root_cause |
| B1-RC-06 | RC | autovacuum清理速率追不上写入产生死元组速率 | root_cause |
| OB-007 | OB | 死元组比例超过阈值 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | intermediate |
| OB-005 | OB | 语句长时间running无进展 | intermediate |
| OB-036 | OB | 备库replay_lsn落后于sent_lsn | intermediate |
| OB-055 | OB | 备DN拒绝接管 | intermediate |
| OB-045 | OB | 集群进入无主状态 | surface |
| OB-034 | OB | 主备复制延迟持续升高 | surface |

### 因果边

- **B1-RC-06** → **OB-007**: 业务高峰期对核心表进行大批量UPDATE/DELETE，产生大量死元组。autovacuum进程因清理速度慢（受限于autovacuum_vacuum_cost_limit等参数），无法及时清理，导致死元组比例持续上升。
- **OB-007** → **OB-004**: 表上死元组过多，导致对该表的查询（即使是索引扫描）需要扫描大量无效元组，增加了I/O和CPU开销，查询响应时间显著变慢。
- **OB-004** → **OB-005**: 部分复杂查询（如涉及多表JOIN和聚合）在死元组比例高的表上执行，执行计划效率低下，导致查询长时间处于running状态，无法完成。
- **OB-005** → **OB-036**: 备库在回放主库产生的WAL日志时，需要应用这些长时间运行的事务产生的WAL记录。由于备库回放是单线程的，回放这些大事务或慢查询对应的WAL记录会消耗大量时间，导致replay_lsn追赶sent_lsn的速度变慢，复制延迟持续升高。
- **A3-RC-02** → **OB-055**: 主DN（Primary）因硬件故障（如磁盘I/O错误）意外宕机。CM（Cluster Manager）触发选主流程，但备DN（Standby）检测到自身replay_lsn与旧主DN的flush_lsn差距超过配置的同步阈值（如同步模式下的`synchronous_standby_names`要求或健康检查阈值），为确保数据一致性，备DN拒绝提升自己为主DN。
- **OB-036** → **OB-055**: 由于复制延迟持续升高（OB-036），在主DN宕机时，备DN的replay_lsn已经显著落后于主DN最新的flush_lsn。这个落后的差距超过了集群配置的允许接管的最大延迟阈值，触发了备DN的自我保护机制，拒绝接管。
- **OB-055** → **OB-045**: 所有可用的备DN均因同步落后而拒绝接管，CM无法在法定节点数内选举出新的主DN，导致该分片（Shard）或整个集群（单主备场景）进入无主状态，无法提供读写服务。
- **OB-045** → **OB-034**: 集群进入无主状态后，WAL发送和接收进程全部停止，监控系统检测不到新的WAL传输进度，因此复制延迟指标（sent_lsn - replay_lsn）不再更新但显示为最大值或持续告警状态，从监控视角看表现为‘复制延迟持续升高’的告警一直存在。

## 误导假设

### 假设 1: A3-RC-01 — 网络抖动致选主超时

- 支持该假设的 OB: OB-039, OB-040
- 排除证据: DBA使用 `cm_ctl query` 和 `ping` 命令检查CM节点与各DN节点间的网络连通性，发现均正常，无丢包或延迟突增。检查 `/var/log/messages` 及CM日志 (`/opt/huawei/wisequery/log/cm/*`)，未发现网络接口flapping或心跳包超时的相关记录。CM日志显示选主流程已触发，但卡在备DN状态检查阶段，而非选举超时。

### 假设 2: A3-RC-03 — CM配置错误致选主失败

- 支持该假设的 OB: OB-044
- 排除证据: DBA检查CM配置文件 (`/opt/huawei/wisequery/cluster/config/cm_config.ini`)，确认 `vote_num`、`quorum` 等参数配置与当前存活节点数一致。使用 `cm_ctl check -B` 进行配置校验，返回结果正常。CM日志显示选主流程已成功启动（`starting leader election`），并收到了备DN的响应，但响应内容为‘同步状态不满足提升条件’，表明流程因DN自身状态而失败，非CM配置错误。

## 诊断过程

### 告警触发 [T+0m]

监控平台连续告警：1) DN分片 group_1 主备复制延迟持续超过5分钟。2) 随后告警升级，显示集群状态异常，部分分片不可用。应用侧反馈连接数据库报错“无法连接到服务器”。

**观察到的现象**: OB-034, OB-041

### 排查过程 [T+5m]

DBA首先登录运维平台，使用 cm_ctl 命令检查集群状态。发现分片 group_1 状态为“Unavailable”，其主DN显示“Down”，备DN显示“Standby”但健康状态为“Normal”。尝试连接该分片主端口失败。

**观察到的现象**: OB-040, OB-043

**执行的命令**:

```sql
cm_ctl query -Cvid group_1
```

```sql
gsql -h <原主DN_IP> -p 40000 -d postgres -U omm -c 'select 1;'
```

**关键发现**: cm_ctl 显示 group_1 主DN (node_id: 1) 状态为 Down，备DN (node_id: 2) 状态为 Standby。集群处于降级运行状态。gsql 连接原主DN超时。

**考虑的假设**: A3-RC-01, A3-RC-03
**排除的假设**: A3-RC-01 (通过检查网络和CM日志排除), A3-RC-03 (通过检查CM配置和日志排除)

### 排查过程 [T+15m]

深入分析备DN为何没有接管。查询备DN的日志，并检查其复制状态和表状态。发现故障前复制延迟已经很高，且核心业务表死元比例异常。

**观察到的现象**: OB-055, OB-036, OB-007

**执行的命令**:

```sql
ssh omm@standby_dn_ip 'tail -100 /var/log/gaussdb/omm/pg_log/postgresql-*.log | grep -E "rejecting promotion|同步落后"'
```

```sql
gsql -h standby_dn_ip -p 40000 -d postgres -U omm -c "SELECT application_name, client_addr, state, sent_lsn, write_lsn, flush_lsn, replay_lsn, write_lag, flush_lag, replay_lag FROM pg_stat_replication;"
```

```sql
gsql -h standby_dn_ip -p 40000 -d postgres -U omm -c "SELECT schemaname, relname, n_live_tup, n_dead_tup, round(n_dead_tup::float/(n_live_tup+n_dead_tup+1)*100,2) as dead_ratio FROM pg_stat_user_tables WHERE n_dead_tup > 1000 ORDER BY dead_ratio DESC LIMIT 5;"
```

**关键发现**: 1) 备DN日志中存在“rejecting promotion request because WAL replay is not up to date”记录。2) 查询 pg_stat_replication 显示 replay_lag 在故障前已累积至数十分钟。3) 核心订单表 `t_order` 的死元组比例高达45%。

**考虑的假设**: A3-RC-02, B1-RC-06

### 根因确认 [T+30m]

结合时间线分析：故障前，由于批量业务作业，`t_order`表产生大量死元组，autovacuum清理缓慢（B1-RC-06），导致查询变慢（OB-004/005），进而拖慢备库回放速度，复制延迟累积（OB-036）。当主DN因硬件故障宕机时，备DN因延迟超过内部阈值（A3-RC-02）而拒绝接管（OB-055），最终导致分片无主（OB-045）。

**确认根因**: A3-RC-02, B1-RC-06
**证据**: 1. 备DN日志明确记录因WAL replay落后而拒绝提升。2. 故障前监控截图显示 `t_order` 表死元组比例与 `replay_lag` 指标同步上升。3. 检查主DN宕机前最后时刻的WAL位置（通过归档日志或幸存节点信息）与备DN当前的replay位置，确认差距远超 `synchronous_commit` 和健康检查的容忍范围。

### 修复措施

1. 紧急恢复：在确认原主DN硬件故障无法短时间修复后，强制提升延迟较高的备DN为主DN（需业务方确认可接受少量数据丢失风险）。使用 `gs_ctl failover -D /path/to/standby/data` 并修改CM配置。2. 根本解决：优化 `t_order` 表的清理策略，临时调高 `autovacuum_vacuum_cost_limit`，并对该表执行手动 `VACUUM ANALYZE`。规划业务改造，将批量更新改为分批执行。3. 调整监控阈值，对核心表的死元组比例和复制延迟设置更严格的预警。

**修复操作**:

- gs_ctl failover -D /gaussdb/data/dn1 -m fast
- cm_ctl set --param --group group_1 --node 2 --key role --value primary
- gsql -c 'VACUUM ANALYZE t_order;'
- gs_guc reload -D /gaussdb/data/dn1 -c "autovacuum_vacuum_cost_limit=1000"
