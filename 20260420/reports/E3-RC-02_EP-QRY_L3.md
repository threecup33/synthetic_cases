# 备份操作触发网络中断致集群降级与查询响应飙升

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `E3-RC-02_EP-QRY_L3` |
| 生成模式 | direct |
| 根因 | E3-RC-02 — 网络中断致运维操作中断 |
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
  - `max_connections` = `1000`
  - `thread_pool_workers` = `64`
  - `heartbeat_timeout` = `10s`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| E3-RC-02 | RC | 网络中断致运维操作中断 | root_cause |
| OB-039 | OB | 多个DN心跳连续超时 | intermediate |
| OB-040 | OB | CM检测到DN下线 | intermediate |
| OB-043 | OB | 集群进入降级运行状态 | intermediate |
| OB-005 | OB | 语句长时间running无进展 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | surface |

### 因果边

- **E3-RC-02** → **OB-039**: DBA在DN2上执行gs_basebackup进行全量备份，该操作需要从主DN1拉取大量数据。备份期间，DN1与DN2之间的网络交换机突发故障，导致DN2与集群其他节点（DN1、CM Server）之间的心跳包无法送达，连续超时。
- **OB-039** → **OB-040**: 集群管理器（CM）持续监控各DN节点心跳。当检测到DN2连续多次心跳超时（超过配置的`heartbeat_timeout`阈值）后，CM判断DN2已失联，将其标记为下线状态。
- **OB-040** → **OB-043**: 在分布式集群中，当少数派DN（本例中为DN2）被CM判定下线后，集群为了保证多数派可用性，会进入降级运行状态。此时，数据分片（shard）的副本数减少，但集群仍可对外提供服务，只是部分数据分片的可用性降低。
- **OB-043** → **OB-005**: 集群降级后，所有涉及下线DN2上数据分片的查询，CN节点在向DN2发送查询请求时会失败或超时（因为DN2已失联）。CN需要等待与DN2通信的超时时间（`comm_control_port`相关超时设置），导致这些查询长时间处于`running`状态，无法获得结果。
- **OB-005** → **OB-004**: 大量涉及下线DN2数据分片的业务查询（如多表关联、跨分片查询）在CN节点上被阻塞等待，无法完成。应用端感知到的就是这些查询的响应时间急剧升高，最终触发应用侧的超时告警或用户投诉。

## 误导假设

### 假设 1: E3-RC-01 — 前置环境条件检查未通过

- 支持该假设的 OB: OB-040, OB-043
- 排除证据: DBA检查了gs_basebackup命令执行前的环境：1）使用`gsql -d postgres -p 25308 -h DN1 -U backup_user -W` 测试连接DN1成功，权限正常。2）使用`df -h`检查DN2备份目标目录`/data/backup/`，剩余空间充足（>1TB）。3）检查`pg_hba.conf`，确认DN1上配置了允许DN2的备份用户连接。这些检查表明环境条件满足，排除了E3-RC-01。问题发生在备份命令执行过程中，而非执行前。

## 诊断过程

### 告警触发 [T+0m]

DBA收到应用监控告警，显示核心交易系统的多个查询接口响应时间（P99）从平时的50ms内飙升至10秒以上，大量请求超时。用户开始投诉页面加载缓慢或失败。

**观察到的现象**: OB-004

### 排查过程 [T+5m]

DBA首先登录到其中一个CN节点，使用gsql连接数据库，查询当前活跃会话和慢SQL。发现大量查询状态为‘active’但执行时间已远超正常范围。同时，注意到部分查询的等待事件与特定DN节点相关。

**观察到的现象**: OB-005, OB-040

**执行的命令**:

```sql
gsql -d postgres -p 25308 -c "SELECT datname, usename, application_name, client_addr, state, query_start, now()-query_start as duration, query FROM dbe_perf.session WHERE state='active' AND now()-query_start > interval '5 second' ORDER BY duration DESC LIMIT 10;"
```

```sql
gsql -d postgres -p 25308 -c "SELECT node_name, node_type, node_host, node_port, status FROM pgxc_node;"
```

**关键发现**: 1. 发现超过20个长时间运行的查询，其等待事件多为‘waiting for response from Datanode’。2. 查询`pgxc_node`视图发现，DN2节点的状态显示为‘Down’。

**考虑的假设**: E3-RC-01, A1-RC-03, C2-RC-01
**排除的假设**: A1-RC-03 (通过检查DN2的OS日志`/var/log/messages`未发现磁盘硬件错误或SMART告警), C2-RC-01 (通过`top`和`free -m`检查DN2内存使用正常，无OOM迹象)

### 根因确认 [T+20m]

DBA登录到CM Server节点，检查集群状态日志和事件。同时，联系系统管理员检查DN2所在服务器的网络状况。回顾运维操作记录，发现故障发生时间点与一次计划内的备份操作高度重合。

**执行的命令**:

```sql
cm_ctl query -Cvid
```

```sql
tail -100 /gaussdb/app/log/cm/cm_agent/run.log | grep -E "DN2|heartbeat|fault"
```

```sql
ssh DN2 "ping -c 5 CM_Server_IP"
```

```sql
ssh DN2 "netstat -an | grep ESTAB | grep :"  # 检查DN2到其他节点的现有连接
```

**确认根因**: E3-RC-02
**证据**: 1. `cm_ctl query`显示集群状态为`Degraded`，DN2状态为`Unknown`。2. CM Agent日志显示，在故障时间点附近，DN2的心跳连续超时，随后被标记故障。3. 从DN2上无法ping通CM Server和DN1，但能ping通网关，指向交换机问题。4. 运维记录显示，故障发生前1分钟，DBA在DN2上启动了命令`gs_basebackup -h DN1 -p 15400 -D /data/backup/full_$(date +%Y%m%d) -U backup_user`。网络中断发生在备份数据流传输过程中，导致DN2与集群失联。

### 修复措施

1. 立即停止在DN2上运行的gs_basebackup进程（kill）。2. 联系网络团队修复DN2机柜接入交换机的故障。3. 网络恢复后，在CM Server上使用`cm_ctl start -n DN2`尝试重启DN2进程，并观察其是否能正常加入集群。4. 确认DN2状态恢复为`Normal`，集群状态恢复为`Normal`。5. 监控应用查询响应时间，确认已恢复正常。6. 后续优化：将大型备份操作安排在业务低峰期，并考虑使用专用备份网络或限流策略。

**修复操作**:

- 终止备份进程
- 修复网络设备
- 重启DN2节点
- 验证集群状态
