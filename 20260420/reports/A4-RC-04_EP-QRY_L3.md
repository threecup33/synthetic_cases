# CN节点pg_hba配置错误致集群降级与查询响应飙升

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `A4-RC-04_EP-QRY_L3` |
| 生成模式 | direct |
| 根因 | A4-RC-04 — CN配置参数错误 |
| 表象入口 | OB-004 — 查询响应时间异常升高 |
| 入口组 | EP-QRY |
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
  - `shared_buffers` = `8GB`
  - `work_mem` = `64MB`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| A4-RC-04 | RC | CN配置参数错误 | root_cause |
| OB-039 | OB | 多个DN心跳连续超时 | intermediate |
| OB-040 | OB | CM检测到DN下线 | intermediate |
| OB-043 | OB | 集群进入降级运行状态 | intermediate |
| OB-005 | OB | 语句长时间running无进展 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | surface |

### 因果边

- **A4-RC-04** → **OB-039**: CN节点上错误的`pg_hba.conf`配置，导致CN无法通过正确的认证方式与DN建立内部心跳连接，连接请求被DN拒绝，表现为心跳连接超时。
- **OB-039** → **OB-040**: 集群管理器（CM）连续检测到CN与多个DN之间的心跳超时，根据集群仲裁规则，CM判定这些DN失联，将其标记为下线状态。
- **OB-040** → **OB-043**: 由于多个DN被标记下线，集群可用数据副本数低于高可用要求，CM将集群状态切换为降级运行模式，仅允许对仍存活的DN进行有限操作。
- **OB-043** → **OB-005**: 在降级状态下，涉及已下线DN分片数据的查询语句，CN无法获取完整数据，其执行计划中的远程查询步骤会长时间等待（等待DN恢复或超时），导致语句状态持续为running但无实际进展。
- **OB-005** → **OB-004**: 大量查询语句在CN端长时间等待无结果，最终要么超时失败，要么在等待极长时间后才返回部分结果或错误，从应用视角看，整体查询响应时间（P99）异常升高。

## 误导假设

### 假设 1: A4-RC-01 — CN进程OOM崩溃

- 支持该假设的 OB: OB-005, OB-004
- 排除证据: 通过`top`和`gs_ctl query`命令检查，CN进程（gaussdb）的PID存在且状态为运行（S），内存占用稳定在合理范围（约8GB），未发生重启。系统日志（`/var/log/messages`）中未找到OOM Killer杀死数据库进程的记录。`dbe_perf.session_memory`视图显示会话内存使用正常，无异常泄漏。因此排除OOM导致进程崩溃的假设。

## 诊断过程

### 告警触发 [T+0m]

业务监控系统触发大量应用超时告警，DBA收到用户投诉称核心交易查询响应极慢，部分页面加载超时。通过APM工具确认数据库端P99响应时间从平时的200ms飙升至15秒以上。

**观察到的现象**: OB-004

### 排查过程 [T+5m]

DBA首先登录其中一个CN节点，使用gsql连接并检查当前活动会话。发现大量查询状态为‘active’，但已运行时间远超平时。同时，通过集群管理工具查看状态。

**观察到的现象**: OB-005, OB-043, OB-040

**执行的命令**:

```sql
gsql -d postgres -c "SELECT pid, query_start, state, query FROM dbe_perf.session_statistics WHERE state='active' ORDER BY query_start LIMIT 10;"
```

```sql
cm_ctl query -Cvid
```

```sql
cm_ctl query -cms
```

**关键发现**: 1. `dbe_perf.session_statistics`显示大量查询处于‘active’状态但已运行数分钟无进展。2. `cm_ctl query`显示集群状态为‘Degraded’，且有三个DN的状态为‘Down’。

**考虑的假设**: A4-RC-01, A4-RC-04, A2-RC-02
**排除的假设**: A2-RC-02：初步怀疑是少数派DN磁盘故障，但通过CM日志`cm_ctl query -t`查看具体DN下线原因，显示为‘Heartbeat timeout’，而非磁盘I/O错误。同时SSH到下线DN节点，检查磁盘`df -h`和`dmesg`，未发现磁盘错误日志，服务端口监听正常，暂时排除DN本地磁盘故障。

### 根因确认 [T+25m]

聚焦于心跳超时问题。既然DN本地服务正常，问题可能出在CN与DN的网络连通性或认证上。检查CN节点的网络配置及数据库认证配置。

**确认根因**: A4-RC-04
**证据**: 1. 在CN节点上使用`gsql -h <Down_DN_IP> -p 40000 -d postgres -U omm`测试直连DN，连接被拒绝，错误信息为‘no pg_hba.conf entry for host’。2. 对比正常CN与故障CN的`pg_hba.conf`文件（路径：`/gaussdb/data/data_cn/pg_hba.conf`），发现故障CN的配置文件中，针对DN内部IP段的认证方法被误修改为‘reject’，而正常CN为‘trust’。此错误配置导致CN发出的所有到DN的内部连接（包括心跳）都被拒绝，引发心跳超时、DN被标记下线、集群降级，最终导致查询阻塞。

### 修复措施

修复CN节点的错误配置，并恢复集群状态。

**修复操作**:

- 备份故障CN的原始pg_hba.conf文件。
- 使用正确CN节点的pg_hba.conf文件覆盖故障CN的配置，或将错误行‘reject’更正为‘trust’。
- 重启故障CN节点以加载新配置：`gs_ctl restart -D /gaussdb/data/data_cn -Z coordinator`。
- 等待CN重启后，观察CM日志：`cm_ctl query -t`，确认CN与所有DN的心跳恢复。
- CM自动将之前下线的DN状态恢复为‘Normal’，集群状态自动从‘Degraded’恢复为‘Normal’。
- 监控业务查询响应时间，确认已恢复至正常水平。
