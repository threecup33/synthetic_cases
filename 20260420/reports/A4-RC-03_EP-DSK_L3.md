# CN网络中断致集群降级与磁盘空间告警

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `A4-RC-03_EP-DSK_L3` |
| 生成模式 | direct |
| 根因 | A4-RC-03 — CN与DN连接中断 |
| 表象入口 | OB-024 — 磁盘使用率超过阈值 |
| 入口组 | EP-DSK |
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
  - `max_connections` = `1000`
  - `shared_buffers` = `16GB`
  - `work_mem` = `64MB`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| A4-RC-03 | RC | CN与DN连接中断 | root_cause |
| OB-039 | OB | 多个DN心跳连续超时 | intermediate |
| OB-040 | OB | CM检测到DN下线 | intermediate |
| OB-043 | OB | 集群进入降级运行状态 | intermediate |
| OB-005 | OB | 语句长时间running无进展 | intermediate |
| OB-024 | OB | 磁盘使用率超过阈值 | surface |

### 因果边

- **A4-RC-03** → **OB-039**: CN节点与多个DN节点之间的网络连接中断，导致CN无法向DN发送心跳包，DN也无法响应CN的心跳，CM监控到心跳连续超时。
- **OB-039** → **OB-040**: CM（Cluster Manager）持续监控到多个DN节点的心跳超时，超过配置的故障检测阈值，判定这些DN节点已下线，并更新集群状态。
- **OB-040** → **OB-043**: 由于多个DN节点被CM判定下线，导致集群中可用DN数量低于维持正常服务所需的最小副本数，集群自动进入降级运行状态，部分数据分片不可读写。
- **OB-043** → **OB-005**: 集群降级后，发往已下线DN所在数据分片的查询请求无法得到响应，CN上的相关会话会一直等待DN的返回，表现为语句长时间处于running状态且无进展。
- **OB-005** → **OB-024**: 大量查询语句因等待DN响应而长时间挂起，这些会话持有的临时结果集、排序空间等资源无法释放，持续占用磁盘空间（如临时文件），最终导致磁盘使用率超过告警阈值。

## 误导假设

### 假设 1: A4-RC-01 — CN进程OOM崩溃

- 支持该假设的 OB: OB-005, OB-024
- 排除证据: 通过 `top` 命令和 `gs_ctl query -D $GAUSSDATA` 检查，CN进程（gaussdb）的PID存在且内存使用稳定，未发生重启。查询 `dbe_perf.session_memory` 也未发现CN进程内存异常暴涨的会话。系统日志 `/var/log/messages` 中无OOM Killer杀死gaussdb进程的记录，排除了CN进程OOM崩溃的可能性。

## 诊断过程

### 告警触发 [T+0m]

监控平台触发告警，显示数据库集群中某CN节点所在服务器的磁盘使用率超过90%阈值。

**观察到的现象**: OB-024

### 排查过程 [T+5m]

DBA登录告警服务器，首先检查磁盘空间占用明细，发现 `/gaussdb/data/tmp_files` 目录大小异常增长。同时，接到业务反馈部分查询超时。

**观察到的现象**: OB-005, OB-024

**执行的命令**:

```sql
df -h
```

```sql
du -sh /gaussdb/data/*
```

```sql
gsql -p 25308 -d postgres -c "SELECT datname, pid, state, query, wait_event_type, wait_event FROM dbe_perf.session_statistics WHERE state = 'active' AND query NOT LIKE '%dbe_perf%';"
```

**关键发现**: 磁盘占用主要来自临时文件目录。gsql查询显示大量会话状态为 'active'，但 wait_event_type 为 'Client' 或 'IPC'，且查询语句涉及多个表，长时间无进展。

**考虑的假设**: A4-RC-01, B2-RC-01
**排除的假设**: B2-RC-01：检查锁信息 `SELECT * FROM dbe_perf.wait_events;` 未发现大量行锁等待。

### 排查过程 [T+15m]

怀疑CN节点自身问题或与后端DN连接异常。检查CN进程状态和集群整体状态。

**观察到的现象**: OB-039, OB-040, OB-043

**执行的命令**:

```sql
cm_ctl query -Cvid
```

```sql
gs_ctl query -D /gaussdb/data/dn1
```

```sql
ping -c 4 dn1_ip
```

```sql
ssh dn1_host 'netstat -an | grep :'$CN_PORT''
```

**关键发现**: `cm_ctl query` 显示集群状态为 `Degraded`。进一步查看CM日志 `/gaussdb/log/cm/cm_agent.log`，发现连续记录“DN heartbeat timeout”告警，涉及多个DN节点。从CN节点ping这些DN的IP地址全部超时。但从其他正常节点ping这些DN则正常。

**考虑的假设**: A4-RC-01
**排除的假设**: A4-RC-01：检查CN节点系统内存和进程状态，CN进程存活且内存使用正常，系统日志无OOM记录。

### 根因确认 [T+25m]

根因定位到CN节点的网络层面。

**确认根因**: A4-RC-03
**证据**: 1. 集群状态降级(OB-043)的直接原因是CM检测到多个DN下线(OB-040)。2. DN下线的原因是CN到这些DN的心跳超时(OB-039)。3. 网络测试表明，问题具有方向性：仅从该CN节点无法访问这些DN，反向和其他路径均正常。4. 检查该CN节点的网络配置，发现其所属的物理网卡近期有驱动更新记录，且 `ethtool` 显示网卡存在大量 `rx_dropped` 和错误计数，表明CN节点网络接口层异常，导致发往特定DN网段的报文丢失，连接中断。

### 修复措施

修复网络问题并恢复集群。

**修复操作**:

- 1. 在运维窗口期，重启CN节点的故障网卡或回退有问题的网卡驱动。
- 2. 网络恢复后，使用 `cm_ctl switchover` 或等待CM自动恢复，将之前下线的DN重新加入集群。
- 3. 监控集群状态 `cm_ctl query` 直至恢复为 `Normal`。
- 4. 业务重试超时查询，确认恢复正常。
- 5. 清理CN节点上积累的临时文件，释放磁盘空间。
