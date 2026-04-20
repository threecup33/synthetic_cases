# 网络抖动触发选主超时，导致主备复制延迟告警

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `A3-RC-01_EP-REP_L2` |
| 生成模式 | direct |
| 根因 | A3-RC-01 — 网络抖动致选主超时 |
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
  - `ha_heartbeat_timeout` = `6s`
  - `replconninfo1` = `localhost='192.168.1.11' localport=26001 remotehost='192.168.1.12' remoteport=26001`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| A3-RC-01 | RC | 网络抖动致选主超时 | root_cause |
| OB-039 | OB | 多个DN心跳连续超时 | intermediate |
| OB-044 | OB | 选主流程启动未完成 | intermediate |
| OB-034 | OB | 主备复制延迟持续升高 | surface |

### 因果边

- **A3-RC-01** → **OB-039**: 集群节点间网络链路发生间歇性高延迟或丢包，导致CM（Cluster Manager）进程无法在`ha_heartbeat_timeout`（默认6秒）内收到其他DN节点的心跳包，触发心跳超时告警。
- **OB-039** → **OB-044**: CM检测到多个DN心跳超时，误判多数派节点失联，触发集群仲裁流程，启动新一轮选主。但由于网络抖动持续存在，候选节点间无法稳定交换投票信息，导致选主投票超时，流程反复启动但无法完成。
- **OB-044** → **OB-034**: 选主流程长时间无法完成，导致集群长时间处于无主（Primary）状态。备库（Standby）的WAL接收进程（walreceiver）因无法连接到有效的主库而断开，WAL日志流中断，备库的`replay_lsn`停止增长，与主库（原主库已停止服务）的`sent_lsn`差值持续扩大，表现为复制延迟持续升高。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发告警：备库复制延迟持续升高，超过10分钟未恢复。通过gsql连接备库查询`select * from pg_stat_get_wal_receiver();`，发现`receiver_state`为`stopped`，`receiver_start_lsn`与当前`pg_current_xlog_location()`的差值巨大且不再变化。

**观察到的现象**: OB-034

### 排查过程 [T+5m]

尝试连接主库失败，提示连接被拒绝。登录主库物理服务器，使用`cm_ctl query`查看集群状态。发现集群状态异常，CM日志（`/var/log/cm/cm_agent-xxx.log`）中频繁出现`"heartbeat timeout"`和`"start election"`相关日志。同时，使用`gs_ctl query -D /gaussdb/data/dn1`查询DN状态，发现本节点角色不明确，既非Primary也非Standby。

**观察到的现象**: OB-039, OB-044, OB-034

**执行的命令**:

```sql
gsql -d postgres -p 26000 -c "select * from pg_stat_get_wal_receiver();"
```

```sql
ssh primary_host "cm_ctl query"
```

```sql
ssh primary_host "tail -100 /var/log/cm/cm_agent-xxx.log | grep -E '(timeout|election)'"
```

```sql
ssh primary_host "gs_ctl query -D /gaussdb/data/dn1"
```

**关键发现**: 1. 备库WAL接收进程停止。2. CM日志显示多个DN心跳超时并反复触发选主。3. 单个DN实例状态查询异常。

**考虑的假设**: A3-RC-02, A3-RC-03, A3-RC-01
**排除的假设**: A3-RC-02（备DN同步落后超阈值致接管被拒）：备库`pg_stat_get_wal_receiver()`显示之前同步正常，无严重落后记录，且当前问题是找不到主库，而非备库拒绝接管。, A3-RC-03（CM配置错误致选主失败）：检查`/cluster/config/cm_config.ini`，`ha_heartbeat_timeout`等参数配置与历史运行一致，且集群此前运行稳定，排除配置错误。

### 根因确认 [T+15m]

进一步排查网络问题。在三个数据库节点间使用`ping -f -c 1000`和`mtr`进行双向网络质量测试。发现节点1与节点2、节点3之间的链路存在间歇性高达数百毫秒的延迟和约5%的丢包率，而节点2与节点3之间网络正常。检查交换机日志，发现对应端口有CRC错误计数增长。网络抖动导致CM心跳包丢失，触发选主；选主过程中网络不稳定又导致投票超时，陷入死循环，集群无法产生有效主节点。

**确认根因**: A3-RC-01
**证据**: 1. 节点间网络测试结果（高延迟、丢包）。2. 交换机端口错误日志。3. CM日志中心跳超时与选主启动的时序高度相关，且选主均因超时而失败。

### 修复措施

1. 紧急联系网络团队，修复交换机故障端口，恢复网络稳定性。2. 网络恢复后，通过`cm_ctl switchover`或等待CM自动完成选举，恢复主备架构。3. 验证：`cm_ctl query`显示一主两备状态正常，备库`pg_stat_get_wal_receiver()`显示`streaming`，复制延迟迅速追平。

**修复操作**:

- 修复底层网络设备故障。
- 执行 `cm_ctl switchover -n <node_id>` 手动触发一次成功的切换。
- 监控 `cm_ctl query` 和 `select * from pg_stat_replication;` 确认集群状态和复制流恢复正常。
