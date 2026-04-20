# 超大结果集查询占满网络带宽导致GaussDB分布式集群不可用

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `C5-RC-03_EP-CLU_L3` |
| 生成模式 | direct |
| 根因 | C5-RC-03 — 业务查询返回超大结果集 |
| 表象入口 | OB-041 — 集群进入不可用状态 |
| 入口组 | EP-CLU |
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
  - `thread_pool_workers` = `1024`
  - `wal_sender_timeout` = `60s`
  - `heartbeat_timeout` = `10s`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| C5-RC-03 | RC | 业务查询返回超大结果集 | root_cause |
| OB-032 | OB | 网络带宽使用率接近上限 | intermediate |
| OB-033 | OB | 网络设备丢包率上升 | intermediate |
| OB-039 | OB | 多个DN心跳连续超时 | intermediate |
| OB-040 | OB | CM检测到DN下线 | intermediate |
| OB-041 | OB | 集群进入不可用状态 | surface |

### 因果边

- **C5-RC-03** → **OB-032**: 业务应用发起一个未加WHERE条件的SELECT * FROM huge_table查询，该表数据量巨大（如数亿行），查询结果集通过网络从数据库节点（DN）传输到客户端（CN），瞬间占满CN与DN之间的网络带宽。
- **OB-032** → **OB-033**: 网络带宽被超大结果集查询持续占满，导致CN与DN之间用于心跳检测、数据同步等关键控制流的数据包在网络设备（交换机）的缓冲区中排队、延迟，最终因缓冲区溢出或超时而被丢弃，丢包率显著上升。
- **OB-033** → **OB-039**: 集群管理器（CM）与各数据节点（DN）之间的心跳包因网络丢包而无法在规定时间内（如心跳超时时间）送达，导致多个DN的心跳连续超时，CM认为这些DN的网络连接不稳定或已失联。
- **OB-039** → **OB-040**: 根据集群仲裁规则，当超过半数（或配置的多数派）的DN心跳连续超时后，集群管理器（CM）会将这些DN标记为下线状态，并更新集群状态视图。
- **OB-040** → **OB-041**: 由于多数派DN被CM标记为下线，集群无法满足多数派在线的基本可用性要求，CM触发集群状态切换，将整个集群状态置为不可用（Unavailable），停止接受新的读写请求。

## 误导假设

### 假设 1: C5-RC-01 — 

- 支持该假设的 OB: OB-032, OB-033
- 排除证据: 排查时使用 `gsql -d postgres -c "SELECT pid, application_name, client_addr, state, query FROM pg_stat_activity WHERE query LIKE '%COPY%' OR query LIKE '%gs_dump%' OR application_name LIKE '%migrate%';"` 未发现任何正在执行的数据复制或迁移任务。同时检查 `dbe_perf.session_stat_activity` 视图，也未发现长时间运行的批量数据操作会话。网络监控显示流量峰值与特定应用查询的发起时间完全吻合，而非持续性的数据迁移流量。

## 诊断过程

### 告警触发 [T+0m]

监控平台触发“集群状态异常”告警，显示生产GaussDB集群状态为“不可用”。所有业务应用连接数据库均报错“无法连接到服务器”。CM管理界面显示集群状态为“Unavailable”。

**观察到的现象**: OB-041

### 排查过程 [T+5m]

登录CM管理节点，使用 `cm_ctl query -Cvid` 查看集群详细状态。发现3个DN（DN1, DN2, DN3）的状态为“Down”，CM日志显示检测到这些DN心跳超时。同时，网络监控显示CN节点与这3个DN所在物理机之间的网络带宽在告警前瞬间达到100%利用率，且丢包率激增。

**观察到的现象**: OB-039, OB-040, OB-032, OB-033

**执行的命令**:

```sql
cm_ctl query -Cvid
```

```sql
tail -100 /var/log/cm/cm_server.log
```

```sql
cat /proc/net/dev | grep eth0
```

**关键发现**: CM检测到DN1、DN2、DN3心跳超时并标记为下线。网络接口eth0在告警时刻的接收/发送字节数暴增，`ifconfig` 显示大量丢包（overruns, errors）。

**考虑的假设**: C5-RC-01, C5-RC-03
**排除的假设**: C5-RC-01 (通过检查无活跃数据迁移任务和流量模式排除)

### 根因确认 [T+25m]

进一步分析网络流量激增的来源。由于集群已不可用，无法直接查询当前会话。检查历史监控和日志。从应用日志中发现，在告警发生前几秒，有一个数据分析平台发起了一个查询 `SELECT * FROM user_behavior_log`（该表约50亿行，未压缩前预估结果集超过500GB）。同时，检查CN节点的 `pg_log/postgresql-*.log`，发现大量与该查询相关的“发送数据”状态记录，且发送时间持续很长。结合网络流量峰值的时间点，确认该查询是导致网络带宽被瞬间占满的直接原因。

**确认根因**: C5-RC-03
**证据**: 1. 应用日志明确记录了在T-5s时发起 `SELECT * FROM user_behavior_log` 查询。2. CN节点数据库日志（`pg_log/`）显示对应时间点有长时间“sending data”的会话。3. 网络流量监控图显示，流量峰值与查询发起时间完全吻合，且流量方向是从DN流向CN（结果集传输）。4. 排除其他可能（C5-RC-01）后，锁定根因为该无限制条件的全表扫描查询返回了超大结果集。

### 修复措施

1. 紧急措施：通过CM强制停止该问题查询对应的CN节点会话（需在部分恢复的节点上操作）。2. 网络恢复：等待超大结果集传输因连接中断而停止后，网络带宽逐渐释放，CM与DN的心跳恢复。3. 集群恢复：使用 `cm_ctl start -n <DN_ID>` 命令逐个启动被标记下线的DN，并等待CM重新仲裁，集群状态恢复为“Normal”。4. 根本解决：与开发团队沟通，为数据分析查询增加必要的WHERE条件、分页（LIMIT/OFFSET）或改为聚合查询，并审查所有类似的全表扫描SQL。在数据库层面，考虑设置 `max_result_size` 或通过资源池限制此类查询的资源使用。

**修复操作**:

- 通过gsql连接到可用CN，执行 `SELECT pg_terminate_backend(pid) FROM pg_stat_activity WHERE query LIKE '%SELECT * FROM user_behavior_log%';`
- cm_ctl start -n 1
- cm_ctl start -n 2
- cm_ctl start -n 3
- cm_ctl query -Cvid 确认集群状态恢复
- 与业务方制定SQL开发规范并审核
