# 分布式GaussDB集群因网络中断与CN连接风暴导致复制延迟告警

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `A2-RC-03_EP-REP_L4` |
| 生成模式 | direct |
| 根因 | A2-RC-03 — 少数派DN网络中断 |
| 表象入口 | OB-034 — 主备复制延迟持续升高 |
| 入口组 | EP-REP |
| 复杂度等级 | L3 (score=11) |
| 链路深度 | 5 |
| 涉及 OB 数 | 7 |
| 误导假设数 | 2 |
| 根因汇聚数 | 2 |

## 环境信息

- 集群类型: 分布式
- 节点数: 3
- 数据库版本: GaussDB 6.0
- 关键配置:
  - `max_connections` = `500`
  - `wal_sender_timeout` = `60s`
  - `replconninfo` = `localhost:port1,localhost:port2`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| A2-RC-03 | RC | 少数派DN网络中断 | root_cause |
| B1-RC-10 | RC | 连接数过高致资源争抢 | root_cause |
| OB-039 | OB | 多个DN心跳连续超时 | intermediate |
| OB-040 | OB | CM检测到DN下线 | intermediate |
| OB-043 | OB | 集群进入降级运行状态 | intermediate |
| OB-015 | OB | 活跃线程数达到配置上限 | intermediate |
| OB-018 | OB | pg_stat_activity显示大量active查询 | intermediate |
| OB-005 | OB | 语句长时间running无进展 | intermediate |
| OB-034 | OB | 主备复制延迟持续升高 | surface |

### 因果边

- **A2-RC-03** → **OB-039**: 少数派DN（DN2）与主DN（DN1）及CM之间的网络链路中断，导致TCP心跳包无法送达，连续超时。
- **OB-039** → **OB-040**: CM（Cluster Manager）在连续多个心跳周期未收到DN2的响应后，根据集群仲裁规则，判定DN2故障下线。
- **OB-040** → **OB-043**: CM检测到DN2下线后，由于集群仍有多数派（DN1）存活，集群状态从‘Normal’切换为‘Degraded’，进入降级运行模式。
- **OB-043** → **OB-034**: 集群降级后，原DN2的备角色失效，主DN（DN1）的WAL日志无法发送到DN2，导致主备复制延迟持续增长，告警触发。
- **B1-RC-10** → **OB-018**: 应用端连接池配置不当，突发大量连接涌入CN，导致CN的pg_stat_activity中显示大量状态为‘active’的会话。
- **OB-018** → **OB-015**: 活跃会话数超过CN节点配置的max_connections上限，导致活跃线程数达到配置上限，新连接请求开始排队。
- **OB-015** → **OB-005**: 线程池耗尽，新的查询请求无法立即获得执行线程，在队列中等待，表现为语句长时间处于‘running’但无实际进展。
- **OB-005** → **OB-034**: CN上积压的查询包含大量对DN1的写操作，这些写操作产生的WAL日志需要同步到备DN2。由于CN线程池满，处理WAL发送的相关后台任务（如wal sender状态维护）也可能被延迟或资源争抢，间接加剧了主备复制的延迟。两个因素（DN2失联和CN负载高）共同导致复制延迟持续升高。

## 误导假设

### 假设 1: A2-RC-02 — 少数派DN磁盘故障

- 支持该假设的 OB: OB-040, OB-043
- 排除证据: 通过gs_ssh工具登录故障DN2节点，检查磁盘SMART状态（smartctl -a /dev/sdX）无异常告警。使用dd命令测试数据盘写入读取正常，且查看DN2的pg_log日志，在进程退出前无‘I/O error’、‘could not read block’等磁盘错误日志，排除了磁盘硬件故障。

### 假设 2: A1-RC-01 — DN工作负载内存突增超出上限

- 支持该假设的 OB: OB-005, OB-018
- 排除证据: 检查故障时间点前后DN1和DN2的监控指标。使用gsql连接DN1，查询dbe_perf.session_memory视图，未发现异常内存占用会话。检查操作系统内存历史数据（通过监控平台或sar -r），在DN2失联前，其内存使用率稳定在70%左右，未出现突增至OOM的迹象。DN2的pg_log中也无‘terminating connection due to out-of-memory’或‘memory is temporarily unavailable’等日志。

## 诊断过程

### 告警触发 [T+0m]

监控平台触发‘主备复制延迟持续升高’告警，显示集群中DN组（DN1为主，DN2为备）的复制延迟从几分钟前开始持续增长，已超过10分钟。同时，业务侧反馈部分查询变慢。

**观察到的现象**: OB-034

### 排查过程 [T+5m]

DBA首先登录CM节点，使用cm_ctl query -Cvid查看集群状态。发现集群状态为‘Degraded’，DN2状态显示为‘Down’。同时，在CN节点上使用gsql检查活动会话，发现大量活跃查询。

**观察到的现象**: OB-043, OB-040, OB-018

**执行的命令**:

```sql
cm_ctl query -Cvid
```

```sql
gsql -d postgres -c "SELECT count(*), state FROM pg_stat_activity WHERE pid <> pg_backend_pid() GROUP BY state;"
```

**关键发现**: 集群处于降级状态（Degraded），DN2被CM标记为下线。CN节点上有超过450个active状态的会话，接近max_connections(500)上限。

**考虑的假设**: A2-RC-02, A1-RC-01
**排除的假设**: 初步怀疑DN2磁盘故障(A2-RC-02)或内存溢出(A1-RC-01)导致进程异常。

### 排查过程 [T+15m]

为了定位DN2下线原因，DBA尝试通过gs_ssh登录DN2节点。发现网络连接非常缓慢，最终超时。转而登录与DN2同机架的其他运维节点，尝试ping DN2的IP，发现大量丢包。同时，检查CN节点资源，确认线程池已满。

**观察到的现象**: OB-039, OB-015, OB-005

**执行的命令**:

```sql
gs_ssh -f /path/to/hostfile 'ping -c 5 DN2_IP'
```

```sql
gsql -d postgres -c "SELECT * FROM dbe_perf.thread_wait_status WHERE node_name = 'cn_5001';"
```

```sql
gsql -d postgres -c "SELECT * FROM pg_stat_activity WHERE state = 'active' AND wait_event_type IS NULL AND now() - state_change > interval '30 seconds';"
```

```sql
ssh ops_node "smartctl -a /dev/sdX"
```

**关键发现**: 从同机架节点测试，到DN2的网络严重丢包（>80%）。CN节点线程池活跃线程数达上限，且存在大量运行超过30秒但未等待任何事件的查询。DN2磁盘SMART状态正常。

**排除的假设**: 通过磁盘健康检查排除了A2-RC-02。通过检查DN2失联前的内存监控日志和数据库日志，排除了A1-RC-01。网络问题成为主要怀疑对象。CN的高并发问题也同时显现。

### 根因确认 [T+30m]

联合网络团队排查。网络团队确认DN2所在服务器接入的TOR（Top of Rack）交换机的一个光模块出现故障，导致DN2与集群其他节点（DN1, CM, CN）的网络链路中断。同时，应用团队确认在故障时间点进行了压力测试，未调整连接池配置，导致瞬间创建了大量到CN的数据库连接。

**确认根因**: A2-RC-03, B1-RC-10
**证据**: 1. 网络设备日志显示光模块错误计数激增并产生告警。2. 在修复光模块后，从其他节点到DN2的网络连通性立即恢复。3. 应用日志显示在告警时间点，启动了新一轮压力测试脚本，连接池配置为每应用实例100连接，共5个实例，瞬间建立了500个连接，打满CN的max_connections。两个根因独立发生，但共同导致了复制延迟飙升的表象。

### 修复措施

分两步处理：首先恢复网络，然后调整应用连接池并清理CN积压会话。

**修复操作**:

- 1. 网络团队更换故障光模块，恢复DN2网络连接。
- 2. 使用cm_ctl start -n DN2启动DN2节点，使其重新加入集群作为备库同步数据。
- 3. 联系应用团队暂停压力测试，并优化连接池配置，设置合理的最大连接数和等待超时。
- 4. 在业务低峰期，分批清理CN上的空闲和长耗时会话（使用pg_terminate_backend）。
- 5. 考虑调整CN的max_connections参数并设置连接池（如pgbouncer）进行连接复用。
