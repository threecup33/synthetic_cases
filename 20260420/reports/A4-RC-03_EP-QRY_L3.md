# 分布式集群因CN与DN网络中断导致查询响应飙升

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `A4-RC-03_EP-QRY_L3` |
| 生成模式 | direct |
| 根因 | A4-RC-03 — CN与DN连接中断 |
| 表象入口 | OB-004 — 查询响应时间异常升高 |
| 入口组 | EP-QRY |
| 复杂度等级 | L3 (score=7) |
| 链路深度 | 4 |
| 涉及 OB 数 | 5 |
| 误导假设数 | 1 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 分布式
- 节点数: 5
- 数据库版本: GaussDB 6.0
- 关键配置:
  - `max_connections` = `1000`
  - `thread_pool_attr` = `'16,128,128'`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| A4-RC-03 | RC | CN与DN连接中断 | root_cause |
| OB-039 | OB | 多个DN心跳连续超时 | intermediate |
| OB-040 | OB | CM检测到DN下线 | intermediate |
| OB-043 | OB | 集群进入降级运行状态 | intermediate |
| OB-005 | OB | 语句长时间running无进展 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | surface |

### 因果边

- **A4-RC-03** → **OB-039**: CN节点与部分DN之间的网络链路中断，导致CN无法通过心跳机制感知这些DN的状态，心跳包连续丢失。
- **OB-039** → **OB-040**: 集群管理器（CM）连续收到CN上报的DN心跳超时告警，达到预设阈值后，CM判定这些DN节点已离线。
- **OB-040** → **OB-043**: 由于部分DN被判定下线，集群无法提供完整的数据服务能力，但仍有部分DN可用，因此集群状态从‘正常’切换为‘降级’运行。
- **OB-043** → **OB-005**: 在降级状态下，CN发往已下线DN的查询请求会因无法建立连接或等待响应而长时间挂起，在pg_stat_activity中显示为‘running’状态但无进展。
- **OB-005** → **OB-004**: 大量查询语句长时间挂起，导致应用端等待超时，整体查询响应时间（P99/P999）出现异常升高，引发用户投诉。

## 误导假设

### 假设 1: A4-RC-01 — CN进程OOM崩溃

- 支持该假设的 OB: OB-005, OB-004
- 排除证据: 通过 `top` 命令和 `gsql -c "SELECT pid, query, state FROM dbe_perf.session_statistics WHERE state='active';"` 检查，发现CN进程（gaussdb）内存占用稳定，无异常增长或崩溃重启迹象。同时，系统日志（/var/log/messages）中未发现OOM Killer杀死gaussdb进程的记录。CN进程本身仍在运行并能接受新连接，只是部分查询卡住，这与OOM导致进程崩溃重启的现象不符。

## 诊断过程

### 告警触发 [T+0m]

DBA收到应用监控告警，显示核心业务接口P99响应时间从正常的200ms飙升至15秒以上，大量请求超时。通过gsql连接到CN节点，执行简单查询也感觉明显卡顿。

**观察到的现象**: OB-004

### 排查过程 [T+5m]

首先检查CN节点自身状态，排除CN进程问题。然后检查活跃会话和集群状态。

**观察到的现象**: OB-005, OB-043

**执行的命令**:

```sql
top -b -n 1 | grep -E '(gaussdb|PID)'
```

```sql
gsql -p 25308 -d postgres -c "SELECT pid, query, state, wait_event, wait_event_type FROM dbe_perf.session_statistics WHERE state='active' ORDER BY query_start;"
```

```sql
cm_ctl query -Cvid
```

```sql
cm_ctl query -cms
```

**关键发现**: 1. CN进程CPU和内存使用率正常，无OOM迹象。2. pg_stat_activity显示大量查询状态为‘active’，wait_event_type为‘Client’或空，但长时间无进展。3. cm_ctl查询显示集群状态为‘Degraded’，并提示DN1和DN2节点状态异常。

**考虑的假设**: A4-RC-01, A4-RC-03
**排除的假设**: A4-RC-01 (通过进程状态和系统日志排除)

### 根因确认 [T+20m]

聚焦于DN节点异常和CN-DN网络连通性排查。登录CM节点和异常DN所在物理机进行检查。

**确认根因**: A4-RC-03
**证据**: 1. 在CM节点执行 `cm_ctl query -detail`，显示DN1和DN2的‘心跳状态’连续失败，最后状态为‘Unknown’。2. 在CN节点上尝试使用 `gsql -h <DN1_IP> -p <DN_PORT>` 直接连接DN1和DN2，均连接超时。3. 在CN节点执行 `ping <DN1_IP>` 和 `traceroute <DN1_IP>`，发现网络包在到达核心交换机后丢失。同时检查CN节点网络配置，发现绑定给业务流量的网卡eth1的RX/TX错误包计数激增。最终确认是CN节点的一块物理网卡（eth1）出现间歇性故障，导致通往部分DN（DN1, DN2）所在网段的网络连接中断。

### 修复措施

临时切换网络路径并修复硬件。

**修复操作**:

- 1. 紧急联系网络团队，将CN节点的业务流量通过备用网卡（eth2）和备用路由策略进行切换。
- 2. 切换后，在CN节点验证到DN1和DN2的网络连通性恢复。
- 3. 观察CM状态：`cm_ctl query -Cvid`，等待DN1和DN2状态恢复为‘Normal’，集群状态自动恢复为‘Normal’。
- 4. 安排硬件维护，更换CN节点故障网卡。
- 5. 复盘并建议增加CN到DN的网络链路冗余监控。
