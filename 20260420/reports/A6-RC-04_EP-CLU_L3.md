# 分布式GaussDB集群因存储I/O无响应导致DN进程Hang及选主失败

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `A6-RC-04_EP-CLU_L3` |
| 生成模式 | direct |
| 根因 | A6-RC-04 — 进程等待I/O响应无超时机制 |
| 表象入口 | OB-041 — 集群进入不可用状态 |
| 入口组 | EP-CLU |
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
  - `max_process_memory` = `32GB`
  - `shared_buffers` = `8GB`
  - `wal_log_hints` = `on`
  - `enable_thread_pool` = `on`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| A6-RC-04 | RC | 进程等待I/O响应无超时机制 | root_cause |
| OB-056 | OB | 单DN进程异常退出 | intermediate |
| OB-040 | OB | CM检测到DN下线 | intermediate |
| OB-044 | OB | 选主流程启动未完成 | intermediate |
| OB-045 | OB | 集群进入无主状态 | intermediate |
| OB-041 | OB | 集群进入不可用状态 | surface |

### 因果边

- **A6-RC-04** → **OB-056**: 主DN进程在执行关键I/O操作（如写入WAL或数据页）时，因底层存储响应缓慢而陷入D状态（不可中断睡眠），且数据库内核未设置I/O超时，导致进程长时间无响应，最终被CM的健康检查机制判定为异常并强制终止。
- **OB-056** → **OB-040**: 主DN进程异常退出后，集群管理组件CM通过心跳检测机制发现该DN节点失活，立即在CM日志中记录DN下线事件，并触发高可用仲裁流程。
- **OB-040** → **OB-044**: CM检测到主DN下线后，启动选主流程，尝试从备DN中选举新的主节点。但由于备DN在回放WAL时也因等待相同的慢速存储I/O而处于D状态，无法及时响应CM的选主请求，导致选主流程超时，无法完成。
- **OB-044** → **OB-045**: 选主流程因备DN无响应而超时失败，导致整个数据分片（Shard）在超过配置的仲裁时间后，仍无法选举出新的主DN，集群状态进入无主（No Leader）状态。
- **OB-045** → **OB-041**: 数据分片处于无主状态，意味着该分片无法处理任何读写请求。对于依赖该分片的业务，整个GaussDB集群表现为不可用，客户端连接全部被拒绝或超时。

## 误导假设

### 假设 1: A6-RC-02 — 长事务未提交持续占用资源

- 支持该假设的 OB: OB-005, OB-010
- 排除证据: DBA通过gsql连接仍存活的CN节点，查询`dbe_perf.session_stat_activity`视图，发现故障前并无运行时间极长（如数小时）的活跃事务。同时，查询`pg_locks`视图也未发现大量因长事务持有的锁阻塞其他会话。排除了长事务持锁导致集群僵死的可能。

## 诊断过程

### 告警触发 [T+0m]

监控平台触发“集群状态异常”告警。DBA登录集群管理界面，发现集群状态显示为“Degraded”（降级），进一步查看详细状态，其中一个数据分片（Shard）状态为“Unavailable”（不可用）。业务反馈连接该分片对应数据库的应用程序全部报连接超时错误。

**观察到的现象**: OB-041

### 排查过程 [T+5m]

DBA首先通过cm_ctl工具检查集群状态。发现分片1的主DN（dn1_primary）状态为“Down”，其对应的备DN（dn1_standby）状态为“Unknown”。尝试通过gsql直连这两个DN的端口，均连接失败。检查CM日志（$GAUSSLOG/cm/cm_agent/）发现大量关于dn1_primary心跳超时后被强制kill的记录，以及启动dn1_standby选主失败的日志。

**观察到的现象**: OB-040, OB-044, OB-045

**执行的命令**:

```sql
cm_ctl query -Cvid
```

```sql
cm_ctl query -Cvsd
```

```sql
tail -100 $GAUSSLOG/cm/cm_agent/cm_agent-*.log
```

**关键发现**: cm_ctl显示分片1无主节点。CM日志显示：1) dn1_primary因连续心跳超时被cm_agent发送SIGKILL终止。2) 随后尝试在dn1_standby上启动选主，但超时失败。

**考虑的假设**: A6-RC-02, A6-RC-04
**排除的假设**: A6-RC-02。通过查询幸存CN节点的会话视图，未发现长事务。

### 根因确认 [T+25m]

DBA登录到dn1_primary和dn1_standby所在物理服务器。发现两个数据库进程均已不存在。检查操作系统日志（/var/log/messages）和GaussDB的DN日志（$GAUSSLOG/pg_log/dn_*/）。在DN日志中，发现故障时间点前后，有大量缓慢的`WALWrite`和`BufFileWrite`等待事件记录。进一步，在操作系统日志中发现了关键信息：存储阵列的特定LUN在故障时段出现了极高的I/O延迟（`avgqu-sz`和`await`激增）。使用`ps aux`和`top`命令未发现异常进程占用CPU或内存。最终，结合CM强制杀进程的行为和存储延迟的日志，推断出根本原因。

**执行的命令**:

```sql
tail -200 $GAUSSLOG/pg_log/dn_*/postgresql-*.log
```

```sql
grep -i 'await' /var/log/messages
```

```sql
iostat -x 1 10
```

**确认根因**: A6-RC-04
**证据**: 1. DN日志显示进程在退出前长时间处于`WALWrite`等待。2. 操作系统iostat历史数据（从监控系统获取）显示，故障时段对应数据盘的I/O等待时间（await）从通常的<5ms飙升至>5000ms。3. CM日志显示是心跳超时后主动杀进程，而非进程自行崩溃（排除OOM等）。这符合“进程因底层存储I/O响应极慢而挂起，且无超时机制，最终被外部监管组件杀死”的因果链。备DN同理，导致选主失败。

### 修复措施

联系存储团队排查并修复底层存储阵列的I/O路径性能问题。在存储问题解决后，手动执行集群恢复操作：1) 确认存储I/O性能恢复正常。2) 使用cm_ctl工具手动启动原主DN（dn1_primary）。3) 观察主备同步状态恢复正常。4) 验证业务连接和查询功能恢复。

**修复操作**:

- 协调存储团队修复硬件/链路问题
- cm_ctl start -n dn1_primary
- cm_ctl switchover -n dn1_standby（在确认原主数据完整后，执行切换以验证高可用流程）
- 通过业务端进行功能验证
