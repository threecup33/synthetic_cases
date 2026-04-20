# 备DN健康检查失败致集群无主与复制延迟告警

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `A3-RC-05_EP-REP_L2` |
| 生成模式 | direct |
| 根因 | A3-RC-05 — 备DN健康检查长期不通过 |
| 表象入口 | OB-034 — 主备复制延迟持续升高 |
| 入口组 | EP-REP |
| 复杂度等级 | L2 (score=4) |
| 链路深度 | 3 |
| 涉及 OB 数 | 3 |
| 误导假设数 | 0 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 主备
- 节点数: 3
- 数据库版本: GaussDB 6.0
- 关键配置:
  - `synchronous_standby_names` = `'ANY 1 (node1, node2)'`
  - `replconninfo1` = `localhost=192.168.1.2 localport=5433 localheartbeatport=5434 remotehost=192.168.1.3 remoteport=5433 remoteheartbeatport=5434`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| A3-RC-05 | RC | 备DN健康检查长期不通过 | root_cause |
| OB-055 | OB | 备DN拒绝接管 | intermediate |
| OB-044 | OB | 选主流程启动未完成 | intermediate |
| OB-034 | OB | 主备复制延迟持续升高 | surface |

### 因果边

- **A3-RC-05** → **OB-055**: 备DN因健康检查长期不通过，被集群管理器（CM）标记为不健康状态，当主DN故障需要备DN接管时，CM会阻止该不健康的备DN提升为主DN，导致其拒绝接管请求。
- **OB-055** → **OB-044**: 主DN故障后，所有备DN均因健康检查问题拒绝接管，导致集群无法选出新的主DN，选主流程反复启动但始终无法完成，集群陷入无主状态。
- **OB-044** → **OB-034**: 集群处于无主状态，WAL发送进程（WAL sender）停止工作，备库无法接收到新的WAL日志，导致备库的replay_lsn停滞不前，与主库（已故障）的sent_lsn差距持续拉大，表现为复制延迟持续升高。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发告警，显示备库（Standby）的复制延迟（replay_lag）持续升高，已超过10分钟，且延迟值仍在不断增长。同时，应用侧反馈部分只读查询响应变慢。

**观察到的现象**: OB-034

### 排查过程 [T+5m]

DBA首先登录备库，通过gsql连接并查询复制状态。发现WAL接收和回放进程存在，但sent_lsn与replay_lsn差距巨大且不再变化。尝试连接主库失败。随即通过集群管理工具检查集群状态。

**观察到的现象**: OB-034, OB-041, OB-044

**执行的命令**:

```sql
gsql -d postgres -p 5433 -c "SELECT pid, state, sender_sent_location, receiver_replay_location FROM pg_stat_get_wal_receiver();"
```

```sql
gsql -d postgres -p 5433 -c "SELECT * FROM pg_stat_replication;"
```

```sql
cm_ctl query -Cvid
```

```sql
cm_ctl query -cms
```

**关键发现**: 1. 备库上pg_stat_get_wal_receiver显示receiver_replay_location长时间未更新。2. cm_ctl query显示集群状态为“Unavailable”，主DN（node1）状态为“Down”，两个备DN（node2, node3）状态均为“Standby”。CM日志显示正在反复尝试选主但未成功。

**考虑的假设**: A3-RC-01, A3-RC-02, A3-RC-05
**排除的假设**: A3-RC-01: 检查网络监控及CM日志，未发现选主期间有网络丢包或延迟突增的记录，排除网络抖动。, A3-RC-02: 检查故障前备库的同步状态，replay_lag均小于1秒，远低于同步落后阈值，排除同步落后问题。

### 根因确认 [T+20m]

深入分析CM的详细日志和DN的健康检查报告。发现主DN（node1）因硬件故障宕机后，CM尝试提升备DN node2为主。但node2和node3的健康检查（通过cm_ctl check命令触发的综合检查）均长期报告失败，具体失败项为“Data path disk I/O check failed”。CM因此判定备DN不健康，禁止其提升为主，导致选主流程无法完成。

**确认根因**: A3-RC-05
**证据**: 1. CM日志片段：`[CM] Health check for node 2 failed: Data path disk I/O check failed, detail: timeout when reading test file.` 2. 手动在备DN上执行 `cm_ctl check -B` 也确认I/O检查超时。3. 检查系统日志（/var/log/messages）发现，在故障时间点附近，备DN所在服务器的数据盘（/gaussdb/data）出现多次I/O等待超时的内核报错，但文件系统未损坏，数据库进程仍可运行（只读）。

### 修复措施

根本原因是备DN服务器底层存储I/O性能严重退化，导致健康检查超时。临时规避后修复硬件。

**修复操作**:

- 1. 临时方案：登录CM主节点，修改健康检查配置，暂时调高I/O检查的超时阈值（cm_ctl set --param --agent --key=_health_check_timeout --value=120）。
- 2. 重启CM Agent使配置生效：`cm_ctl restart -n node2` 和 `cm_ctl restart -n node3`。
- 3. 待健康检查通过后，手动执行切主命令：`cm_ctl switchover -n node2`。
- 4. 集群恢复后，协调硬件团队对node2和node3服务器的数据盘进行检测和更换。
