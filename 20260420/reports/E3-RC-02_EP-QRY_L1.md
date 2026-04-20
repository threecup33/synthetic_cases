# 物理备份期间网络中断导致DN心跳超时及查询响应变慢

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `E3-RC-02_EP-QRY_L1` |
| 生成模式 | direct |
| 根因 | E3-RC-02 — 网络中断致运维操作中断 |
| 表象入口 | OB-004 — 查询响应时间异常升高 |
| 入口组 | EP-QRY |
| 复杂度等级 | L2 (score=3) |
| 链路深度 | 2 |
| 涉及 OB 数 | 2 |
| 误导假设数 | 0 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 分布式
- 节点数: 6
- 数据库版本: GaussDB 6.0
- 关键配置:
  - `archive_mode` = `on`
  - `archive_command` = `cp %p /archive/%f`
  - `enable_thread_pool` = `on`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| E3-RC-02 | RC | 网络中断致运维操作中断 | root_cause |
| OB-039 | OB | 多个DN心跳连续超时 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | surface |

### 因果边

- **E3-RC-02** → **OB-039**: 在通过gs_basebackup执行物理备份时，备份进程需要与所有DN建立网络连接以拉取数据文件。网络中断导致备份进程与部分DN的连接断开，这些DN的心跳包无法正常发送给集群管理器（CM），CM连续检测到心跳超时。
- **OB-039** → **OB-004**: CM检测到多个DN心跳超时后，会将这些DN标记为异常状态。此时，协调节点（CN）向这些DN发起的查询请求会因网络不可达或节点状态异常而长时间等待或重试，导致整体查询响应时间显著升高。

## 诊断过程

### 告警触发 [T+0m]

应用监控系统告警，多个关键业务查询的响应时间从平均100ms内飙升至5秒以上，部分查询超时失败。用户开始投诉系统卡顿。

**观察到的现象**: OB-004

### 排查过程 [T+5m]

DBA登录其中一个CN节点，使用gsql连接数据库，检查当前活动会话和系统状态。

**观察到的现象**: OB-004, OB-039, OB-043

**执行的命令**:

```sql
gsql -d postgres -p 25308 -c "SELECT datname, pid, usename, application_name, client_addr, state, query FROM dbe_perf.session_stat_activity WHERE state != 'idle' ORDER BY query_start;"
```

```sql
gsql -d postgres -p 25308 -c "SELECT * FROM dbe_perf.global_instance_time ORDER BY stat_id;"
```

```sql
cm_ctl query -Cvd
```

**关键发现**: 发现大量业务查询状态为‘active’，但执行时间远超正常值。通过cm_ctl查询集群状态，发现3个DN（DN1, DN3, DN5）的状态显示为‘Unknown’，且其最近心跳时间已滞后数分钟。集群整体状态为‘Degraded’（降级）。

**考虑的假设**: A1-RC-02, A4-RC-03, E3-RC-02
**排除的假设**: A1-RC-02 (网络分区致多数派DN失联)：被排除，因为CM本身可以与其他节点通信，且并非所有DN失联，只是部分DN心跳异常。, A4-RC-03 (CN与DN连接中断)：被排除，因为问题表现为多个DN同时异常，且CN与部分正常DN的连接是通的，问题更集中在DN侧与CM/备份进程的连通性。

### 根因确认 [T+15m]

进一步检查系统日志和正在运行的进程，以确定导致DN心跳超时的直接原因。

**确认根因**: E3-RC-02
**证据**: 1. 在其中一个状态异常的DN节点上，检查pg_log发现大量‘could not receive data from client: Connection timed out’和‘gs_basebackup’相关进程的报错。2. 通过ps aux | grep gs_basebackup命令，确认在问题发生时间点，有一个计划内的物理备份任务正在运行（gs_basebackup -D /backup/20240527 -h primary_host -p 25308）。3. 检查网络监控历史，发现在备份开始后不久，备份服务器与部分DN节点之间的网络交换机端口出现短暂但频繁的丢包和中断。4. 网络中断导致gs_basebackup进程与这些DN的连接异常断开，进而影响了这些DN向CM发送心跳的链路稳定性，CM连续收不到心跳将其标记为超时。

### 修复措施

修复网络问题并恢复集群正常状态。

**修复操作**:

- 1. 联系网络团队，修复备份网络路径上的交换机故障端口。
- 2. 在确认网络恢复稳定后，通过cm_ctl手动重启状态为‘Unknown’的DN节点：`cm_ctl restart -n dn1,dn3,dn5`。
- 3. 观察cm_ctl query -Cvd输出，确认所有DN状态恢复为‘Normal’，集群状态恢复为‘Normal’。
- 4. 终止失败的gs_basebackup进程，并安排在下一个维护窗口重试备份。
- 5. 建议优化备份网络架构，将备份流量与数据库心跳、业务流量进行物理或逻辑隔离。
