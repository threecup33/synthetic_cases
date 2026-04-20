# CM仲裁节点配置错误导致集群无主，应用查询大面积超时

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `A3-RC-03_EP-QRY_L1` |
| 生成模式 | direct |
| 根因 | A3-RC-03 — CM配置错误致选主失败 |
| 表象入口 | OB-004 — 查询响应时间异常升高 |
| 入口组 | EP-QRY |
| 复杂度等级 | L2 (score=3) |
| 链路深度 | 2 |
| 涉及 OB 数 | 2 |
| 误导假设数 | 0 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 主备
- 节点数: 3
- 数据库版本: GaussDB 6.0
- 关键配置:
  - `enable_ssl` = `off`
  - `cms_enable_arbitration` = `on`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| A3-RC-03 | RC | CM配置错误致选主失败 | root_cause |
| OB-045 | OB | 集群进入无主状态 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | surface |

### 因果边

- **A3-RC-03** → **OB-045**: 集群管理器（CM）的仲裁节点（arbiter）配置错误，导致在DN主节点异常宕机后，CM无法正确协调剩余的备DN节点完成选主投票，选主流程无法达成多数派共识，集群长时间处于无主状态。
- **OB-045** → **OB-004**: 集群无主节点，所有DN均处于只读或不可用状态，无法处理任何写事务和部分读事务。应用发起的读写请求在等待数据库响应时超时，从应用视角表现为查询响应时间异常升高或完全失败。

## 诊断过程

### 告警触发 [T+0m]

DBA收到应用告警，大量业务查询出现超时，应用日志显示数据库连接正常但执行SQL时响应时间从毫秒级飙升至数十秒甚至超时。通过监控大盘观察到数据库集群整体TPS骤降，QPS中成功查询比例下降。

**观察到的现象**: OB-004

### 排查过程 [T+5m]

DBA首先尝试通过gsql连接数据库，发现连接可以建立，但执行简单查询如`SELECT 1;`也异常缓慢。检查`pg_stat_activity`视图，发现大量会话状态为‘idle in transaction’或‘active’，但执行时间远超正常范围。初步怀疑是锁竞争或资源瓶颈。

**观察到的现象**: OB-004, OB-045

**执行的命令**:

```sql
gsql -d postgres -c "SELECT datname, usename, state, query, now() - xact_start AS xact_duration FROM pg_stat_activity WHERE state != 'idle';"
```

```sql
gsql -d postgres -c "SELECT * FROM dbe_perf.wait_events;"
```

```sql
gsql -d postgres -c "SELECT pg_is_in_recovery();"
```

**关键发现**: 1. 大量会话的`xact_duration`很长。2. `wait_events`显示大量会话在等待‘LWLock’或‘ClientRead’。3. 关键发现：执行`pg_is_in_recovery()`返回`t`，表明当前连接的节点是备库。尝试连接其他节点IP，发现所有节点都返回`t`，意味着整个集群没有主库。

**考虑的假设**: B3-RC-01, A3-RC-01, A3-RC-03
**排除的假设**: B3-RC-01: 长事务持锁导致阻塞。检查了锁视图(`pg_locks`)，未发现广泛的AccessExclusiveLock等待。, A3-RC-01: 网络抖动导致选主超时。检查操作系统日志和网络监控，在故障时间点附近未发现网络丢包或中断告警。

### 根因确认 [T+15m]

确认集群处于无主状态后，立即检查集群管理器（CM）状态。使用cm_ctl查询集群状态，发现CM服务运行正常，但显示集群状态为‘Unavailable’，且DN实例状态异常。进一步检查CM的日志和配置文件。

**确认根因**: A3-RC-03
**证据**: 1. 执行`cm_ctl query -Cvid`显示，两个DN的状态均为‘Unknown’，且`cluster_state`为‘Unavailable’。2. 检查CM日志`/var/log/cm/cm_agent.log`，发现持续打印错误日志“arbitration role is invalid”和“arbitration vote failed”。3. 检查CM配置文件`/gaussdb/app/cm/cm_server/cm_server.conf`，发现参数`cms_enable_arbitration`设置为`on`，但下面配置的仲裁节点IP`cms_arbitration_member`指向了一个不存在或未启动CM服务的IP地址。这个错误的配置导致在原有主DN（node1）故障后，存活的备DN（node2, node3）和错误的仲裁节点无法形成有效的多数派（2+1 > 3/2），选主流程永远无法完成。

### 修复措施

修正CM的错误配置，并手动触发集群恢复。

**修复操作**:

- 1. 登录CM主节点，停止CM服务：`cm_ctl stop`。
- 2. 编辑`cm_server.conf`，将`cms_arbitration_member`参数修正为正确的、可通信的第三方节点IP，或暂时将`cms_enable_arbitration`设置为`off`（取决于环境规划）。
- 3. 重新启动CM服务：`cm_ctl start`。
- 4. CM启动后，使用`cm_ctl switchover -n <node_id>`手动指定一个健康的DN节点提升为主库。
- 5. 验证集群状态：`cm_ctl query -Cvid`显示集群状态恢复为‘Normal’，且有一个DN角色为‘Primary’。
- 6. 应用端验证查询响应时间恢复正常。
