# CM配置错误抑制选主致集群无主与查询超时

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `A3-RC-03_EP-QRY_L3` |
| 生成模式 | direct |
| 根因 | A3-RC-03 — CM配置错误致选主失败 |
| 表象入口 | OB-004 — 查询响应时间异常升高 |
| 入口组 | EP-QRY |
| 复杂度等级 | L2 (score=7) |
| 链路深度 | 4 |
| 涉及 OB 数 | 5 |
| 误导假设数 | 1 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 分布式
- 节点数: 3
- 数据库版本: GaussDB 6.0
- 关键配置:
  - `cms_enable_failover` = `off`
  - `replconninfo1` = `'localhost=192.168.1.11 localport=26001 localheartbeatport=26002 remotehost=192.168.1.12 remoteport=26001 remoteheartbeatport=26002'`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| A3-RC-03 | RC | CM配置错误致选主失败 | root_cause |
| OB-044 | OB | 选主流程启动未完成 | intermediate |
| OB-045 | OB | 集群进入无主状态 | intermediate |
| OB-041 | OB | 集群进入不可用状态 | intermediate |
| OB-042 | OB | 客户端连接全部被拒绝 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | surface |

### 因果边

- **A3-RC-03** → **OB-044**: CM（Cluster Manager）的配置文件中，`cms_enable_failover`参数被错误地设置为`off`，导致当主DN故障时，CM无法自动触发选主流程，选主流程被抑制，无法完成。
- **OB-044** → **OB-045**: 由于选主流程被抑制，集群中所有DN节点都无法成功晋升为主节点，导致整个集群在一段时间内没有任何一个DN节点处于Primary状态，形成无主状态。
- **OB-045** → **OB-041**: 在无主状态下，所有DN节点都无法提供读写服务，CN节点无法连接到可用的主DN，导致整个集群对外表现为不可用。
- **OB-041** → **OB-042**: 集群不可用状态导致CN节点上的监听端口虽然开放，但内部连接池无法建立与任何DN的有效连接，所有新的客户端连接请求都被CN拒绝，返回连接失败错误。
- **OB-042** → **OB-004**: 应用端连接池持续尝试重连，但均被拒绝。部分已建立的连接在尝试执行查询时，因后端无可用DN而长时间等待或立即失败，从应用视角看，表现为查询响应时间急剧升高直至超时。

## 误导假设

### 假设 1: A3-RC-01 — 网络抖动致选主超时

- 支持该假设的 OB: OB-039, OB-044
- 排除证据: DBA使用`cm_ctl query`检查CM状态，发现CM进程本身运行正常，且通过`ping`和`ss -tunlp`命令检查各DN节点间网络连通性和端口监听状态，均未发现丢包或端口不通的情况。同时，查看CM日志`/var/log/gaussdb/cm/cm_agent-*.log`，未发现频繁的心跳超时或网络重连记录，排除了网络抖动导致选主超时的可能。

## 诊断过程

### 告警触发 [T+0m]

DBA收到应用监控告警，显示核心业务接口平均响应时间从正常的50ms飙升至5秒以上，大量请求超时。应用日志显示数据库连接异常和查询执行超时错误。

**观察到的现象**: OB-004

### 排查过程 [T+5m]

DBA首先尝试通过gsql连接CN节点，发现连接缓慢且经常失败。登录CN节点后，检查数据库进程和连接状态。

**观察到的现象**: OB-005, OB-041, OB-045

**执行的命令**:

```sql
gsql -d postgres -p 25308 -c "SELECT * FROM dbe_perf.session_stat_activity WHERE state='active';"
```

```sql
netstat -anp | grep :25308
```

```sql
cm_ctl query -Cvid
```

**关键发现**: 1. `gsql`连接CN成功，但执行任何查询都长时间无返回（OB-005）。2. `session_stat_activity`显示大量`active`状态的会话，但`wait_event`多为`ClientRead`或`DN connect`。3. `cm_ctl query`显示集群状态为`Unavailable`，且所有DN的`instance_role`均为`Unknown`或`Standby`，没有`Primary`。

**考虑的假设**: A3-RC-01, A3-RC-03
**排除的假设**: A3-RC-01 (通过检查网络和CM日志，未发现网络问题)

### 根因确认 [T+25m]

排除了网络问题后，DBA深入检查CM的配置和日志，探究选主流程为何没有成功产生新的主DN。

**确认根因**: A3-RC-03
**证据**: DBA检查CM主节点的配置文件`/gaussdb/app/data/cm/cm_server.conf`，发现关键参数`cms_enable_failover`被设置为`off`。同时，查看CM服务器日志`/var/log/gaussdb/cm/cm_server-*.log`，发现如下关键条目：`[FATAL] failover is disabled, cannot start failover process.` 这证实了当原主DN（dn_6001）故障后，CM因配置禁止而根本没有启动故障切换和选主流程，导致集群一直处于无主状态。

### 修复措施

修复CM配置并手动恢复集群。

**修复操作**:

- 1. 登录CM主节点，修改`/gaussdb/app/data/cm/cm_server.conf`，将`cms_enable_failover`参数设置为`on`。
- 2. 重启CM服务使配置生效：`cm_ctl restart -n <CM主节点>`。
- 3. 重启后，使用`cm_ctl switchover -D <目标DN数据目录>`命令，手动指定一个健康的备DN提升为主节点。
- 4. 使用`cm_ctl query -Cvid`验证集群状态恢复为`Normal`，并确认有且仅有一个DN角色为`Primary`。
- 5. 通知应用团队验证业务恢复情况。
