# 备DN磁盘I/O卡顿致健康检查失败引发分片无主与查询超时

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `A3-RC-05_EP-QRY_L2` |
| 生成模式 | direct |
| 根因 | A3-RC-05 — 备DN健康检查长期不通过 |
| 表象入口 | OB-004 — 查询响应时间异常升高 |
| 入口组 | EP-QRY |
| 复杂度等级 | L2 (score=5) |
| 链路深度 | 3 |
| 涉及 OB 数 | 3 |
| 误导假设数 | 0 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 分布式
- 节点数: 6
- 数据库版本: GaussDB 6.0
- 关键配置:
  - `enable_thread_pool` = `on`
  - `statement_timeout` = `30s`
  - `replconninfo1` = `localhost=192.168.1.2 localport=5433 remotehost=192.168.1.3 remoteport=5433`
  - `cmserver_heartbeat_timeout` = `5s`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| A3-RC-05 | RC | 备DN健康检查长期不通过 | root_cause |
| OB-040 | OB | CM检测到DN下线 | intermediate |
| OB-045 | OB | 集群进入无主状态 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | surface |

### 因果边

- **A3-RC-05** → **OB-040**: 集群管理器（CM）定期向各DN发送健康检查请求。由于备DN的磁盘I/O子系统存在间歇性卡顿，导致其进程响应CM心跳请求超时。CM在连续多次（如5次）未收到备DN的有效心跳响应后，判定该DN状态异常，将其标记为下线。
- **OB-040** → **OB-045**: 在分布式架构中，一个分片（Shard）需要多数派（如2/3）的DN在线才能提供读写服务。当CM检测到备DN下线后，该分片仅剩主DN在线，不满足多数派要求。CM触发保护机制，强制将该分片的主DN也置为只读或下线状态，以防止数据不一致，导致整个分片进入无主（No Primary）状态，无法处理任何读写请求。
- **OB-045** → **OB-004**: 应用发往该无主分片的SQL查询，在协调节点（CN）处无法找到可用的数据节点（DN）来执行。CN会持续重试或等待，直到语句超时（statement_timeout）。对于涉及该分片数据的查询，整体响应时间急剧上升，表现为应用端大量超时告警和用户投诉。

## 诊断过程

### 告警触发 [T+0m]

DBA收到应用监控告警，显示核心业务接口响应时间（P99）从平时的200ms飙升至30秒（等于数据库的statement_timeout设置）。登录运维平台查看，发现大量涉及`user_transaction`表的查询超时。

**观察到的现象**: OB-004

### 排查过程 [T+5m]

DBA首先通过gsql连接CN，查询当前活动会话和锁等待情况，未发现明显阻塞。检查`user_transaction`表所在的分片（group1）。使用cm_ctl工具查询集群状态。

**观察到的现象**: OB-040, OB-045

**执行的命令**:

```sql
gsql -d postgres -p 25308 -c "SELECT datname, usename, application_name, state, query, now() - xact_start AS xact_duration FROM pg_stat_activity WHERE state != 'idle' AND query LIKE '%user_transaction%' ORDER BY xact_start;"
```

```sql
cm_ctl query -Cvid all
```

**关键发现**: 1. `pg_stat_activity`中有多个查询状态为`active`，但持续时间接近30秒，查询内容为对`user_transaction`表的SELECT/UPDATE。2. `cm_ctl query`结果显示，分片`group1`的状态为`Unavailable`，其主DN`dn_6001`状态为`Normal`，但备DN`dn_6002`状态为`Down`。CM日志显示`dn_6002`心跳连续超时。

**考虑的假设**: A3-RC-01, A3-RC-02, A3-RC-05
**排除的假设**: A3-RC-01（网络抖动致选主超时）：检查网络监控和`/var/log/messages`，未发现网络接口丢包或错误激增。主DN与CN、CM之间通信正常。, A3-RC-02（备DN同步落后超阈值致接管被拒）：通过gsql连接尚在运行的主DN`dn_6001`，查询`pg_stat_replication`，发现`dn_6002`的`replay_lsn`与`sent_lsn`差距很小（几MB），复制延迟不高，排除此原因。

### 根因确认 [T+25m]

DBA登录到状态为Down的备DN主机`dn_6002`进行检查。发现GaussDB进程仍在运行。检查数据库日志和系统资源。

**确认根因**: A3-RC-05
**证据**: 1. 备DN的`pg_log`日志中未发现进程崩溃记录。2. 使用`iostat -x 1`观察磁盘，发现`/dev/sdb`（数据盘）的`await`指标间歇性飙升至500ms以上，而`svctm`正常。3. 检查CM代理日志`/var/log/cm/cm_agent-xxx.log`，发现大量类似`"heartbeat to dn_6002 timeout after 5000ms"`的记录。4. 在`dn_6002`上执行简单的`gsql -d postgres -c 'SELECT 1;'`，在磁盘`await`高时，此命令也会偶尔超时。综合判断，根本原因是备DN的数据盘存在间歇性高I/O延迟（可能是底层存储阵列问题），导致其进程处理任何请求（包括CM心跳）都变慢，健康检查长期失败，被CM判定下线。

### 修复措施

1. 短期：联系存储团队，对`dn_6002`主机使用的存储LUN进行性能诊断和修复。2. 中期：在存储修复期间，通过cm_ctl手动将`dn_6002`设置为`Standby`降级模式，并重启其CM代理，使其重新加入集群（尽管可能仍有延迟风险）。由于主DN`dn_6001`仍在运行，在修复存储前，集群以单副本模式运行该分片，需接受数据可靠性降级风险并加快修复。3. 长期：优化存储架构，考虑使用更高性能的SSD或调整RAID策略，并设置更细粒度的磁盘监控告警。

**修复操作**:

- 联系存储团队排查特定LUN的I/O延迟问题。
- 使用命令 `cm_ctl set --param --agent --node=dn_6002 --key=backup_open --value=1` 允许备DN降级启动。
- 重启`dn_6002`节点的CM代理：`systemctl restart cm_agent`。
- 监控`cm_ctl query`状态，确认`dn_6002`恢复为`Standby`，`group1`状态恢复为`Normal`。
