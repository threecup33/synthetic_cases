# CM配置错误导致主备切换失败，集群陷入无主不可用状态

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `A3-RC-03_EP-CLU_L3` |
| 生成模式 | direct |
| 根因 | A3-RC-03 — CM配置错误致选主失败 |
| 表象入口 | OB-041 — 集群进入不可用状态 |
| 入口组 | EP-CLU |
| 复杂度等级 | L2 (score=7) |
| 链路深度 | 4 |
| 涉及 OB 数 | 5 |
| 误导假设数 | 1 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 分布式
- 节点数: 5
- 数据库版本: GaussDB 6.0
- 关键配置:
  - `cms_enable_failover` = `off`
  - `replconninfo1` = `localhost:26001 localport=26002 localheartbeatport=26005`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| A3-RC-03 | RC | CM配置错误致选主失败 | root_cause |
| OB-044 | OB | 选主流程启动未完成 | intermediate |
| OB-045 | OB | 集群进入无主状态 | intermediate |
| OB-042 | OB | 客户端连接全部被拒绝 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | intermediate |
| OB-041 | OB | 集群进入不可用状态 | surface |

### 因果边

- **A3-RC-03** → **OB-044**: CM（Cluster Manager）的配置文件中，`cms_enable_failover`参数被错误地设置为`off`，导致主DN故障后，CM无法自动触发选主流程。
- **OB-044** → **OB-045**: 由于选主流程无法完成，集群中没有任何一个DN节点能够成功晋升为主DN，导致整个集群处于没有主节点的状态。
- **OB-045** → **OB-042**: 在无主状态下，CN节点无法找到可用的主DN来路由写请求和强一致性读请求，因此CN会拒绝所有新的客户端连接请求。
- **OB-045** → **OB-004**: 部分已建立的连接，其查询请求因无法找到主DN而长时间等待或重试，导致应用端感知的查询响应时间急剧升高。
- **OB-042** → **OB-041**: 客户端连接被全部拒绝，意味着数据库服务对外完全中断，从业务视角看，集群已进入不可用状态。
- **OB-004** → **OB-041**: 所有查询请求要么被拒绝，要么响应时间极长，无法完成业务操作，综合表现为集群服务不可用。

## 误导假设

### 假设 1: A3-RC-01 — 网络抖动致选主超时

- 支持该假设的 OB: OB-039, OB-044
- 排除证据: 通过`cm_ctl query -Cv`检查CM状态，发现CM进程本身运行正常，且通过`ping`和`cm_ctl check -B`命令检查DN节点间网络连通性，延迟和丢包率均在正常范围内，排除了网络问题导致心跳超时和选主失败的可能性。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发“集群状态异常”告警。DBA尝试通过gsql连接数据库，发现连接被拒绝。业务系统报告所有数据库操作超时或失败。

**观察到的现象**: OB-041

### 排查过程 [T+5m]

DBA首先登录到其中一个CN节点，尝试检查集群状态。发现gsql连接本地端口被拒绝。转而使用cm_ctl工具检查集群管理状态。初步怀疑是网络问题或DN进程异常导致选主失败。

**观察到的现象**: OB-042, OB-041, OB-044

**执行的命令**:

```sql
gsql -d postgres -p 25308 -U omm
```

```sql
cm_ctl query -Cv
```

```sql
cm_ctl check -B
```

```sql
ping -c 5 DN_IP
```

**关键发现**: 1. gsql连接CN失败，报错“Connection refused”。2. `cm_ctl query -Cv`显示CM进程状态为“Normal”，但集群状态显示为“Unavailable”。3. `cm_ctl check -B`显示所有DN节点基础通信正常。4. 网络ping测试无丢包，延迟正常。

**考虑的假设**: A3-RC-01, A3-RC-03
**排除的假设**: A3-RC-01 (网络检查正常，排除网络抖动)

### 根因确认 [T+20m]

排除了网络问题后，DBA深入检查CM的配置和日志。重点查看CM的配置文件以及选主相关的日志记录，以确定选主流程为何没有完成。

**确认根因**: A3-RC-03
**证据**: 1. 查看CM日志`/var/log/gaussdb/cm/cm_agent-xxx.log`，发现大量日志显示“Failover is disabled, skip failover process”。2. 检查CM配置文件`/gaussdb/app/bin/cluster_static_config`，发现参数`cms_enable_failover`的值为`off`。3. 与标准配置模板对比，确认该参数在生产环境中应设置为`on`以启用自动故障切换功能。此错误配置导致主DN故障后，CM未启动选主流程。

### 修复措施

修正CM配置，并手动恢复集群服务。

**修复操作**:

- 1. 使用`cm_ctl set --param --paramfile --agent`命令，在线将`cms_enable_failover`参数修改为`on`。
- 2. 执行`cm_ctl switchover -n <备DN节点名>`，手动指定一个健康的备DN提升为主DN。
- 3. 使用`cm_ctl query -Cv`和`gsql`验证集群状态恢复为“Normal”且可正常连接。
- 4. 更新配置管理流程，将`cms_enable_failover`纳入关键配置检查清单。
