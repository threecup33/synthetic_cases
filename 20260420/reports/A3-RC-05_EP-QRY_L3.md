# 备DN健康检查失败致集群无主与查询超时

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `A3-RC-05_EP-QRY_L3` |
| 生成模式 | direct |
| 根因 | A3-RC-05 — 备DN健康检查长期不通过 |
| 表象入口 | OB-004 — 查询响应时间异常升高 |
| 入口组 | EP-QRY |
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
  - `enable_health_check` = `on`
  - `health_check_timeout` = `30s`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| A3-RC-05 | RC | 备DN健康检查长期不通过 | root_cause |
| OB-039 | OB | 多个DN心跳连续超时 | intermediate |
| OB-044 | OB | 选主流程启动未完成 | intermediate |
| OB-045 | OB | 集群进入无主状态 | intermediate |
| OB-041 | OB | 集群进入不可用状态 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | surface |

### 因果边

- **A3-RC-05** → **OB-039**: 由于备DN进程内部健康检查（如心跳、数据页校验）持续失败，导致其无法正常响应CM（Cluster Manager）发送的心跳探测，CM记录到多个心跳周期内该DN无响应。
- **OB-039** → **OB-044**: CM检测到备DN心跳连续超时，认为该节点异常，触发了集群的选主流程，尝试从剩余的可用节点中选举新的主DN。
- **OB-044** → **OB-045**: 在选主过程中，CM发现备DN因健康检查不通过而拒绝参与投票或拒绝接管主角色，导致无法达成多数派共识，选主流程反复启动但始终无法成功完成，集群陷入无主状态。
- **OB-045** → **OB-041**: DN无主状态意味着该数据分片没有可提供读写服务的节点，CN（Coordinator Node）无法将查询路由到有效的DN，导致整个集群对该分片数据的访问能力丧失，集群进入不可用状态。
- **OB-041** → **OB-004**: CN在尝试执行涉及该无主分片的查询时，会长时间等待DN响应或收到DN不可用的错误，最终表现为查询超时或响应时间急剧升高，应用端感知为性能严重退化。

## 误导假设

### 假设 1: A3-RC-01 — 网络抖动致选主超时

- 支持该假设的 OB: OB-039, OB-044
- 排除证据: DBA使用 `ping` 和 `cm_ctl query -Cv` 检查了CM与各DN节点间的网络连通性，发现RTT稳定在1ms以内且无丢包。同时，检查CM日志（`/var/log/cm/cm_agent-xxx.log`）未发现网络超时相关的错误，只有备DN自身状态报告为 `UNHEALTHY` 的记录，排除了网络问题。

## 诊断过程

### 告警触发 [T+0m]

业务应用监控告警显示，核心交易系统的多个查询接口响应时间（P99）从正常的50ms内飙升至10秒以上，大量请求超时失败。用户投诉无法完成交易。

**观察到的现象**: OB-004

### 排查过程 [T+5m]

DBA首先通过CN节点连接数据库，检查当前活动会话和慢查询。发现大量查询状态为‘active’但执行时间远超预期，且等待事件多为‘DN connect wait’。初步怀疑是某个DN节点异常。

**观察到的现象**: OB-005, OB-041

**执行的命令**:

```sql
gsql -d postgres -c "SELECT * FROM dbe_perf.session_stat WHERE state='active' AND duration > 5000000;"
```

```sql
gsql -d postgres -c "SELECT nodename, node_port, state FROM pgxc_node WHERE node_type='D';"
```

**关键发现**: 发现一个名为‘dn_002’的DN节点，其状态在查询结果中显示为‘unknown’。大量慢查询都在等待与dn_002建立连接或等待其返回数据。

**考虑的假设**: A3-RC-01, A3-RC-05
**排除的假设**: A3-RC-01 (通过检查网络连通性和CM日志排除)

### 根因确认 [T+25m]

DBA登录到CM管理节点，使用cm_ctl工具详细检查集群状态和dn_002的日志。重点关注CM的决策日志和DN自身的健康检查输出。

**执行的命令**:

```sql
cm_ctl query -Cvid
```

```sql
ssh dn_002_host "tail -100 /gaussdb/data/dn_002/pg_log/postgresql-$(date +%Y-%m-%d).log"
```

```sql
ssh dn_002_host "cat /gaussdb/data/dn_002/gs_profile/health_check.log"
```

**确认根因**: A3-RC-05
**证据**: 1. `cm_ctl query` 显示 dn_002 状态为 `Down`，CM日志显示其心跳连续超时（OB-039），并已触发多次选主流程（OB-044），但均因备节点‘拒绝接管’而失败（OB-055），集群处于‘无主’状态（OB-045）。2. 在dn_002节点的 `health_check.log` 中发现持续的错误条目：‘Data page checksum verification failed for block xxx of relation yyy’，表明内部数据页健康检查持续失败。3. DN的postgresql日志中，在进程退出前有大量‘WARNING: health check thread reported failure’的日志。这证实了备DN因自身数据页校验失败，导致健康检查长期不通过，无法满足成为主节点的条件，进而使选主流程卡住。

### 修复措施

由于是单DN数据页损坏，且集群已无主，采取重建该DN的方式恢复。

**修复操作**:

- 使用 `cm_ctl set --mode=failover --node=dn_002` 强制CM将dn_002标记为不可用，避免其干扰选主。
- 从集群中删除损坏的dn_002节点：`cm_ctl del --node=dn_002`。
- 使用 `gs_ctl build -b full -D /gaussdb/data/dn_002 -p port -h primary_dn_host`，从当前主DN（或另一个健康的备DN）全量重建数据目录。
- 将重建好的dn_002节点重新加入集群：`cm_ctl add --node=dn_002`。
- 监控CM日志，确认选主成功，新主DN上线，集群状态恢复为‘Normal’。
- 后续计划：增加对health_check.log的监控告警，并定期使用 `gs_check` 工具进行数据一致性校验。
