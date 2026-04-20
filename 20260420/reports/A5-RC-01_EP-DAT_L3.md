# 容灾网络中断致备库数据落后，强制切换后触发数据页校验失败

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `A5-RC-01_EP-DAT_L3` |
| 生成模式 | direct |
| 根因 | A5-RC-01 — 容灾网络中断致数据未同步 |
| 表象入口 | OB-048 — 数据页checksum校验失败 |
| 入口组 | EP-DAT |
| 复杂度等级 | L2 (score=7) |
| 链路深度 | 4 |
| 涉及 OB 数 | 5 |
| 误导假设数 | 1 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 分布式
- 节点数: 6
- 数据库版本: GaussDB 6.0
- 关键配置:
  - `enable_data_replicate` = `on`
  - `replconninfo1` = `'localhost=192.168.100.10 localport=5432 remotehost=192.168.200.10 remoteport=5432'`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| A5-RC-01 | RC | 容灾网络中断致数据未同步 | root_cause |
| OB-034 | OB | 主备复制延迟持续升高 | intermediate |
| OB-035 | OB | WAL sender进程断开 | intermediate |
| OB-039 | OB | 多个DN心跳连续超时 | intermediate |
| OB-040 | OB | CM检测到DN下线 | intermediate |
| OB-048 | OB | 数据页checksum校验失败 | surface |

### 因果边

- **A5-RC-01** → **OB-034**: 容灾网络中断导致主集群与容灾备集群之间的WAL日志无法正常传输，备集群接收到的WAL日志流中断，导致复制延迟持续升高且无法收敛。
- **OB-034** → **OB-035**: 由于网络中断，主集群的WAL sender进程无法与备集群的WAL receiver进程建立或维持TCP连接，导致WAL sender进程状态变为‘disconnected’或直接退出。
- **OB-035** → **OB-039**: WAL sender进程断开后，集群管理器（CM）用于监控DN节点间健康状态的心跳包（通过内部网络）也因同一网络故障而无法送达，导致多个DN节点报告心跳连续超时。
- **OB-039** → **OB-040**: CM在连续检测到多个DN节点心跳超时后，根据集群仲裁规则，判定这些DN节点已下线，并更新集群状态视图，触发集群降级或不可用告警。
- **OB-040** → **OB-048**: 在CM检测到DN下线后，运维人员尝试手动启动容灾切换。由于网络中断期间主集群仍在写入，备集群数据严重落后，切换后新主（原备）启动时，读取到的部分数据页版本过旧，与当前WAL日志记录不匹配，触发checksum校验失败错误，导致数据库无法正常启动提供服务。

## 误导假设

### 假设 1: A5-RC-02 — 倒换脚本配置错误

- 支持该假设的 OB: OB-040, OB-048
- 排除证据: DBA检查了容灾倒换脚本的配置文件和日志。使用 `cat /path/to/failover_script.conf` 和 `tail -100 /var/log/failover.log` 发现脚本参数（如VIP、端口、数据目录）均正确，且脚本在触发CM节点状态切换（`cm_ctl switchover -n <node_name>`）时执行成功，无权限或路径错误。故障发生在脚本执行后的数据库启动阶段，而非脚本执行阶段，排除了脚本配置错误导致切换失败的可能性。

## 诊断过程

### 告警触发 [T+0m]

DBA收到监控告警，显示容灾演练中，备集群在切换为主集群后启动失败，数据库日志（`/gaussdb/data/dn1/pg_log/postgresql-2024-*.log`）中频繁出现“invalid page in block %u of relation %s”错误，提示数据页checksum校验失败。客户端应用无法连接新主集群。

**观察到的现象**: OB-048

### 排查过程 [T+15m]

DBA首先登录故障的备集群（现尝试作为主集群启动），检查启动日志和集群状态。怀疑是切换过程或数据不一致导致。

**观察到的现象**: OB-040, OB-043, OB-034

**执行的命令**:

```sql
gs_ctl start -D /gaussdb/data/dn1 -Z datanode
```

```sql
cm_ctl query -Cvd
```

```sql
gsql -p 5432 -c "SELECT * FROM dbe_perf.global_replication_status WHERE standby_node='备集群旧DN1';"
```

**关键发现**: 1. `gs_ctl start` 命令卡住，随后日志报checksum错误。2. `cm_ctl query` 显示集群状态为“Degraded”，原主集群的多个DN被标记为“Down”。3. 通过gsql连接尚存活的CN节点，查询历史复制状态视图，发现故障前主备集群间的复制延迟（`replay_delay`）在某个时间点后从几秒激增至数万秒，且sent_lsn与replay_lsn差距巨大。

**考虑的假设**: A5-RC-02, A5-RC-01, A5-RC-03
**排除的假设**: A5-RC-02 (证据见red_herrings部分)

### 根因确认 [T+45m]

排除脚本问题后，DBA聚焦于网络和数据同步问题。检查主备集群间的网络连通性和历史WAL传输状态。

**确认根因**: A5-RC-01
**证据**: 1. 使用 `ping 192.168.200.10` 和 `telnet 192.168.200.10 5432` 测试，发现当前容灾网络链路不通。2. 查询主集群历史日志（`/gaussdb/data/dn1/pg_log/`），发现大量“could not send data to WAL stream: Connection timed out”和“replication connection terminated”错误，时间点与复制延迟开始增长的时间点吻合。3. 检查主集群的 `pg_stat_replication` 历史快照（如有监控），确认WAL sender进程状态在故障时段变为‘disconnected’。4. 网络团队确认，在容灾演练前，连接主备数据中心的专线因物理光缆被意外挖断，中断时间超过12小时，导致主集群产生的WAL日志完全无法同步到备集群。备集群数据严重落后，不满足切换条件。强制切换后，备集群基于陈旧的数据页应用中断期间产生的WAL，引发数据不一致和checksum错误。

### 修复措施

修复网络并重建容灾备库。

**修复操作**:

- 1. 协调网络团队紧急修复主备数据中心之间的物理光缆，恢复网络连通性。
- 2. 放弃当前损坏的备集群数据目录。使用 `gs_basebackup -h <原主集群VIP> -p 5432 -D /gaussdb/data/new_dn1 -Fp -Xs -v` 从主集群重新拉取一份完整的基础备份。
- 3. 修改容灾切换流程，增加严格的“数据延迟检查”步骤，在 `replay_lag` 超过可接受阈值（如10分钟）时禁止自动或手动切换，并发出告警。
- 4. 加强网络链路的监控，对中断设置更短的告警阈值。
