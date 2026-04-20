# 分布式GaussDB集群因网络分区导致多数派DN失联引发复制延迟告警

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `A1-RC-02_EP-REP_L3` |
| 生成模式 | direct |
| 根因 | A1-RC-02 — 网络分区致多数派DN失联 |
| 表象入口 | OB-034 — 主备复制延迟持续升高 |
| 入口组 | EP-REP |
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
  - `max_connections` = `5000`
  - `wal_sender_timeout` = `60s`
  - `replconninfo1` = `localhost:26001 localhost:26002`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| A1-RC-02 | RC | 网络分区致多数派DN失联 | root_cause |
| OB-039 | OB | 多个DN心跳连续超时 | intermediate |
| OB-040 | OB | CM检测到DN下线 | intermediate |
| OB-041 | OB | 集群进入不可用状态 | intermediate |
| OB-035 | OB | WAL sender进程断开 | intermediate |
| OB-034 | OB | 主备复制延迟持续升高 | surface |

### 因果边

- **A1-RC-02** → **OB-039**: 网络分区导致集群内多个DN节点之间无法正常交换心跳包，CM组件连续多次检测不到对端响应，记录心跳超时。
- **OB-039** → **OB-040**: CM（Cluster Manager）根据连续的心跳超时判断这些DN节点已失联，将其状态标记为下线，并更新集群状态视图。
- **OB-040** → **OB-041**: 在分布式部署中，当CM检测到超过半数的DN节点下线时，集群无法满足多数派（quorum）要求，CM会触发保护机制，将整个集群状态置为不可用，阻止新的读写操作。
- **OB-041** → **OB-035**: 集群进入不可用状态后，主DN上的WAL sender进程会因集群协调服务（CM）的指令或内部状态异常而主动断开与备DN的连接，停止发送WAL日志。
- **OB-035** → **OB-034**: WAL sender进程断开导致主库产生的WAL日志无法传输到备库，备库的replay_lsn停滞不前，而主库的sent_lsn持续增长，表现为复制延迟持续升高直至无限大。

## 误导假设

### 假设 1: A1-RC-01 — DN工作负载内存突增超出上限

- 支持该假设的 OB: OB-041
- 排除证据: 通过gsql连接到尚可访问的CN节点，查询dbe_perf.session_memory_detail和dbe_perf.memory_node_detail视图，发现各DN节点的内存使用率（process_memory, shared_memory）均在正常水位（<70%），且无OOM Killer触发的系统日志。同时，检查pg_log中故障时间点附近的日志，未发现‘memory is temporarily unavailable’或‘out of memory’等内存不足的错误信息。排除了内存突增导致进程崩溃或CM主动驱逐节点的可能。

## 诊断过程

### 告警触发 [T+0m]

监控平台触发告警，显示生产集群的多个业务备库复制延迟（replay_lag）持续升高，已超过10分钟。同时，应用侧反馈部分查询超时。

**观察到的现象**: OB-034

### 排查过程 [T+5m]

DBA首先尝试通过gsql连接主CN，检查复制状态和集群健康度。发现连接缓慢，部分查询超时。执行cm_ctl query命令查看集群状态。

**观察到的现象**: OB-035, OB-040, OB-041

**执行的命令**:

```sql
gsql -d postgres -p 25308 -c "SELECT * FROM pg_stat_replication;"
```

```sql
cm_ctl query -Cvid
```

**关键发现**: 1. pg_stat_replication中部分WAL sender进程state为‘startup’或直接消失。2. cm_ctl query结果显示集群状态为‘Unavailable’，且3个DN节点（DN1, DN3, DN4）状态显示为‘Down’。

**考虑的假设**: A1-RC-01, A1-RC-02
**排除的假设**: A1-RC-01：通过检查内存视图和日志，未发现内存异常。

### 根因确认 [T+20m]

排除内存问题后，重点转向网络和节点间通信。登录到CM主节点和状态为Down的DN节点，检查网络连通性和CM日志。

**确认根因**: A1-RC-02
**证据**: 1. 在CM主节点执行`ping`和`telnet`到DN1、DN3、DN4的CM端口均失败，但到其他DN节点正常。2. 检查`/var/log/cm/cm_agent.log`，发现大量错误日志：‘[FATAL] connect to agent on node DN1 port %port failed, detail: Connection timed out’。3. 进一步检查机房网络设备日志，确认在故障时间点，连接DN1、DN3、DN4所在机架的核心交换机的一个光纤模块出现故障，导致该区域网络分区。网络分区使得这三个DN节点与集群其他节点（包括CM主节点和多数派DN）失联，构成多数派故障。

### 修复措施

修复网络硬件，恢复集群服务。

**修复操作**:

- 1. 联系网络团队更换故障的光纤模块。
- 2. 网络恢复后，在CM主节点使用`cm_ctl start -n DN1,DN3,DN4`命令逐个启动下线的DN节点。
- 3. 启动后，使用`cm_ctl switchover`或等待集群自动同步，恢复主备复制关系。
- 4. 验证`cm_ctl query`集群状态恢复为‘Normal’，并通过`gsql`检查`pg_stat_replication`确认复制延迟已消除。
