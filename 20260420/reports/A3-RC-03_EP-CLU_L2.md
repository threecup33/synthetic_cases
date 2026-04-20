# CM仲裁模式配置错误导致主备切换失败，集群不可用

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `A3-RC-03_EP-CLU_L2` |
| 生成模式 | direct |
| 根因 | A3-RC-03 — CM配置错误致选主失败 |
| 表象入口 | OB-041 — 集群进入不可用状态 |
| 入口组 | EP-CLU |
| 复杂度等级 | L2 (score=5) |
| 链路深度 | 3 |
| 涉及 OB 数 | 3 |
| 误导假设数 | 0 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 主备
- 节点数: 3
- 数据库版本: openGauss 5.0.0
- 关键配置:
  - `max_connections` = `500`
  - `shared_buffers` = `16GB`
  - `synchronous_commit` = `on`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| A3-RC-03 | RC | CM配置错误致选主失败 | root_cause |
| OB-044 | OB | 选主流程启动未完成 | intermediate |
| OB-045 | OB | 集群进入无主状态 | intermediate |
| OB-041 | OB | 集群进入不可用状态 | surface |

### 因果边

- **A3-RC-03** → **OB-044**: CM（Cluster Manager）的仲裁节点配置（如`cm_server_arbitrate_mode`）或节点角色配置（如`cm_agent`的`node_id`）错误，导致在检测到主DN故障后，无法正确识别法定多数派或无法协调各节点启动有效的选主投票流程，选主流程在初始化阶段即失败。
- **OB-044** → **OB-045**: 选主流程无法完成，意味着集群内没有节点能成功晋升为新的主DN。所有DN节点均处于等待或备机状态，没有可提供读写服务的Primary节点，导致集群进入无主状态。
- **OB-045** → **OB-041**: 在无主状态下，所有CN节点无法连接到可用的主DN，任何需要访问数据的业务查询（包括简单的健康检查查询）都会失败，客户端连接全部被拒绝或超时，整个集群丧失服务能力，进入不可用状态。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发集群状态告警，显示集群服务不可用。通过gsql尝试连接CN节点执行`SELECT 1;`失败，返回连接超时错误。集群管理界面显示所有DN节点状态异常。

**观察到的现象**: OB-041

### 排查过程 [T+5m]

登录到其中一个节点，首先检查数据库进程状态和CM状态。

**观察到的现象**: OB-045, OB-044

**执行的命令**:

```sql
cm_ctl query -Cv
```

```sql
gs_ctl query -D /gaussdb/data/dn1
```

```sql
tail -100 /var/log/gaussdb/cm/cm_agent.log
```

```sql
tail -100 /var/log/gaussdb/cm/cm_server.log
```

**关键发现**: `cm_ctl query`命令显示集群状态为`Unavailable`。`gs_ctl query`显示本地DN进程运行正常，但角色为`Standby`，且未连接到主库。CM Agent日志显示其运行正常。CM Server日志中频繁出现选举相关的错误信息，如`arbitration mode check failed`和`cannot reach consensus for primary election`。

**考虑的假设**: A3-RC-01, A3-RC-02, A3-RC-03
**排除的假设**: A3-RC-01：检查系统日志（`/var/log/messages`）及网络监控，未发现网络丢包或中断记录，且各节点间基础网络连通性（ping）测试正常，排除网络抖动。, A3-RC-02：通过`gs_ctl query`和`pg_stat_replication`视图（在备库本地查询）确认备库回放LSN与旧主库最后发送的LSN基本一致，同步延迟极小，排除备库同步落后问题。

### 根因确认 [T+25m]

深入分析CM配置。检查CM配置文件，并与正常历史备份配置进行对比。

**确认根因**: A3-RC-03
**证据**: 执行命令 `cat /gaussdb/app/cm/cm_server.conf | grep -E "arbitrate|vote"` 发现关键参数 `cm_server_arbitrate_mode = 0`。在3节点主备集群中，此参数应设置为 `1`（表示多数派仲裁）。错误的配置（`0`表示自仲裁，适用于单点场景）导致CM Server在发起选主时，无法依据多数派原则达成共识，选主流程始终无法完成。此错误配置源于前一日一次配置变更操作中的笔误。

### 修复措施

修正CM配置并重启CM服务以恢复集群选主能力。

**修复操作**:

- 1. 在所有CM Server节点上，编辑 `/gaussdb/app/cm/cm_server.conf`，将 `cm_server_arbitrate_mode` 参数值从 `0` 修改为 `1`。
- 2. 依次重启各节点的CM Server服务：`cm_ctl stop -n server; cm_ctl start -n server`。
- 3. 观察CM Server日志，确认选主流程正常启动并成功选举出新的主DN。
- 4. 使用 `cm_ctl query -Cv` 确认集群状态恢复为 `Normal`。
- 5. 通过gsql连接CN，执行简单查询验证业务恢复。
- 6. 建立配置变更复核流程，防止类似人为错误。
