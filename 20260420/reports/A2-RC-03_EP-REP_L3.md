# 分布式GaussDB集群因少数派DN网络中断导致复制延迟告警

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `A2-RC-03_EP-REP_L3` |
| 生成模式 | direct |
| 根因 | A2-RC-03 — 少数派DN网络中断 |
| 表象入口 | OB-034 — 主备复制延迟持续升高 |
| 入口组 | EP-REP |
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
  - `max_connections` = `500`
  - `wal_sender_timeout` = `60s`
  - `replconninfo1` = `localhost:xxxxx`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| A2-RC-03 | RC | 少数派DN网络中断 | root_cause |
| OB-039 | OB | 多个DN心跳连续超时 | intermediate |
| OB-040 | OB | CM检测到DN下线 | intermediate |
| OB-043 | OB | 集群进入降级运行状态 | intermediate |
| OB-035 | OB | WAL sender进程断开 | intermediate |
| OB-034 | OB | 主备复制延迟持续升高 | surface |

### 因果边

- **A2-RC-03** → **OB-039**: 网络中断导致集群管理组件（CM）无法收到特定DN节点的心跳包，连续多次探测失败后触发心跳超时告警。
- **OB-039** → **OB-040**: CM在连续检测到心跳超时后，根据集群仲裁规则，判定该DN节点已不可用，将其标记为下线状态。
- **OB-040** → **OB-043**: 由于是少数派DN故障（例如3副本中的1个），集群仍有多数派DN存活，CM将集群状态切换为降级运行，允许读写操作继续在存活的DN上进行。
- **OB-043** → **OB-035**: 集群降级后，故障DN的备机（Standby）与主机（Primary）之间的WAL发送进程（WAL sender）因网络中断而断开连接，无法继续发送WAL日志。
- **OB-035** → **OB-034**: WAL sender进程断开导致主库产生的WAL日志无法传输到备库，备库的replay_lsn停滞不前，与主库的sent_lsn差距持续拉大，表现为复制延迟持续升高。

## 误导假设

### 假设 1: A2-RC-02 — 少数派DN磁盘故障

- 支持该假设的 OB: OB-040, OB-043
- 排除证据: 通过gs_ssh工具登录故障DN节点，检查系统日志（/var/log/messages）和磁盘SMART状态（smartctl -a /dev/sdX），未发现磁盘I/O错误或坏块告警。同时，使用df -h和ls -la检查GaussDB数据目录（/gaussdb/data/dn1）可正常访问，文件系统读写测试正常，排除了磁盘硬件故障的可能性。

## 诊断过程

### 告警触发 [T+0m]

监控平台触发告警，显示集群内某个数据分片（Shard）的主备复制延迟持续升高，且无恢复迹象。告警信息显示延迟已超过30分钟。

**观察到的现象**: OB-034

### 排查过程 [T+5m]

DBA登录其中一个CN节点，使用gsql连接数据库，查询复制状态和集群状态。

**观察到的现象**: OB-035, OB-040, OB-043

**执行的命令**:

```sql
gsql -d postgres -p 25308 -c "SELECT * FROM pg_stat_replication WHERE application_name LIKE '%dn%';"
```

```sql
gsql -d postgres -p 25308 -c "SELECT * FROM dbe_perf.global_replication_status;"
```

```sql
cm_ctl query -Cvid
```

**关键发现**: 1. 查询pg_stat_replication发现，到故障备DN（假设为dn1_standby）的WAL sender进程状态为‘startup’，但sent_lsn与flush_lsn差距巨大且不再增长。2. 查询dbe_perf.global_replication_status确认该链路延迟持续增加。3. cm_ctl查询显示，集群状态为‘Degraded’，且dn1节点状态为‘Down’。

**考虑的假设**: A2-RC-02, A2-RC-03
**排除的假设**: A2-RC-02：初步怀疑是磁盘故障导致DN下线，但通过后续的节点登录检查排除了此可能。

### 根因确认 [T+25m]

进一步排查故障DN节点本身的状态和网络连通性。

**确认根因**: A2-RC-03
**证据**: 1. 在正常DN节点上使用gs_ssh工具尝试连接故障DN节点的IP和SSH端口，连接超时。2. 在故障DN节点的同物理机其他实例上执行ping和traceroute到集群其他节点，发现到特定网段（故障DN所在机架）的包全部丢失。3. 检查机房网络设备日志，发现对应机架TOR交换机在告警时间点有端口闪断和STP重新收敛的记录。综合判断为少数派DN节点因网络设备问题导致网络中断。

### 修复措施

修复网络问题并恢复集群完整状态。

**修复操作**:

- 1. 联系网络团队，修复TOR交换机的故障端口或链路。
- 2. 网络恢复后，在CM主节点使用命令 `cm_ctl start -n dn1` 尝试启动下线的DN节点。
- 3. 启动成功后，观察 `cm_ctl query -Cvid` 和 `dbe_perf.global_replication_status`，确认dn1状态恢复为‘Normal’，复制延迟逐渐追平。
- 4. 验证业务读写请求在该数据分片上恢复正常。
