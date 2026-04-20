# 备DN健康检查失败导致GaussDB分布式集群不可用

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `A3-RC-05_EP-CLU_L2` |
| 生成模式 | direct |
| 根因 | A3-RC-05 — 备DN健康检查长期不通过 |
| 表象入口 | OB-041 — 集群进入不可用状态 |
| 入口组 | EP-CLU |
| 复杂度等级 | L2 (score=4) |
| 链路深度 | 3 |
| 涉及 OB 数 | 3 |
| 误导假设数 | 0 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 分布式
- 节点数: 3
- 数据库版本: GaussDB 6.0
- 关键配置:
  - `cmserver_heartbeat_timeout` = `5s`
  - `cmserver_demote_delay_time` = `15s`
  - `cmserver_heartbeat_retry_times` = `3`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| A3-RC-05 | RC | 备DN健康检查长期不通过 | root_cause |
| OB-039 | OB | 多个DN心跳连续超时 | intermediate |
| OB-040 | OB | CM检测到DN下线 | intermediate |
| OB-041 | OB | 集群进入不可用状态 | surface |

### 因果边

- **A3-RC-05** → **OB-039**: 备DN因健康检查失败（如进程假死、资源耗尽），无法响应集群管理器（CM）发送的心跳探测请求，导致CM连续多次收不到备DN的心跳响应。
- **OB-039** → **OB-040**: 当CM连续检测到某个DN的心跳超时次数超过配置的故障阈值（如连续3次），CM会将该DN标记为故障状态，触发下线流程，并在集群状态中记录该DN已下线。
- **OB-040** → **OB-041**: 在分布式GaussDB集群中，DN是数据存储单元。当CM检测到超过半数的DN（多数派）下线后，集群无法保证数据一致性和服务可用性，CM会主动将集群状态置为不可用（Unavailable），拒绝所有新的读写请求。

## 诊断过程

### 告警触发 [T+0m]

DBA收到监控系统告警，提示GaussDB集群状态为“不可用”。通过业务应用验证，所有SQL连接均被拒绝，业务完全中断。

**观察到的现象**: OB-041

### 排查过程 [T+5m]

DBA首先登录集群管理节点，使用cm_ctl工具检查集群整体状态。发现集群状态为Unavailable，且超过半数的DN（2/3）显示为Down状态。进一步查看CM的详细状态和日志，确认CM已触发DN下线流程。

**观察到的现象**: OB-040, OB-041

**执行的命令**:

```sql
cm_ctl query -Cv
```

```sql
cm_ctl query -Cvd
```

```sql
tail -100 /gaussdb/app/log/cm/cm_server-*.log
```

**关键发现**: cm_ctl query结果显示集群状态为“Unavailable”。详细视图显示DN1状态为Primary，但DN2和DN3状态均为“Down”。CM日志显示大量关于DN2和DN3心跳超时的错误信息，并最终记录“demote xxx dn”的操作。

**考虑的假设**: A3-RC-01, A3-RC-02, A3-RC-05
**排除的假设**: A3-RC-01：网络抖动通常具有瞬时性，且CM日志未显示网络层（如ping）的普遍性丢包或延迟异常，仅表现为特定DN的心跳无响应。A3-RC-02：备DN拒绝接管通常发生在选主阶段，当前现象是备DN在正常运行期间被CM主动下线，且日志未显示备DN因同步落后而拒绝接管的记录。

### 根因确认 [T+20m]

DBA登录到状态为Down的DN2和DN3节点，检查GaussDB进程和系统资源。发现DN2和DN3的gaussdb进程虽然存在，但CPU使用率为0%，且通过strace跟踪发现进程阻塞在某个系统调用上，无法处理任何外部请求，包括CM的心跳。这导致CM的心探持续失败，达到重试次数后将其下线。由于多数派DN（2/3）下线，集群进入不可用状态。

**确认根因**: A3-RC-05
**证据**: 1. 在DN2和DN3节点执行 `ps aux | grep gaussdb` 确认进程存在但状态异常（STAT为S，表示休眠）。2. 执行 `top -p <pid>` 观察进程CPU使用率持续为0%。3. 执行 `strace -p <pid>` 发现进程卡在 `futex` 或 `epoll_wait` 等系统调用，无进展，表明进程内部Hang住。4. CM日志序列清晰展示了从“heartbeat timeout”到“demote”的过程，符合健康检查失败的处理逻辑。

### 修复措施

由于进程已Hang死，无法恢复，采取强制重启故障DN节点，并监控其启动后重新加入集群。

**修复操作**:

- 在DN2和DN3节点，使用 `cm_ctl stop -n <node_id> -D <data_dir>` 强制停止故障DN进程（因进程Hang，可能需要加 -m immediate 或 kill -9 辅助）。
- 使用 `cm_ctl start -n <node_id> -D <data_dir>` 启动DN进程。
- 使用 `cm_ctl query -Cv` 持续观察，直到所有DN状态恢复为Normal，集群状态恢复为Available。
- 后续安排对DN2和DN3节点的GaussDB日志及系统日志进行深入分析，排查导致进程Hang的根本原因（如可能的bug或资源死锁）。
