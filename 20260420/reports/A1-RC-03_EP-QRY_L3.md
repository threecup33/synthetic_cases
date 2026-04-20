# 分布式GaussDB集群因存储坏块导致DN进程崩溃及集群不可用

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `A1-RC-03_EP-QRY_L3` |
| 生成模式 | direct |
| 根因 | A1-RC-03 — 存储介质硬件故障（SMART/坏块） |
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
  - `max_process_memory` = `32GB`
  - `shared_buffers` = `8GB`
  - `work_mem` = `64MB`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| A1-RC-03 | RC | 存储介质硬件故障（SMART/坏块） | root_cause |
| OB-056 | OB | 单DN进程异常退出 | intermediate |
| OB-039 | OB | 多个DN心跳连续超时 | intermediate |
| OB-040 | OB | CM检测到DN下线 | intermediate |
| OB-041 | OB | 集群进入不可用状态 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | surface |

### 因果边

- **A1-RC-03** → **OB-056**: 存储介质出现坏块，导致DN进程在读取或写入特定数据页时遭遇I/O错误，进程因无法处理该致命错误而崩溃退出。
- **OB-056** → **OB-039**: DN进程异常退出后，其上的CM Agent进程也随之终止，无法响应来自其他节点（如主CM）的心跳检测请求，导致心跳连续超时。
- **OB-039** → **OB-040**: CM（Cluster Manager）监控到多个DN节点（因故障导致）的心跳连续丢失，根据集群仲裁规则，判定这些DN节点已下线，并更新集群状态。
- **OB-040** → **OB-041**: 在分布式部署中，多数派DN下线导致集群无法满足数据一致性和可用性的法定人数（quorum）要求，CM将集群状态置为不可用（Unavailable），停止对外服务。
- **OB-041** → **OB-004**: 集群进入不可用状态后，CN节点无法连接到可用的DN节点执行查询，所有新发起的查询请求要么被直接拒绝，要么在等待可用DN时超时，从应用视角看表现为查询响应时间异常升高或超时失败。

## 误导假设

### 假设 1: A1-RC-01 — DN工作负载内存突增超出上限

- 支持该假设的 OB: OB-056
- 排除证据: 通过检查故障DN节点在崩溃前的操作系统日志（/var/log/messages）和GaussDB的pg_log，未发现OOM Killer记录或数据库内存超限告警。使用gs_ssh工具连接到故障节点，检查其/proc/meminfo历史记录（若有监控）或分析coredump（若生成），未发现内存耗尽迹象。同时，其他正常DN节点的内存使用率在故障时刻处于正常水平，排除了全局性内存压力导致进程退出的可能。

## 诊断过程

### 告警触发 [T+0m]

DBA收到应用团队告警，多个关键业务查询出现大面积超时，响应时间从平时的毫秒级飙升到数十秒甚至超时失败。通过监控大盘初步观察，业务TPS骤降，错误日志中频繁出现连接超时或执行失败的信息。

**观察到的现象**: OB-004

### 排查过程 [T+5m]

DBA首先通过gsql连接CN节点，查询dbe_perf.session_stat视图，发现大量会话状态为‘idle in transaction’或‘active’但执行时间极长。尝试执行简单查询如`SELECT 1;`也异常缓慢。随即使用cm_ctl工具检查集群状态。

**观察到的现象**: OB-040, OB-041

**执行的命令**:

```sql
gsql -d postgres -p 25308 -c "SELECT node_name, state, reason FROM pgxc_node;"
```

```sql
cm_ctl query -Cvd
```

**关键发现**: `pgxc_node`查询显示多个DN节点状态为‘Unknown’。`cm_ctl query`命令输出显示集群状态为‘Unavailable’，且详细状态信息指出DN1、DN3、DN4三个节点心跳丢失，已被CM标记为Down。

**考虑的假设**: A1-RC-01, A1-RC-02, A1-RC-03
**排除的假设**: A1-RC-01：通过检查OS和DB日志无OOM记录，监控显示内存未突增。A1-RC-02：网络工程师确认集群内网无分区告警，通过ping和ssh测试，运维网络到故障节点物理连通性正常，排除纯网络问题。

### 根因确认 [T+25m]

聚焦于多个DN同时异常退出的问题。DBA通过gs_ssh工具登录到其中一个故障DN节点（如DN1）。首先检查GaussDB日志，发现进程退出前有明确的I/O错误信息。进而检查操作系统日志和存储健康状态。

**确认根因**: A1-RC-03
**证据**: 1. 故障DN的pg_log日志中存在类似`PANIC: could not read block XXX in file "base/16384/12345": read only 0 of 8192 bytes`的错误，随后进程终止。2. 操作系统日志（/var/log/messages）中在相近时间点有磁盘驱动报错或SCSI错误信息。3. 使用`smartctl -a /dev/sdX`命令检查疑似故障磁盘的SMART属性，发现`Reallocated_Sector_Ct`（重映射扇区计数）或`Current_Pending_Sector`（当前待处理扇区）数值异常高，确认存在物理坏块。多个DN节点部署在同一台物理服务器或共享存储上，该存储设备的局部硬件故障导致了多个DN实例同时遭遇I/O错误而崩溃。

### 修复措施

1. 紧急隔离：通过CM将故障存储节点上的所有DN实例强制下线，防止集群反复尝试重启失败实例。2. 数据恢复：从最近的物理备份（gs_basebackup创建）中恢复受影响DN的数据目录到新的健康存储节点上。3. 重建节点：使用gs_om工具或手动步骤，将恢复好的数据目录配置为新的DN节点，并加入集群。4. 数据追平：新DN节点启动后，作为备节点从其他正常DN同步数据，追平后提升为主节点。5. 硬件更换：更换故障的存储硬件。

**修复操作**:

- cm_ctl set --mode single --param -D failed_node_index
- gs_basebackup -h healthy_primary -p port -D /new_data_dir -X stream
- gs_ctl start -D /new_data_dir -Z datanode
- 更换故障磁盘并执行坏道检测
