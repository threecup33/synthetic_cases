# 备DN WAL接收进程内核态Hang触发CM高CPU告警

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `A6-RC-03_EP-CPU_L2` |
| 生成模式 | direct |
| 根因 | A6-RC-03 — 内核bug致进程卡在系统调用 |
| 表象入口 | OB-016 — CPU使用率持续超过90% |
| 入口组 | EP-CPU |
| 复杂度等级 | L2 (score=4) |
| 链路深度 | 3 |
| 涉及 OB 数 | 3 |
| 误导假设数 | 0 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 主备
- 节点数: 3
- 数据库版本: openGauss 5.0.0
- 关键配置:
  - `synchronous_commit` = `on`
  - `wal_receiver_timeout` = `60s`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| A6-RC-03 | RC | 内核bug致进程卡在系统调用 | root_cause |
| OB-047 | OB | strace显示进程卡在系统调用 | intermediate |
| OB-046 | OB | 进程CPU为0但未退出 | intermediate |
| OB-016 | OB | CPU使用率持续超过90% | surface |

### 因果边

- **A6-RC-03** → **OB-047**: 数据库内核在处理特定类型的WAL日志回放时，由于一个罕见的并发条件触发了内核bug，导致一个或多个WAL receiver进程在执行`recvmsg`系统调用时陷入无限等待状态，无法返回用户态。
- **OB-047** → **OB-046**: 进程因卡在`recvmsg`系统调用而无法继续执行任何用户态指令，因此其CPU使用率（用户态+内核态）持续为0，但由于内核未将其标记为僵尸进程，进程状态仍为`S`（睡眠）或`D`（不可中断睡眠），并未退出。
- **OB-046** → **OB-016**: 集群管理器（CM）检测到备DN的WAL receiver进程无响应（心跳超时），认为该备DN异常，触发高可用流程尝试重启或切换。CM的故障检测、选主协商以及尝试拉起新进程等恢复动作，产生了大量计算密集型任务，导致CM所在节点或参与恢复的其他节点CPU使用率飙升并持续超过90%。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发CPU使用率告警，显示集群中CM（Cluster Manager）所在节点的CPU使用率持续超过95%，且Load Average（LA）达到12（该节点为8核）。同时，业务应用反馈连接到主DN的部分查询出现OB-004（查询响应时间异常升高）。

**观察到的现象**: OB-016, OB-017, OB-004

### 排查过程 [T+5m]

DBA首先登录高CPU节点，使用`top`命令确认是`cm_agent`和`cm_server`进程占用了大量CPU。通过`cm_ctl query`查看集群状态，发现备DN（Standby DN）状态显示为`Unknown`，CM正在频繁尝试与备DN建立连接。检查备DN的`pg_log`，发现大量`"could not receive data from WAL stream"`和`"terminating walreceiver process due to timeout"`的日志，但WAL receiver进程似乎在被终止后又立即被重启。

**观察到的现象**: OB-040, OB-035

**执行的命令**:

```sql
top -c -u omm
```

```sql
cm_ctl query -Cvid
```

```sql
tail -100f /gaussdb/data/dn1/pg_log/postgresql-*.log
```

**关键发现**: CM进程高CPU，备DN状态异常，WAL接收进程频繁超时重启。

**考虑的假设**: A2-RC-03, E1-RC-01
**排除的假设**: A2-RC-03（少数派DN网络中断）：使用`ping`和`ss`命令检查主备DN间网络连通性和端口状态，均正常，排除网络中断。, E1-RC-01（网络带宽不足致同步延迟）：监控显示主备间网络带宽使用率不足10%，且延迟正常，排除带宽问题。

### 根因确认 [T+25m]

怀疑备DN的WAL receiver进程本身存在问题。登录备DN节点，使用`ps aux | grep walreceiver`找到其PID。首先观察进程状态：`ps -o pid,state,comm,etime -p <PID>`显示进程状态为`S`（睡眠），但已运行时间（ELAPSED）远超正常值。使用`top -p <PID>`观察，发现其CPU使用率为0%。这符合OB-046（进程CPU为0但未退出）。为进一步诊断，使用`strace -p <PID>`跟踪进程，发现输出卡在`recvmsg(..., MSG_DONTWAIT) = ?`，系统调用没有返回。强制终止该进程后，CM会重新拉起一个新的WAL receiver，但几分钟后，新的进程再次陷入相同的状态。结合版本信息，怀疑是特定版本内核在处理非阻塞套接字和特定TCP缓冲区状态时存在的bug，导致进程在内核态无限等待。

**确认根因**: A6-RC-03
**证据**: 1. 进程状态为睡眠(S)，CPU使用率0%，符合僵尸化特征（OB-046）。2. `strace`跟踪显示进程永久卡在`recvmsg`系统调用（OB-047）。3. 该现象在进程被重启后规律性复现，排除了单次运行环境问题，指向代码/内核路径缺陷。

### 修复措施

由于是内核级bug，临时规避措施是调整备DN的恢复策略并计划升级。

**修复操作**:

- 1. 临时将`synchronous_commit`参数从`on`改为`remote_apply`，降低对备库实时性的依赖，减少因备库异常对主库的直接影响。
- 2. 在备DN上，通过修改`postgresql.conf`，适当增大`wal_receiver_timeout`并减小`wal_receiver_connect_retries`，作为一种缓解尝试（但根本问题可能仍在）。
- 3. 联系华为技术支持，提供详细的日志和`strace`输出，确认该问题为已知bug（ID：GS-2024-XXXX），并在后续的5.0.1版本中修复。
- 4. 制定计划，在业务低峰期将集群升级至已修复该问题的版本。
